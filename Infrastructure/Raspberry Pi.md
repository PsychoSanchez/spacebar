---
type: infrastructure
created: 2026-12-16
tags: [infrastructure, raspberry-pi, self-hosting]
---

# Raspberry Pi (`berberrypi5`)

Role: local self-hosted app runner. State checked 2026-12-17.

## Access

```bash
ssh berberrypi5@192.168.2.78                      # LAN, Bitwarden agent key
ssh -i ~/.ssh/berberry5 berberrypi5@192.168.2.78  # key file
ssh -o HostKeyAlias=192.168.2.78 berberrypi5@100.123.58.31   # tailnet
ssh -t berberrypi5@192.168.2.78 'tmux new -A -s ops'         # shared tmux session
```

- SSH is **key-only** (`/etc/ssh/sshd_config.d/00-spaceber-hardening.conf`). `root` accepts only Coolify's key. Console login still takes a password.
- The user accepts one key (`berberrypi5`). An unknown second key (`SHA256:VJkU+mwVL9euWkBztcaapdaFyStHLdtDZMUgVqVa7q8`) was removed; previous file: `~/.ssh/authorized_keys.bak-20261216`.
- User `berberrypi5` has **passwordless sudo** and is in the `docker` group.
- Private key `~/.ssh/berberry5` on the Mac has no passphrase.
- Tailscale 1.106.6, `--accept-dns=false` (the Pi runs Pi-hole), node key expires 2027-06-14.
- Ghostty: if `missing or unsuitable terminal` appears, run `infocmp -x xterm-ghostty | ssh berberrypi5@192.168.2.78 -- tic -x -`.
- The `setlocale: LC_CTYPE` warning comes from the Mac forwarding `LC_CTYPE=UTF-8`; harmless.

## System

- Raspberry Pi 5 Model B Rev 1.1, Debian 13 (trixie), kernel `6.18.65+rpt-rpi-2712`
- 8 GB RAM (~6.4 GB available), 16 GB of 96 GB disk used
- 0 upgradable packages, 25 autoremovable
- `rpi-eeprom-update.service` shows failed because the bootloader version is frozen (`FREEZE_VERSION=1`). Left as is.
- No `ufw` or `fail2ban`
- Memory cgroup is disabled (`cmdline.txt` lacks `cgroup_enable=memory`), so `docker stats` shows `0B`; use `ps`.
- MongoDB 8.x has startup problems on kernels 6.19+ (SERVER-125742); check before running it after a kernel upgrade.

## Running

10 containers, all healthy:

| Resource | Ports | Notes |
|---|---|---|
| Coolify 4.7.11 (`coolify`, `-db`, `-redis`, `-sentinel`) | `8000`, `6001-6002` | manage with [[Coolify CLI]] |
| `coolify-proxy` (Traefik 3.6) | `80`, `443`, `8080` | |
| `pihole` | `53`, `67/udp`, `25080`, `25443` | DNS for the LAN |
| `kaafix-rs` | `7788` | push-to-deploy; uses the three below |
| `gluetin-windscribe` | `8888` | HTTP proxy, **no password** |
| `minio` | `9000-9001` | image cache for kaafix |
| `dragonfly` | internal | cache for kaafix |

Host services: `docker`, `cloudflared`, `tailscaled`, `ssh`, `NetworkManager`, `avahi-daemon`.

## Disabled services

`lightdm` (no display attached; default target is `multi-user.target`), `cups`, `cups-browsed`, `bluetooth`, `ModemManager`, `nfs-blkmap`, `rpcbind`, `wayvnc-control`.

Undo: `sudo systemctl enable --now <unit>`; desktop: `sudo systemctl set-default graphical.target && sudo systemctl enable --now lightdm`.

## Push-to-deploy

- `kaafix`: push to `main` → GitHub webhook `726026174` → `github-webhook.psychosanchez.com` → Coolify deploys `kaafix-rs`. The secret lives in Coolify and GitHub.
- Verified 2026-12-16 with a GitHub test push. The repo has no CI workflows, so nothing tests a commit before it deploys.

## Exposure

- Public access goes through the Cloudflare tunnel; routes are in [[Cloudflare]].
- 2026-12-16: a scan from the VPS found none of 17 tested TCP ports open on the home IP. A port scan does not show tunnel routes.
- Coolify `sslip.io` domains (gluetin, minio) use an old home IP (`79.244.152.125`; on 2026-12-16 it was `84.177.212.121`, dynamic).

## Known quirks

- **gluetin-windscribe:** the old health check got `401` from Gluetun's control server although the VPN worked. It now uses `/gluetun-entrypoint healthcheck`. `kaafix-rs` depends on the proxy (`GLUETUN_PROXY`); check before stopping it. Original Dockerfile: `~/backups/berberrypi5/gluetun.Dockerfile.orig` on the Mac (may contain keys).
- **minio:** the server writes to `/miniodata` inside the container while the host directory is mounted at `/data`, so objects are lost when minio is redeployed.

## Removed on 2026-12-16

- Apps: `Prelive Bloq Planner` (with its MongoDB), `precious-puma` (bolt-wrapped-2025), `invidious-stack`, standalone MongoDB; 3 empty Coolify projects; 2 deploy keys (also on GitHub).
- GitHub Actions runner (no workflow used it), unused images, networks and volumes, desktop remnants. 6.4 GB freed by the file and image cleanup.
- History: the prelive MongoDB crash loop was a corrupt `WiredTiger.wt`; `mongod --repair` failed and the data was not needed.

## Backups on the Mac

`~/backups/berberrypi5/` — Coolify database dumps, pre-upgrade Coolify/Pi-hole archives, Cloudflare settings before cleanup. Contains secrets; keep out of this vault. No scheduled backups exist.

## Related

- [[Coolify CLI]]
- [[Dokploy Migration Plan]]
- [[Cloudflare]]
- [[Local Network]]
- [[Contabo VPS]]
