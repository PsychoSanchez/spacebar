---
type: memory
created: 2026-12-16
tags: [memory, context]
---

# Context

## Scope

Spaceber is the operations memory for the VPS, Tailscale network, and local OpenCode/Bitwarden workstation setup. It is an Obsidian vault tracked with Git.

## People and accounts

- Owner: Aleksandr Aronov
- Tailscale tailnet account: `adreceiver73@`
- VPS SSH user: `blinked` (has `sudo` and `docker` groups)

## Machines

| Machine | Tailnet IP | LAN / Public IP | Notes |
|---|---|---|---|
| MacBook Pro (`aleksandrs-macbook-pro`) | `100.93.149.97` | LAN `192.168.2.30` | Local workstation, macOS |
| Contabo VPS (`vmd188874` / `contabo-blinked`) | `100.95.182.41` | Public `62.171.158.98` | Ubuntu 24.04.4 LTS, public SSH closed |
| `berberrypi5` | — | LAN `192.168.2.78` | Raspberry Pi on local LAN |

## Access paths

- VPS SSH is **tailnet-only**: `ssh -i ~/.ssh/blinked blinked@100.95.182.41`
- Public `62.171.158.98:22` times out by design (UFW).
- Shared terminal session: tmux session `ops` on the VPS, driven via `tmux send-keys` and read via `tmux capture-pane`; user can attach with `ssh -t -i ~/.ssh/blinked blinked@100.95.182.41 'tmux attach -t ops'`.
- Emergency fallback for VPS access: Contabo web VNC console.
- Bitwarden SSH agent socket (Mac App Store build): `~/Library/Containers/com.bitwarden.desktop/Data/.bitwarden-ssh-agent.sock`, exported as `SSH_AUTH_SOCK`.

## Working conventions

- Prefer the shared tmux session for sudo work on the VPS; user types sudo passwords directly in the pane, agent does not capture while password is entered.
- Verify changes after applying them (health checks, effective config, external reachability).
- Never commit secrets to this vault or paste them into notes.
- Keep config changes small and preserve unrelated settings.
