# Stack

Aurral (https://github.com/lklynet/aurral) runs in a Compose stack, with all of its internet traffic sent through a WireGuard VPN container.

## Design

* gluetun runs the VPN. Its firewall drops anything outside the tunnel, so a VPN drop cuts Aurral off rather than leaking traffic.
* Aurral uses `network_mode: "service:gluetun"` and has no network of its own.
* The web UI port (3001) is published on the gluetun service, not on Aurral. Ports 3001, 5030 and 8484 bind to `BIND_ADDRESS`, 127.0.0.1 by default. `SLSKD_BIND_ADDRESS` and `TIDARR_BIND_ADDRESS` override it for 5030 and 8484 alone, for example `0.0.0.0` to reach the slskd web UI over the LAN while Aurral stays behind the HTTPS frontend.
* The optional slskd (the Soulseek client), Tidarr and portforward services also join gluetun's network. Aurral reaches slskd at `http://localhost:5030` and Tidarr at `http://localhost:8484`, and their web UIs are published on those ports. Any other downloader added later works the same way.
* LAN services Aurral must reach, such as a media server, go in gluetun's `FIREWALL_OUTBOUND_SUBNETS`.
* gluetun resolves names for every app behind it over DNS over TLS inside the tunnel, using the providers in `VPN_DNS_RESOLVERS` (default `cloudflare,google`). With only one, an outage at that provider fails gluetun's health check, and gluetun restarts the tunnel every 10 seconds until it is back. With two, queries keep going to the one that answers.
* wg-resolve keeps gluetun's WireGuard config current, starts containers a power cut left unstarted, and restarts gluetun's clients when gluetun restarts or the forwarded port changes. See VPN config and Restarts and reboots.
* Only the socket-proxy service mounts the Docker socket. wg-resolve and deunhealth reach Docker through it, on the internal `docker-api` network, which has no route out. See Docker access.
* Nothing runs on the host but Docker. Everything else is a container in `compose.yaml`.

## Layout

| Path | Tracked | Holds |
|---|---|---|
| `compose.yaml` | yes | The stack |
| `.env.example` | yes | Every setting, with defaults |
| `.env` | no | This install's settings |
| `private/` | no | WireGuard configs, install notes |
| `${VOLUMES_DIR}/<app>/` | no | Each app's own settings and database, as host bind mounts |
| `${VOLUMES_DIR}/media/` | no | Music shared by every app, mounted at `/data` in each |
| `${VOLUMES_DIR}/gluetun/wg0.conf` | no | The WireGuard config gluetun loads, written by the wg-resolve service |

Data lives in host folders rather than named Docker volumes, so it is easy to back up and survives `docker compose down -v`.

## Setup

1. Copy `.env.example` to `.env` and edit it. `COMPOSE_PROFILES` lists the optional services to run: `slskd`, `tidarr`, `portforward`, `https` and `backup`. Left empty, Aurral runs alone with its built in yt-dlp.
2. Create the data folders, owned by `PUID` and `PGID`, under `${VOLUMES_DIR}`: `aurral/config` and `media/downloads/aurral`, plus `slskd`, `media/downloads/slskd/complete` and `media/downloads/slskd/incomplete` with slskd.
3. Put a WireGuard config from your VPN provider at the `WG_CONFIG` path, with `chmod 600`. Its `Endpoint` may be a hostname.
4. Run `docker compose up -d` and open `http://localhost:3001`. gluetun waits for wg-resolve to write its config first.
5. In Aurral, set **Settings > Library** to `/data/downloads/aurral`. With slskd, add it under **Settings > Downloads > Add source > slskd** with URL `http://localhost:5030` and the `SLSKD_API_KEY` from `.env`.

`${VOLUMES_DIR}/gluetun/wg0.conf` must exist before the first `up`. If it is missing, Docker creates a directory at that path and gluetun fails.

## Media folder

Aurral and every downloader must see the music at the same container path, so all of them mount `${VOLUMES_DIR}/media` at `/data`. Always enter `/data/...` paths in app settings, never host paths.

```text
media/                      mounted at /data
└── downloads/
    ├── aurral/             Aurral's Library folder, shared back to Soulseek
    ├── slskd/
    │   ├── complete/
    │   └── incomplete/
    └── tidarr/             Only with the tidarr profile
        ├── complete/
        └── manual/
```

## slskd

The optional `slskd` service (profile `slskd`) is the Soulseek client. The `slskd-cleanup` service runs with it.

* Logins and the API key come from `.env`. The first Soulseek login with an unused username registers it.
* slskd shares Aurral's Library folder. Many Soulseek users ban accounts that share nothing, and some auto ban anyone sharing under 500 files.
* slskd does not notice new files by itself, and on restart it reloads its last scan instead of rescanning. It rescans every `SLSKD_SHARE_RESCAN_MINUTES` (default 60). To check, open the web UI: the shared file count is under System > Shares, where a manual rescan also lives.
* To ban a user from searching, browsing or downloading your shares, list them in `${VOLUMES_DIR}/slskd/slskd.yml` under `transfers:` > `groups:` > `blacklisted:` > `members:`. slskd reloads the file by itself. slskd's own docs still show `groups` at the top level, which current versions reject: the whole config is then refused and slskd stops answering searches until it is fixed. Check its log for `Options updated successfully` after each edit.
* `SLSKD_UPLOAD_SLOTS` (default 20) limits how many peers download from you at once, to spare a slow or busy upload. `SLSKD_UPLOAD_SPEED_LIMIT` caps total upload speed across all slots, in KiB/s. Unset, there is effectively no cap.
* Its log reports a share cache error on the first start. That is expected: it rebuilds the cache and rescans.
* `curl -H "X-API-Key: <key>" http://localhost:5030/api/v0/server` should report `Connected, LoggedIn`.

Aurral copies finished files out of `slskd/complete` and leaves the originals. The `slskd-cleanup` service deletes files there older than `SLSKD_CLEANUP_DAYS` (default 7) every hour, then removes folders that have been empty for an hour.

## Tidarr

The optional `tidarr` service (profile `tidarr`, https://github.com/cstaelen/tidarr) downloads from Tidal in FLAC. Aurral uses it as a source through Tidarr's SABnzbd style API. It needs a paid Tidal account. Using a separate account for it, in the same country as the VPN exit, keeps a ban from touching a personal one.

1. Create `tidarr`, `media/downloads/tidarr/complete` and `media/downloads/tidarr/manual` under `${VOLUMES_DIR}`, owned by `PUID` and `PGID`.
2. Set `TIDARR_ADMIN_PASSWORD` in `.env`, add `tidarr` to `COMPOSE_PROFILES`, and run `docker compose up -d`.
3. Open `http://<host>:8484`, log in, and sign in to Tidal with the device code it shows.
4. In Aurral, add Tidarr under **Settings > Downloads** with URL `http://localhost:8484` and the key from `${VOLUMES_DIR}/tidarr/.tidarr-api-key`.
5. Tidarr reports finished downloads under `/downloads`, a path only it has. In Aurral, add a path mapping for Tidarr from `/downloads` to `/data/downloads/tidarr/complete`. Without it, every Tidarr download finishes but fails to import.

* Its default priority (20) puts it after slskd (10) and before yt-dlp (50).
* Tidarr downloads whole albums. A track that only exists on an album brings the whole album, and Aurral imports the track it asked for.
* Downloads started from Tidarr's own web UI go to `media/downloads/tidarr/manual`, which Aurral does not import.
* To go easy on the Tidal account:
  * `TIDARR_BATCH_SIZE` and `TIDARR_BATCH_DELAY` pause Tidarr's queue after that many releases, for that many minutes. Aurral waits on a queued or paused download without a time limit, so the pause makes nothing fail.
  * tiddl downloads 4 tracks of a release at once by default. Set `threads_count = 1` under `[download]` in `${VOLUMES_DIR}/tidarr/.tiddl/config.toml`, then restart Tidarr, to fetch one at a time.
  * Each Aurral search is one Tidal API call. Aurral's download worker concurrency (1 to 3) bounds how many run at once.
  * A one track release costs about 6 Tidal API calls: Tidarr's search and album lookup, then tiddl's album, track list, lyrics and stream requests. `lyrics = false` under `[metadata]` in tiddl's config saves one per track.
* Tidal answers too many requests with HTTP 429, which passes after a while. Reports of it (Tidarr issues 764 and 934) came from about 1100 requests made as fast as possible, of which 63 were refused. tiddl 3.4.4, which Tidarr uses, logs a 429 as `JSON decode error, retrying`, then prints `API Error: ..., 429/0` and skips the track. Since Tidarr 1.2.9 such a download counts as failed and is retried rather than reported as a success. `${VOLUMES_DIR}/tidarr/.tiddl/latest.log` lists every API call of the latest download with its HTTP status.
* Aurral asks for the highest quality its quality profile allows, so with `flac-hires` enabled it requests 24-bit where Tidal has it. Tidal sends 16-bit when that is all there is.
* Aurral's connection test for Tidarr (`POST /api/settings/download-clients/tidarr/test`) checks the settings it is sent, including the API key, not the saved ones.

## HTTPS

The optional `caddy` service serves Aurral at `https://${HTTPS_DOMAIN}` with a Let's Encrypt certificate. It is off unless `COMPOSE_PROFILES=https` is set in `.env`.

* `ACME_CHALLENGE=dns` (default) proves the domain through the DNS provider's API, so the host needs no inbound port 80 from the internet. Set `CADDY_DNS_PLUGIN` to the provider's module from https://github.com/caddy-dns and `ACME_DNS` to its Caddy `dns` arguments, for example `cloudflare <token>` with an API token limited to DNS edits in that zone.
* `ACME_CHALLENGE=http` uses the HTTP challenge instead, which needs ports 80 and 443 reachable from the internet.
* Point an A record for `HTTPS_DOMAIN` at the host. For LAN only use, a private IP works with the DNS challenge.
* `docker compose up -d` builds the Caddy image with the plugin on first start. Certificates live in `${VOLUMES_DIR}/caddy/data`.
* Caddy proxies to `gluetun:3001` on the Compose network, so it works with Aurral bound to 127.0.0.1.

## Backup

The optional `backup` service (profile `backup`) mirrors Aurral's Library folder, `media/downloads/aurral`, to an SMB share such as a NAS. slskd's and Tidarr's download folders are left out, because Aurral copies what it keeps into the Library.

1. On the NAS, create a user that can write to the target folder.
2. Set the `BACKUP_SMB_` settings in `.env`, add `backup` to `COMPOSE_PROFILES`, and run `docker compose up -d`.
3. That first `up` runs a backup straight away. Check it with `docker compose logs backup`.

* `backup-scheduler` starts the backup container on `BACKUP_SCHEDULE`, a cron expression in the host's time zone. The default, `0 3 * * *`, is daily at 03:00. Weekly on Sunday is `0 3 * * 0` and monthly on the 1st is `0 3 1 * *`. It reaches Docker through the socket proxy, like wg-resolve, and its log shows each start.
* Docker mounts the share on the host when the backup container starts and unmounts it when the container exits, so the share is only mounted during a backup. The container itself has no network and no extra privileges.
* The mount comes from the host, so backup traffic goes over the LAN, not the VPN.
* It is a mirror: files removed from the Library are removed from the share at the next run. Keep snapshots or versions on the NAS to recover from a mistake. It refuses to run if the Library folder is empty, or if `BACKUP_SMB_DIR` is empty, which would mirror into the share's top folder.
* Each `docker compose up -d` also runs a backup, as it starts the stopped container.
* Its log lists every file copied or deleted, then rsync's totals. The first run copies the whole Library.
* Docker stores the share settings, password included, in the `backup-nas` volume when it is first used, and never updates them. After changing a `BACKUP_SMB_` setting, run `docker compose rm -f backup`, then `docker volume rm <project>_backup-nas` (such as `musicbox_backup-nas`), then `docker compose up -d`. Removing the volume does not touch the files on the share.
* `vers=3.0` suits most NASes. Set `BACKUP_SMB_VERSION` if yours needs another.

## Restarts and reboots

* Every service uses `restart: unless-stopped`, and the Docker service must be enabled at boot (`systemctl is-enabled docker`).
* Docker only restarts containers that were running when it stopped. A power cut during `docker compose up` can leave containers in `Created`, and Docker skips them at boot. Two minutes after it starts, wg-resolve starts any of the stack's containers still in `Created`, gluetun first. It never starts a container that was stopped on purpose.
* slskd unpacks native libraries to `/.net` on start. A power cut during that leaves a truncated library that fails every later start, so `/.net` is a tmpfs and is rebuilt on each start.
* After a power cut the host clock can be wrong until NTP syncs, on boards without a clock battery. gluetun fails its checks until then, and recovers by itself.
* `sudo systemctl restart docker` runs the same recovery path as a boot, without a full reboot. Afterwards, the checks under Checking the VPN should pass from inside Aurral and slskd.
* If gluetun alone restarts, the services sharing its network are left in its old, dead network namespace. Their healthchecks test for this by connecting to gluetun's control port (8000), which only answers inside the live namespace. wg-resolve notices gluetun's new start time within 30 seconds and restarts every container labelled `deunhealth.restart.on.unhealthy=true`, which rejoins them to gluetun. deunhealth is the backstop: it restarts a labelled container once its healthcheck turns unhealthy, which also catches a hung app.
* deunhealth is pinned to a release tag because its `latest` tag may break compatibility before v1.
* The checks do not depend on the VPN being up, so a VPN outage does not cause restart loops. gluetun reconnects the tunnel itself.
* To test it, run `docker restart` on the gluetun container alone. Within about a minute wg-resolve logs `gluetun restarted, restarting its clients`, and the egress check passes again.

## Known issues

* slskd 0.26.1 and 0.26.2 crash several times a day under Aurral's load: a download that waits 180 seconds for the peer to accept it triggers an unhandled error (slskd issue 1891). The log shows `Unhandled fatal exception` and `The CancellationTokenSource has been disposed`, and Docker restarts it. The fix is in slskd's development builds, so `SLSKD_TAG` pins `0.26.2.65534-0bfe5062`, the first build with it and no other large changes. Once a release after 0.26.2 is out, set `SLSKD_TAG=latest`.
* If Aurral's yt-dlp uses YouTube cookies (for example for Premium's 256 kbps audio), YouTube expires the exported copy once the browser session it came from keeps being used, and Aurral never saves refreshed cookies. With a 256 kbps floor every YouTube result then fails with `quality-below-floor: m4a-128`, and many tracks end up missing. Export as yt-dlp's wiki describes: a new private window, sign in, open `https://www.youtube.com/robots.txt` in that tab, export, then close the window for good. To test by hand inside the Aurral container, pass `--js-runtimes node:$(command -v node)` as Aurral does. Without it, valid cookies return only images.
* With a forwarded port, peers sending search results connect straight to slskd, sometimes over a thousand in one second, even after Aurral has cancelled the search. This is normal Soulseek behaviour, but on a low power host it briefly takes most of the CPU.
* With the kernel's default queue of 4096 waiting connections, most of those peers were turned away (`ListenOverflows` in `/proc/net/netstat` inside gluetun climbed by about 800 a second). So gluetun, whose network slskd shares, raises `net.core.somaxconn` and `net.ipv4.tcp_max_syn_backlog` to 65535, which brought that counter to 0 and stopped the kernel's SYN flood warnings.
* slskd's connection to the Soulseek server still drops a few times an hour and reconnects within seconds. A capture showed the server closes it, each time just after it sent slskd a burst of 100 to 300 KB of `ConnectToPeer` messages, which follow broad searches. Raising the queue did not change the rate, so the cause is not the VPN or the host. Searches running during a drop fail and Aurral retries them.
* `SLSKD_NO_DISTRIBUTED_CHILDREN=true` stops slskd relaying searches to other users, which slskd recommends on low spec hosts.

## Docker access

Anything holding the Docker socket can create a privileged container and take over the host. So only the `socket-proxy` service (linuxserver/socket-proxy) mounts it, and it lets through only what the stack needs:

* Allowed: listing and inspecting containers, events, start, and restart (which also allows stop and kill).
* Refused with 403: creating containers, exec, images, volumes, networks, and everything else.

wg-resolve, deunhealth and backup-scheduler set `DOCKER_HOST=tcp://socket-proxy:2375` and share the internal `docker-api` network with it, which has no route out. A compromised one of them could still restart or stop containers and read their settings, including environment secrets, but could not take over the host. portforward has no Docker access at all.

To check it, run `docker compose exec wg-resolve docker create alpine` (refused) and `docker compose exec wg-resolve docker ps` (allowed).

## Runtime

Written for `docker compose`. The file uses only standard Compose features, so it also runs under Podman through the Docker CLI or `podman compose`. gluetun needs `cap_add: NET_ADMIN` and the `/dev/net/tun` device on either runtime.

## Images

| Image | Service | Purpose |
|---|---|---|
| `qmcgaw/gluetun:latest` | gluetun | VPN tunnel and kill switch firewall |
| `ghcr.io/lklynet/aurral:latest` | aurral | The music app |
| `slskd/slskd:${SLSKD_TAG}` | slskd | Soulseek client, pinned (see Known issues) |
| `cstaelen/tidarr:${TIDARR_TAG}` | tidarr | Tidal downloader, `latest` unless `TIDARR_TAG` is set |
| `docker:29-cli` | wg-resolve, backup-scheduler | Docker CLI to run `scripts/wg-resolve` and start nightly backups |
| `lscr.io/linuxserver/socket-proxy:latest` | socket-proxy | Filtered Docker API |
| `qmcgaw/deunhealth:v0.3.0` | deunhealth | Restarts unhealthy containers |
| `busybox:stable` | slskd-cleanup | Shell for the cleanup loop |
| `musicbox-portforward` | portforward | Built from `portforward/Dockerfile`: Alpine with curl and jq |
| `musicbox-caddy` | caddy | Built from `caddy/Dockerfile`: Caddy with the `CADDY_DNS_PLUGIN` module |
| `musicbox-backup` | backup | Built from `backup/Dockerfile`: Alpine with rsync |

`docker compose pull` updates the pulled images and `docker compose build --pull` rebuilds the local ones. `docker compose up -d` then recreates whatever changed.

## VPN config

The stack uses gluetun's `custom` provider with a WireGuard config file, so it works with any WireGuard provider. If gluetun supports your provider natively, its own variables also work in place of the file.

gluetun only accepts an IP in the config's `Endpoint`, because its firewall must allow the tunnel's server before any DNS works. Providers often hand out hostnames, and a server's IP can change. The wg-resolve service, running `scripts/wg-resolve` in the `docker:29-cli` image, handles both:

* It reads the config at `WG_CONFIG`, resolves the `Endpoint` hostname, and writes a copy with the IP to `${VOLUMES_DIR}/gluetun/wg0.conf`, which gluetun loads.
* If the result differs from the last copy, it restarts gluetun, then the containers labelled `deunhealth.restart.on.unhealthy=true`, so they rejoin gluetun's new network.
* While the current IP is still one of the hostname's addresses it keeps it, so a round robin pool does not cause restarts.
* If the hostname does not resolve, it keeps the last copy and logs an error.
* It runs at start and then every 15 minutes (`RESOLVE_INTERVAL`, in seconds). A changed server IP is picked up within about 15 minutes.
* It reaches Docker through the socket proxy. It listens on no port and only makes DNS lookups.

The lookup runs on the stack's normal Docker network, outside the tunnel. That only reveals the VPN server's name, whose IP the host connects to anyway. Container traffic still only leaves through the tunnel.

## Browsing through the VPN

Some accounts, such as the Tidal account Tidarr uses, are best created and signed in from the same location the stack uses. With `VPN_HTTP_PROXY=on`, gluetun runs an HTTP proxy published at `127.0.0.1:8888` on the host only.

1. From your computer: `ssh -N -L 8888:localhost:8888 <host>`.
2. Start a browser with its own throwaway profile, using the proxy. For Chrome:
   `google-chrome --user-data-dir="$HOME/.cache/vpn-browser" --proxy-server=http://localhost:8888 --force-webrtc-ip-handling-policy=disable_non_proxied_udp`
   The WebRTC flag stops pages learning your real IP over UDP, which bypasses the proxy.
3. Check the location at https://ifconfig.co before signing in anywhere.

Set it back to `off` when done. Changing it restarts gluetun and the apps behind it.

## Switching servers

gluetun's custom provider takes one server, so there is no automatic failover. Keep one config per server in `private/`, point `WG_CONFIG` in `.env` at the one to use, sync, then run `docker compose up -d` on the host. That recreates wg-resolve with the new config, and it restarts gluetun and its clients onto it.

## Checking the VPN

* `docker compose logs gluetun | grep 'Public IP'` shows the exit IP and location gluetun sees.
* This should print the VPN server's IP, never your home IP. The image does not always ship `curl`, so it uses Node:
  `docker compose exec aurral node -e 'fetch("https://ipinfo.io/ip").then(r=>r.text()).then(console.log)'`
* `docker compose exec gluetun iptables -S OUTPUT` should show `-P OUTPUT DROP`, with only the VPN endpoint, the Docker network and the tunnel interface allowed.

## Port forwarding

This only matters with slskd. Soulseek peers that both lack an open port cannot connect to each other, so slskd finds more sources with a forwarded port. gluetun opens the port on the tunnel with `FIREWALL_VPN_INPUT_PORTS` and slskd listens on it. Both read the port when they start: from `${VOLUMES_DIR}/portforward/listen-port` if that file exists, otherwise from `SLSK_LISTEN_PORT`.

### Automatic

The optional `portforward` service (profile `portforward`) keeps a forward through a provider script that you write for your VPN provider. Set `PORTFORWARD_PROVIDER` to the script and `PORTFORWARD_SECRET` to a file with its API token or key, both under `private/`, and add `portforward` to `COMPOSE_PROFILES`.

* It runs inside gluetun's network, so its requests go through the tunnel, and it has no Docker access.
* Every 6 hours (`PORTFORWARD_INTERVAL`), and whenever it starts, it asks the provider script for a port. wg-resolve restarts it along with gluetun's other clients, so a server switch is checked at once. Forwards usually belong to one server.
* When the port changes it saves it to `${VOLUMES_DIR}/portforward/listen-port` and asks the provider to release the old forward. wg-resolve sees the new port within 30 seconds and restarts gluetun and its clients to apply it.
* Its log shows each check: `docker compose logs portforward`.

The provider script is sourced by `scripts/portforward`, so it is plain POSIX sh. It defines:

| Function | Does |
|---|---|
| `forward_port CURRENT` | Prints a port that is forwarded and stays valid for a while yet, preferring `CURRENT`. Creates a forward if none is good enough. Returns non zero on failure. |
| `forward_release PORT` | Optional. Removes a forward that is no longer used. |
| `forward_check PORT` | Optional. Prints whether the port is reachable from the internet. |

It can use `tunnel_curl`, which is curl inside the tunnel (jq is available too), because many providers only accept these requests from inside the tunnel. `TUNNEL_IPV4` holds the tunnel's address and `/secret` the secret file. Write messages for the log to stderr, and only the port to stdout.

### Manual

1. Get a forwarded port from the VPN provider, from inside the tunnel: `docker run --rm --network container:<gluetun container> curlimages/curl ...`
2. Set `SLSK_LISTEN_PORT` in `.env` to that port and run `docker compose up -d`.
3. Check that slskd logs `Listening for incoming connections on 0.0.0.0:<port>` and that an outside port check reports it open.

A forward is usually tied to one VPN server, so switching servers needs a new port. Forwards can also expire, so note the expiry date.
