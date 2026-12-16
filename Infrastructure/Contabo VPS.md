---
type: infrastructure
created: 2026-12-16
tags: [infrastructure, vps, contabo]
---

# Contabo VPS

## Identity

- Hostname: `vmd188874`
- Tailscale name: `contabo-blinked`
- Public IP: `62.171.158.98`
- Tailnet IP: `100.95.182.41`
- OS: Ubuntu 24.04.4 LTS
- Resources: 8 GB RAM, 145 GB disk (~15% used), no swap

## Access

- SSH over Tailscale only:

```bash
ssh -i ~/.ssh/blinked blinked@100.95.182.41
```

- Public `62.171.158.98:22` is closed by UFW and times out.
- Shared tmux session:

```bash
ssh -t -i ~/.ssh/blinked blinked@100.95.182.41 'tmux attach -t ops'
```

- Emergency fallback: Contabo web VNC console.
- User `blinked` is in `sudo` and `docker` groups.

## Services

| Container | Port | Restart policy | State |
|---|---|---|---|
| `lego-planner-app` | `127.0.0.1:3000` | `always` | healthy, HTTP 200 on `/` and `/api/health` |
| `lego-planner-mongodb` | `127.0.0.1:27017` | `always` | healthy |
| `cloudflared` | outbound tunnel | `unless-stopped` | running; ingress `bloq-planner.psychosanchez.com` → `http://lego-planner-app:3000` |

Other containers: several old exited one-offs from ~10 months ago (`gracious_euclid`, `nice_cartwright`, `cranky_mendeleev`, `determined_germain`).

Host-level `mongod --auth --bind_ip_all` also runs as user `999` alongside the Docker MongoDB — verify whether intentional.

## Security posture

- UFW: active; default deny incoming/outgoing allowed; rules only `Anywhere on tailscale0 ALLOW IN` (v4 + v6); logging low.
- Fail2ban: `sshd` jail active (banned IPs at audit time, total 5).
- sshd effective: `permitrootlogin no`, `passwordauthentication no`, `kbdinteractiveauthentication no`, `x11forwarding no`, `pubkeyauthentication yes`, port 22.
- Hardening drop-in: `/etc/ssh/sshd_config.d/00-hardening.conf` → `X11Forwarding no`.
- Only `blinked` has a login shell besides root; `authorized_keys` has one ed25519 key.
- `unattended-upgrades` active.
- Updates applied 2026-12-16; reboot completed; 0 upgradable packages.

## Operational notes

- 2026-12-16: `cloudflared` was found exited since 2026-10-18; restarted and policy changed to `unless-stopped`.
- Reboot verified clean: `lego-planner-app`, `lego-planner-mongodb`, `cloudflared` all auto-started; 0 failed units.
- See [[Tailscale]] and [[Decisions]].
