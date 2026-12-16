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

- LAN only; Tailscale is not installed.
- User `berberrypi5` has **passwordless sudo** and is in the `docker` group.
- Private key `~/.ssh/berberry5` has no passphrase.
- Ghostty: `xterm-ghostty` terminfo installed in `~/.terminfo` on the Pi (2026-12-16) to fix `missing or unsuitable terminal`. Reinstall with `infocmp -x xterm-ghostty | ssh <pi> -- tic -x -`.
- Harmless `setlocale: LC_CTYPE: cannot change locale (UTF-8)` warning comes from the Mac's `LC_CTYPE=UTF-8` being forwarded.

## Current state (checked 2026-12-16)

- Raspberry Pi 5 Model B Rev 1.1, Debian 13 (trixie), kernel `6.12.47+rpt-rpi-2712`, page size 16K
- 8 GB RAM (~3.1 GB available), 2 GB zram swap, 96 GB SD card (24% used)
- 55.4 °C, `throttled=0x0`, uptime 17 days
- 532 packages upgradable (per the existing apt cache)
- Failed unit: `rpi-eeprom-update.service`
- No `ufw` or `fail2ban`
- `tmux` 3.5a installed 2026-12-16; session `ops` created

## Running services

- Coolify 4.7.11 (UI on port `8000`) with `coolify-db`, `coolify-redis`, `coolify-sentinel`, `coolify-proxy` (Traefik v3.6 on `80`/`443`/`8080`)
- Pi-hole (DNS `53`, `67/udp` published, web `25080`/`25443`)
- GitHub Actions runner `actions.runner.PsychoSanchez-bloq-planner.berberrypi5`
- `cloudflared` (host service)
- Coolify-deployed containers on ports `3001`, `3333`, `7788`, `8888`, `9000-9001`, plus a Dragonfly instance

## Problems found

| Container | State |
|---|---|
| `mongodb-jokoosssgow8c00osc00kok0-*` (`mongo:latest`) | crash loop, exit 133, 24708 restarts, not OOM |
| `app-jokoosssgow8c00osc00kok0-*` (`lego-planner:prelive`) | unhealthy |
| `g0c800sssw4480sgocsg0o4g-*` (port `8888`) | unhealthy |

### Prelive MongoDB (diagnosed 2026-12-16)

- Cause: checksum failure in `WiredTiger.wt` (20 KB block at offset 69632). Not the 16K page size.
- Data files last changed 2026-10-21; 12 collection files, ~350 KB in total.
- Container **stopped** 2026-12-16. The app cannot resolve `mongodb` while it is down.
- `mongod --repair` on a copy failed (`Unable to find metadata for file:index-...`). Original volume not modified.
- Archive: `~/backups/mongodb-prelive-20261216-2123.tar.gz` on the Pi and `~/backups/berberrypi5/` on the Mac (SHA-256 verified).
- Leftover: volume `spaceber-mongo-repair-20261216-2123` (repair copy), script `~/spaceber/mongo-backup-repair.sh`.
- Coolify has no scheduled database backups.

## Related

- [[Local Network]]
- [[Contabo VPS]]
