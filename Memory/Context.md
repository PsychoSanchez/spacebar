---
type: memory
created: 2026-12-16
tags: [memory, context]
---

# Context

## Scope

Spaceber is the operations memory for the VPS, Raspberry Pi, Tailscale network, Cloudflare, and local workstation setup. It is an Obsidian vault tracked with Git.

## People and accounts

- Owner: Aleksandr Aronov
- Tailscale tailnet account: `adreceiver73@`
- VPS SSH user: `blinked` (has `sudo` and `docker` groups)
- GitHub: `PsychoSanchez`
- Cloudflare zones: `psychosanchez.com`, `alexaronov.work`

## Machines

| Machine | Tailnet IP | LAN / Public IP | Notes |
|---|---|---|---|
| MacBook Pro (`aleksandrs-macbook-pro`) | `100.93.149.97` | LAN `192.168.2.30` | Local workstation, macOS |
| Contabo VPS (`vmd188874` / `contabo-blinked`) | `100.95.182.41` | Public `62.171.158.98` | Ubuntu 24.04.4 LTS, public SSH closed |
| `berberrypi5` | `100.123.58.31` | LAN `192.168.2.78` | Raspberry Pi 5, local app runner, see [[Raspberry Pi]] |

## Access paths

- VPS SSH is **tailnet-only**: `ssh -i ~/.ssh/blinked blinked@100.95.182.41`
- Public `62.171.158.98:22` times out by design (UFW).
- Shared terminal session: tmux session `ops` on the VPS, driven via `tmux send-keys` and read via `tmux capture-pane`; attach with `ssh -t -i ~/.ssh/blinked blinked@100.95.182.41 'tmux new -A -s ops'`. The session was closed 2026-12-16 and is created on demand.
- Emergency fallback for VPS access: Contabo web VNC console.
- Raspberry Pi SSH (key-only; LAN or tailnet `100.123.58.31`): `ssh berberrypi5@192.168.2.78`; shared tmux session `ops`.
- Coolify: `http://192.168.2.78:8000` on the LAN, `coolify.psychosanchez.com` through Cloudflare Access, or the [[Coolify CLI]].
- Windscribe (firewall on) on the Mac coincided with TCP to the VPS tailnet IP timing out on 2026-12-16; suspected cause, not verified.
- Bitwarden SSH agent socket (Mac App Store build): `~/Library/Containers/com.bitwarden.desktop/Data/.bitwarden-ssh-agent.sock`, exported as `SSH_AUTH_SOCK`.

## Working conventions

- Prefer the shared tmux session for sudo work on the VPS; user types sudo passwords directly in the pane, agent does not capture while password is entered.
- Verify changes after applying them (health checks, effective config, external reachability).
- Never commit secrets to this vault or paste them into notes.
- Keep config changes small and preserve unrelated settings.
