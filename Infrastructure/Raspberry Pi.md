---
type: infrastructure
created: 2026-12-16
tags: [infrastructure, raspberry-pi, self-hosting]
---

# Raspberry Pi (`berberrypi5`)

Target role: local self-hosted app runner.

## Access

```bash
ssh -i ~/.ssh/berberry5 berberrypi5@192.168.2.78
ssh -t -i ~/.ssh/berberry5 berberrypi5@192.168.2.78 'tmux attach -t ops'
```

- Tailscale 1.106.6 (installed 2026-12-16): `100.123.58.31`, `--accept-dns=false` (the Pi runs Pi-hole), node key expires 2027-06-14.
- Over the tailnet: `ssh -o HostKeyAlias=192.168.2.78 -i ~/.ssh/berberry5 berberrypi5@100.123.58.31`
- SSH is **key-only** since 2026-12-16 (`/etc/ssh/sshd_config.d/00-spaceber-hardening.conf`); `root` is key-only for Coolify. Console login still takes a password.
- Bitwarden SSH agent key `berberrypi5` verified, so `ssh berberrypi5@192.168.2.78` works without `-i`.
- Unknown second key (`SHA256:VJkU+mwVL9euWkBztcaapdaFyStHLdtDZMUgVqVa7q8`, not a Coolify key) removed 2026-12-16; previous file is `~/.ssh/authorized_keys.bak-20261216` on the Pi.
- User `berberrypi5` has **passwordless sudo** and is in the `docker` group.
- Private key `~/.ssh/berberry5` has no passphrase.
- Ghostty: `xterm-ghostty` terminfo installed in `~/.terminfo` on the Pi (2026-12-16) to fix `missing or unsuitable terminal`. Reinstall with `infocmp -x xterm-ghostty | ssh <pi> -- tic -x -`.
- Harmless `setlocale: LC_CTYPE: cannot change locale (UTF-8)` warning comes from the Mac's `LC_CTYPE=UTF-8` being forwarded.

## Current state (after maintenance, 2026-12-16)

- Raspberry Pi 5 Model B Rev 1.1, Debian 13 (trixie), kernel `6.18.65+rpt-rpi-2712`
- Full upgrade done (531 upgraded, 49 new, removed `libcamera0.5` and `pcmanfm`), rebooted, 0 upgradable
- Docker 29.10.2; 24 GB of 96 GB used; 56.5 °C, `throttled=0x0`
- `rpi-eeprom-update.service` shows failed: the bootloader version is frozen (`FREEZE_VERSION=1`), so it skips the update. Left as is.
- 25 packages are autoremovable (not removed)
- No `ufw` or `fail2ban`
- MongoDB 8.x has startup problems on kernels 6.19+ (SERVER-125742); check before a future kernel upgrade
- Pre-upgrade backup (Coolify DB and `.env`/SSH keys, Pi-hole, package list): `~/backups/pre-upgrade-20261216/` on the Pi and `~/backups/berberrypi5/` on the Mac. Contains secrets; keep out of this vault.

## Coolify CLI

- `coolify` 1.12.0 on the Mac, default context `berberrypi5` (`http://192.168.2.78:8000`). The API token stays in the CLI's own config.
- Check with `coolify context verify` and `coolify resource list`.

## Running services

- Coolify 4.7.11 (UI on port `8000`) with `coolify-db`, `coolify-redis`, `coolify-sentinel`, `coolify-proxy` (Traefik v3.6 on `80`/`443`/`8080`)
- Pi-hole (DNS `53`, `67/udp` published, web `25080`/`25443`)
- `cloudflared` (host service)
- Coolify-deployed containers on ports `3001`, `3333`, `7788`, `8888`, `9000-9001`, plus a Dragonfly instance

## Problems found

### gluetin-windscribe (fixed 2026-12-16)

- The Dockerfile health check got `401` from Gluetun's control server; the VPN itself worked. Now uses `/gluetun-entrypoint healthcheck` and reports healthy.
- Rollback image was removed by the 2026-12-16 cleanup; original Dockerfile in `~/backups/berberrypi5/` on the Mac (may contain keys).
- HTTP proxy on `8888` has no password (LAN reachable).
- **In use by `kaafix-rs`** (`GLUETUN_PROXY=http://gluetun.internal:8888`, open connection confirmed 2026-12-16). Do not stop it without checking.

