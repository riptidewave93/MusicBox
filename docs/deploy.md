# Deploy

The repo is the working copy. Changes are made locally, synced to the host that runs the stack, then applied there.

## Host setup

1. Install a container runtime with Compose, such as Docker with the Compose plugin.
2. Create the project and data folders, owned by the deploy user:
   `sudo install -d -o $USER -g $USER /srv/musicbox /srv/volumes`
3. Create each app's data folders, as listed in `stack.md` under Setup.
4. Make sure the container runtime starts at boot, such as `systemctl is-enabled docker`.

## Sync and apply

```sh
rsync -a --delete --exclude /.git/ ./ <host>:/srv/musicbox/
ssh <host> 'cd /srv/musicbox && docker compose up -d'
```

`--delete` makes `/srv/musicbox` a mirror of the local copy, so never edit files on the host directly. `-a` keeps the `private/` and `.env` permissions. App data lives outside the project folder, so the sync never touches it.
