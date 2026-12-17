# MusicBox

A Docker Compose stack that runs [Aurral](https://github.com/lklynet/aurral) for music discovery and downloads, with its built in yt-dlp and two optional sources: [slskd](https://github.com/slskd/slskd) for Soulseek and [Tidarr](https://github.com/cstaelen/tidarr) for Tidal. All of their internet traffic goes through a WireGuard VPN container with a kill switch.

## How it works

```text
   LAN :443                    host :3001 Aurral, :5030 slskd, :8484 Tidarr
   Caddy (optional)            on BIND_ADDRESS, 127.0.0.1 by default
          │                                    │
┌─────────▼────────────────────────────────────▼───────────────┐
│ gluetun   WireGuard tunnel with a kill switch: the           │
│           firewall drops anything outside it                 ├──► VPN ──► internet
│                                                              │
│  ┌────────┐  ┌────────────┐  ┌────────────┐  ┌─────────────┐ │
│  │ Aurral │  │   slskd    │  │   Tidarr   │  │ portforward │ │
│  │        │  │ (optional) │  │ (optional) │  │ (optional)  │ │
│  └───┬────┘  └─────┬──────┘  └─────┬──────┘  └─────────────┘ │
│      └─────────────┼───────────────┘   all share gluetun's   │
│                    │                   network namespace     │
└────────────────────┼─────────────────────────────────────────┘
                     ▼
     ${VOLUMES_DIR}/media, mounted at /data in each app

   Outside the tunnel: wg-resolve, socket-proxy, deunhealth,
   slskd-cleanup (with slskd), backup and backup-scheduler (optional)
```

* **gluetun** runs the VPN. If the tunnel drops, the apps lose internet rather than leak traffic.
* **Aurral** finds music you would like, downloads it and plays it. yt-dlp is built in as a fallback source.
* **slskd** (optional, profile `slskd`) fetches from Soulseek, usually in FLAC, and shares Aurral's Library back. Aurral drives it through its API at `http://localhost:5030`.
* **Tidarr** (optional, profile `tidarr`) downloads from Tidal in FLAC for Aurral, with a paid Tidal account. Aurral drives it at `http://localhost:8484`.
* **portforward** (optional, profile `portforward`) keeps a VPN port forward open for slskd through a script for your VPN provider. It runs inside the tunnel with no Docker access, and wg-resolve moves slskd to a new port when the forward changes.
* **Caddy** (optional, profile `https`) serves Aurral on port 443 with a Let's Encrypt certificate.
* **wg-resolve** turns the WireGuard config's endpoint hostname into the IP gluetun needs, at start and every 15 minutes, so a server changing IP does not break the tunnel. It restarts gluetun's clients when gluetun restarts or the forwarded port changes, and after a power cut it starts any container Docker left unstarted.
* **socket-proxy** is the only service with the Docker socket, and it only allows listing, start and restart. See Docker access in `docs/stack.md`.
* **deunhealth** restarts an app behind gluetun if its healthcheck fails, for example after losing gluetun's network.
* **slskd-cleanup** (with slskd) deletes slskd's own copies of finished downloads after `SLSKD_CLEANUP_DAYS`, since Aurral copies them into its Library.
* **backup** (optional, profile `backup`) mirrors Aurral's Library to an SMB share on a schedule, nightly by default. Docker mounts the share only while it runs.

The web UIs listen on 127.0.0.1 only by default. Reach Aurral through the HTTPS frontend, or set `BIND_ADDRESS=0.0.0.0` in `.env` to open all of them to the network. `SLSKD_BIND_ADDRESS` and `TIDARR_BIND_ADDRESS` open one alone. Otherwise use an SSH tunnel: `ssh -N -L 5030:localhost:5030 <host>`, then open `http://localhost:5030`. The top of `.env.example` lists every port.

Nothing runs on the host but Docker.

## Requirements

* A Linux host with Docker and the Compose plugin, on x86_64 or 64-bit ARM.
* `/dev/net/tun` on the host.
* A WireGuard config from a VPN provider. Port forwarding is optional but helps slskd.
* Optional: a paid Tidal account for Tidarr, a domain with a DNS provider Caddy supports for HTTPS, and an SMB share such as a NAS for backups.

## Quick start

[INSTALL.md](INSTALL.md) walks through the whole setup step by step. The short version, on the host:

```sh
sudo install -d -o $USER -g $USER /srv/musicbox /srv/volumes
install -d /srv/volumes/aurral/config /srv/volumes/media/downloads/aurral /srv/volumes/gluetun
install -m 600 /dev/null /srv/volumes/gluetun/wg0.conf
# with slskd:
install -d /srv/volumes/slskd \
  /srv/volumes/media/downloads/slskd/complete \
  /srv/volumes/media/downloads/slskd/incomplete
```

In your copy of this repo:

1. Copy `.env.example` to `.env` and fill it in. `COMPOSE_PROFILES` picks the optional services, and the example turns on slskd. For slskd, make up a Soulseek username and password: the first login registers them.
2. Put your WireGuard config at the `WG_CONFIG` path, under `private/`, and run `chmod 600` on it. Its `Endpoint` can stay a hostname.
3. Sync the repo to the host and start it:
   ```sh
   rsync -a --delete --exclude /.git/ ./ <host>:/srv/musicbox/
   ssh <host> 'cd /srv/musicbox && docker compose up -d'
   ```
4. Open `http://localhost:3001` through an SSH tunnel and create the admin account. In Aurral:
   * set **Settings > Library** to `/data/downloads/aurral`
   * with slskd, add it under **Settings > Downloads > Add source > slskd**, with URL `http://localhost:5030` and `SLSKD_API_KEY` from `.env`

Tidarr, HTTPS, port forwarding and backup each have a setup section in `docs/stack.md`.

## Repo layout

| Path | Tracked | Holds |
|---|---|---|
| `compose.yaml` | yes | The stack |
| `.env.example` | yes | Every setting, with defaults |
| `scripts/wg-resolve` | yes | What the wg-resolve service runs |
| `scripts/portforward` | yes | What the portforward service runs |
| `portforward/` | yes | Image for the portforward service |
| `caddy/` | yes | Image and config for the HTTPS frontend |
| `backup/` | yes | Image for the backup service |
| `INSTALL.md` | yes | Step by step setup guide |
| `docs/` | yes | Design, deploy and operations notes |
| `.env` | no | This install's settings and secrets |
| `private/` | no | WireGuard configs, tokens, install notes |

## Docs

* [Install](INSTALL.md): step by step setup, from requirements to a working stack.
* [Stack](docs/stack.md): design, setup, slskd, Tidarr, HTTPS, backup, restarts, known issues, Docker access, the VPN config, switching servers and port forwarding.
* [Deploy](docs/deploy.md): syncing a local copy to the host.
