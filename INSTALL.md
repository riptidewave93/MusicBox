# Install

Step by step setup of MusicBox on one Linux host. It assumes you are comfortable with a shell, SSH and editing config files. [docs/stack.md](docs/stack.md) explains how the pieces fit together.

## Requirements

Required:

* An always on Linux host, x86_64 or 64-bit ARM.
* Docker Engine with the Compose plugin, started at boot. The commands below assume your user can run `docker` without `sudo`.
* `/dev/net/tun` on the host. Most distributions have it.
* A VPN provider that gives you WireGuard config files. Each one is a `.conf` file with `[Interface]` and `[Peer]` sections. All traffic from the apps goes through it, and nothing leaves if it is down.
* Disk space for your music library.

Optional:

* Port forwarding from your VPN provider. slskd finds more sources with a forwarded port.
* A paid Tidal subscription, for Tidarr.
* A domain whose DNS provider has a [caddy-dns](https://github.com/caddy-dns) plugin, for HTTPS. Without such a provider, the domain needs ports 80 and 443 open from the internet instead.
* An SMB share, such as a NAS, for nightly backups of the music.

Soulseek needs no signup. slskd registers your username the first time it logs in.

## 1. Pick the optional services

Aurral runs on its own and downloads with its built in yt-dlp. Each optional service is a Compose profile:

| Profile | Adds |
|---|---|
| `slskd` | Soulseek client, usually FLAC. Shares your library back, which Soulseek users expect. |
| `tidarr` | Tidal downloader in FLAC. Needs a paid Tidal account. |
| `portforward` | Keeps a VPN port forward open for slskd. Needs a script for your provider. |
| `https` | Caddy serving Aurral on port 443 with a Let's Encrypt certificate. |
| `backup` | Mirrors the music library to an SMB share on a schedule, nightly by default. |

`slskd` is a good place to start. You can add the others later.

## 2. Get the code

```sh
sudo install -d -o $USER -g $USER /srv/musicbox /srv/volumes
git clone https://github.com/riptidewave93/MusicBox /srv/musicbox
cd /srv/musicbox
```

`/srv/volumes` holds all app data and music. To use another folder, set `VOLUMES_DIR` in step 5 and change the paths below to match.

## 3. Create the data folders

The apps run as your user, so create the folders as your user:

```sh
install -d /srv/volumes/aurral/config /srv/volumes/media/downloads/aurral /srv/volumes/gluetun
install -m 600 /dev/null /srv/volumes/gluetun/wg0.conf
```

The empty `wg0.conf` must exist before the first start. Without it, Docker creates a folder at that path and the VPN container fails.

With slskd:

```sh
install -d /srv/volumes/slskd /srv/volumes/media/downloads/slskd/complete /srv/volumes/media/downloads/slskd/incomplete
```

With Tidarr:

```sh
install -d /srv/volumes/tidarr /srv/volumes/media/downloads/tidarr/complete /srv/volumes/media/downloads/tidarr/manual
```

## 4. Add your WireGuard config

Download a WireGuard config for one server from your VPN provider, then:

```sh
install -d -m 700 private
install -m 600 /path/to/downloaded.conf private/wg0.conf
```

Its `Endpoint` can be a hostname or an IPv4 address. The stack resolves hostnames itself and follows the server if its IP changes. `private/` is gitignored, so `git pull` never touches it.

## 5. Fill in `.env`

```sh
cp .env.example .env
chmod 600 .env
```

Every setting is explained in the file. These are the ones to fill in:

| Setting | Value |
|---|---|
| `COMPOSE_PROFILES` | The profiles from step 1, comma separated, such as `slskd,tidarr`. Empty runs Aurral alone. |
| `PUID`, `PGID` | Your user and group IDs, from `id -u` and `id -g`. |
| `SLSK_USERNAME`, `SLSK_PASSWORD` | With slskd: a new Soulseek username and password you make up. |
| `SLSKD_WEB_PASSWORD` | With slskd: the password for slskd's web UI. |
| `SLSKD_API_KEY` | With slskd: a random key, for example from `openssl rand -hex 24`. |
| `TIDARR_ADMIN_PASSWORD` | With Tidarr: the password for Tidarr's web UI. |

The web UIs listen on `127.0.0.1` by default, so only the host itself can reach them. Set `BIND_ADDRESS=0.0.0.0` to reach them from your LAN over plain HTTP.

## 6. Start the stack

```sh
docker compose up -d
docker compose ps
```

The VPN container waits until its config is ready, so the first start takes about a minute. With the `https` profile, the first start also builds Caddy, which takes a few minutes. Every service with a health check should then show `healthy`.

## 7. Check the VPN

```sh
docker compose logs gluetun | grep 'Public IP'
docker compose exec aurral node -e 'fetch("https://ipinfo.io/ip").then(r=>r.text()).then(console.log)'
```

Both should show the VPN server's IP, never your home IP. Run `curl https://ipinfo.io/ip` on the host to compare.

## 8. Set up Aurral

If the web UIs are on `127.0.0.1`, open an SSH tunnel from your computer first:

```sh
ssh -N -L 3001:localhost:3001 -L 5030:localhost:5030 -L 8484:localhost:8484 you@your-host
```

1. Open `http://localhost:3001` and create the admin account.
2. Set **Settings > Library** to `/data/downloads/aurral`. Always use `/data/...` paths in the apps, never host paths.
3. With slskd: add it under **Settings > Downloads > Add source > slskd**, with URL `http://localhost:5030` and your `SLSKD_API_KEY`.

slskd's own web UI is at `http://localhost:5030`, with the login from `.env`.

## 9. Optional extras

Each of these has its own section in [docs/stack.md](docs/stack.md):

| Extra | What it takes |
|---|---|
| Tidarr | Sign in to Tidal from Tidarr's web UI, then add it as a source in Aurral. Do not skip the path mapping step, or every Tidarr download fails to import. |
| HTTPS | Set `HTTPS_DOMAIN`, `CADDY_DNS_PLUGIN` and `ACME_DNS` in `.env`, and point the domain's DNS at the host. |
| Port forwarding | Write a small provider script for your VPN, or set a forwarded port by hand in `SLSK_LISTEN_PORT`. |
| Backup | Create an SMB user on your NAS, then set the `BACKUP_SMB_` settings and `BACKUP_SCHEDULE` in `.env`. |

## Updating

```sh
cd /srv/musicbox
git pull
docker compose pull
docker compose build --pull
docker compose up -d
```

## Troubleshooting

### gluetun is unhealthy

Check `docker compose logs gluetun` and `docker compose logs wg-resolve`. The usual cause is a wrong or expired WireGuard config. On boards with no clock battery, it also fails after a power cut until the clock syncs, then recovers by itself.

### An app lost its connection after gluetun restarted

The stack restarts Aurral, slskd and Tidarr within a minute. `docker compose logs wg-resolve` shows when it did.

### Aurral cannot reach a server on your LAN

The VPN firewall blocks the LAN, which also blocks a media server there. Uncomment `FIREWALL_OUTBOUND_SUBNETS` in `compose.yaml` and set your LAN's subnet.

### Anything else

See Known issues in [docs/stack.md](docs/stack.md).