### Disabled services (2026-12-16)

`lightdm` (no display attached; default target now `multi-user.target`), `cups`, `cups-browsed`, `bluetooth`, `ModemManager`, `nfs-blkmap`, `rpcbind`, `wayvnc-control`.

Undo: `sudo systemctl enable --now <unit>`; desktop: `sudo systemctl set-default graphical.target && sudo systemctl enable --now lightdm`.

### Exposure

- 2026-12-16: scan from the VPS of the home IP found none of 17 tested TCP ports open.
- Coolify `sslip.io` domains still use an old home IP (`79.244.152.125`; now `84.177.212.121`, dynamic).

### Prelive MongoDB (diagnosed 2026-12-16)

- Cause: checksum failure in `WiredTiger.wt` (20 KB block at offset 69632). Not the 16K page size.
- Data files last changed 2026-10-21; 12 collection files, ~350 KB in total.
- **Resolved 2026-12-16:** data not needed, so started an empty database; app login OK and app healthy. Old files are in `corrupt-20261216/` inside the volume (459 MB).
- `mongod --repair` on a copy failed (`Unable to find metadata for file:index-...`). Original volume not modified.
- Archive: `~/backups/mongodb-prelive-20261216-2123.tar.gz` on the Pi and `~/backups/berberrypi5/` on the Mac (SHA-256 verified).
- Repair copy volume removed. Old archives and `corrupt-20261216/` can be deleted when no longer wanted.
- Coolify has no scheduled database backups.

## Agent access and migration

- Coolify API reachable at `http://192.168.2.78:8000/api` (health `OK`); managed from the Mac with [[Coolify CLI]] (token pending).
- Memory cgroup is **disabled** (`cmdline.txt` lacks `cgroup_enable=memory`), so `docker stats` shows `0B` for all containers.
- Measured 2026-12-16: Coolify stack ~0.6–0.8 GB RSS; largest process is the Next.js app (~1.4 GB). Swap in use (~600 MB).
- Full resource inventory and a draft move to Dokploy: [[Dokploy Migration Plan]].

## Related

- [[Coolify CLI]]
- [[Dokploy Migration Plan]]

- [[Local Network]]
- [[Contabo VPS]]

## Stopped apps

- 2026-12-16: `Prelive Bloq Planner` stopped at the user's request (app and MongoDB; volume kept). Start: `coolify app start jokoosssgow8c00osc00kok0`.
- `docker stats` reports `0B` memory: per-container memory accounting is off, so use `ps` to compare memory use.

## Inventory and public routes (2026-12-16)

`cloudflared` (remotely managed tunnel) publishes, despite no open router ports:

| Hostname | Target | Response |
|---|---|---|
| `coolify.psychosanchez.com` | `:8000` | Coolify login page, no Cloudflare Access redirect |
| `github-webhook.psychosanchez.com` | `:8000` | same Coolify login page |
| `bolt-wrapped-2025.alexaronov.work` | `:3333` | 200 |
| `prelive-bloq-planner.psychosanchez.com` | `:3001` | 502 (app stopped) |
| `yt.psychosanchez.com` | `:3322` | 502 (`invidious-stack` exited) |

- In use: Coolify, Pi-hole, `kaafix-rs` (depends on Gluetun, Dragonfly, MinIO).
- `kaafix-rs` currently logs `MinIO client not initialized`. MinIO writes to `/miniodata` inside the container while the volume is mounted at `/data`, so its objects are lost on redeploy.
- GitHub runner: newest job log found is from 2025-12-05.

## Cleanup (2026-12-16)

- Removed: GitHub Actions runner (no workflow used it; GitHub drops the offline entry after 14 days), unused images, test container, old MongoDB files and repair archives. Freed 6.4 GB (16 GB used).
- Stopped, **awaiting deletion** (CLI token has no delete permission): `invidious-stack`, `Prelive Bloq Planner`, `precious-puma` (bolt-wrapped-2025), standalone MongoDB.
- Coolify database dump before cleanup: `~/backups/berberrypi5/coolify-db-before-cleanup-20261216.dump` on the Mac (contains secrets).
- No Cloudflare CLI or MCP configured. Option: official API MCP server `https://mcp.cloudflare.com/mcp` (OAuth, selectable permissions).

