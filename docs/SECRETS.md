# Secrets

The stack reads secrets from files under
`~/.config/container_stacks/secrets/`. The directory has mode 700 and each file
has mode 600. The repository tracks no real secret values.

## Create the directory

1. Run `install -d -m 700 ~/.config/container_stacks/secrets`.
2. Run `ls -ld ~/.config/container_stacks/secrets` and check for mode `drwx------`.

## Create each file

For each file with an example, copy it, replace every placeholder, and set
mode 600.

| File | Example | Purpose |
|---|---|---|
| `traefik.env` | `traefik/.env.example` | Cloudflare DNS-01 token |
| `cloudflare.env` | `scripts/cloudflare.env.example` | Cache purge token and zone ID |
| `blog-runlet.env` | `blog/runlet.env.example` | Blog updater bearer token |
| `static-updater-runlet.env` | `static-updater/runlet.env.example` | Static updater bearer token and proxy directory name |
| `static-updater-git.env` | `static-updater/git.env.example` | Read-only GitHub PAT |
| `traefik-users` | none | Basic auth users for the `qbt504` route |
| `qbittorrent-webui.env` | none | Local record of the dedicated qBittorrent WebUI credentials |
| `filebrowser.env` | none | FileBrowser JWT signing secret and admin password |
| `frps.toml` | none | frp server config: the client port, the allowed tunnel ports, and the relay login token |
| `traefik-frp.yaml` | none | Traefik routes for the tunneled downloader services |

1. Run `cp <example> ~/.config/container_stacks/secrets/<file>`.
2. Edit the new file and replace every placeholder.
3. Run `chmod 600 ~/.config/container_stacks/secrets/<file>`.

The qBittorrent WebUI password is stored as a hash in its state directory.
`qbittorrent-webui.env` is an optional plaintext record for entering the same
credentials in `qui` and `peerbanhelper`. No unit mounts it.

Create `filebrowser.env` with a JWT signing secret and an admin password:

1. Run `printf 'FILEBROWSER_JWT_TOKEN_SECRET=%s\nFILEBROWSER_ADMIN_PASSWORD=%s\n' "$(openssl rand -hex 32)" "$(openssl rand -hex 16)" > ~/.config/container_stacks/secrets/filebrowser.env`.
2. Run `chmod 600 ~/.config/container_stacks/secrets/filebrowser.env`.

The unit reapplies the admin password on every restart, so treat this file as
the source of truth and do not change the password in the Web UI.

Create `traefik-users` from the `USER_HTPASSWD` value on the old Tokyo host.
The file holds one `user:hash` line. Do not add it to a tracked file.

## Create the frps config

The frp ports stay out of the repository. Create the server config at
`~/.config/container_stacks/secrets/frps.toml` before the first start:

```toml
bindPort = <frps-port>
kcpBindPort = <frps-port>

allowPorts = [
  { single = <ssh-port> },
  { single = <qbt-port> },
  { single = <files-port> },
]

auth.method = "token"
auth.token = <relay-token>
```

Add one `single` entry for each forwarded port. Generate the token with
`openssl rand -hex 32`. Every `frpc` client must set the same `auth.token`, or
the relay rejects it with `token in login doesn't match token from
configuration`.

Publish the client and SSH ports through a Quadlet drop-in.

1. Run `install -d -m 700 ~/.config/containers/systemd/frps.container.d`.
2. Create `~/.config/containers/systemd/frps.container.d/10-ports.conf`.
3. Add these lines:

   ```ini
   [Container]
   PublishPort=<frps-port>:<frps-port>
   PublishPort=<ssh-port>:<ssh-port>
   ```

4. Run `chmod 600 ~/.config/containers/systemd/frps.container.d/10-ports.conf`.
5. Run `systemctl --user daemon-reload`.

The drop-in stays outside the worktree. `scripts/install.sh` does not touch it.

## Create the frp route file

Create `~/.config/container_stacks/secrets/traefik-frp.yaml` with the routes
for the tunneled services:

```yaml
http:
  services:
    qbt_504:
      loadBalancer:
        servers:
          - url: "http://frp_server:<qbt-port>"
    files_504:
      loadBalancer:
        servers:
          - url: "http://frp_server:<files-port>"
  routers:
    qbt_504:
      rule: "Host(`qbt504.quitw.org`)"
      entryPoints:
        - "websecure"
      service: "qbt_504"
      middlewares:
        - "compressor"
        - "user_auth"
      tls:
        certResolver: "cloudflare"
    files_504:
      rule: "Host(`files504.quitw.org`)"
      entryPoints:
        - "websecure"
      service: "files_504"
      middlewares:
        - "compressor"
      tls:
        certResolver: "cloudflare"
```

## Token permissions

The Cloudflare DNS-01 token needs DNS edit permission for the zone. The cache
purge token needs cache purge permission only. The GitHub token is a
fine-grained PAT with contents read-only on the proxy config repository.

Generate the two Runlet bearer tokens with `openssl rand -hex 32`.

`STATIC_PROXY_DIR` names the proxy snapshot directory under the static site.
Treat the value as a secret. Do not add it to a tracked file.

## Check the result

1. Run `stat -c '%a %n' ~/.config/container_stacks/secrets/*`.
2. Check that every file reports mode `600`.
3. Check that `git status --short` reports no new files.
