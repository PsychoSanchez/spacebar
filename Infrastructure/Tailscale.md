---
type: infrastructure
created: 2026-12-16
tags: [infrastructure, tailscale, network]
---

# Tailscale

## Tailnet

- Account: `adreceiver73@`
- Managed control plane (not self-hosted Headscale) — see [[Decisions]].

## Devices

| Name | Tailnet IP | OS | Notes |
|---|---|---|---|
| `vmd188874` / `contabo-blinked` | `100.95.182.41` | Linux | Contabo VPS; `tailscale 1.106.6` |
| `berberrypi5` | `100.123.58.31` | Linux | Raspberry Pi; `tailscale 1.106.6`, `--accept-dns=false`, see [[Raspberry Pi]] |
| `aleksandrs-macbook-pro` | `100.93.149.97` | macOS | MacBook Pro; app `1.106.6` via Homebrew cask `tailscale-app` |

- Connection verified direct (`direct [2a02:c207:3018:8874::1]:41641`), not DERP-relayed.
- Ping from Mac: 3/3 received, ~41 ms avg.
- SSH from Mac over tailnet works.

## VPS setup notes

- Installed via `curl -fsSL https://tailscale.com/install.sh | sh` (Ubuntu noble repo).
- Auth flow used `sudo tailscale up` and browser link; user authenticated.
- UFW allows all incoming traffic on `tailscale0`:

```bash
sudo ufw allow in on tailscale0
```

- Public SSH port 22 removed from UFW; tailnet SSH only.

## Mac setup notes

- `brew install --cask tailscale` (downloads cask `tailscale-app`); installer requires admin password interactively.
- Open app and log in with same tailnet account.

## Future options

- Tailnet Lock to reduce trust in the hosted coordination server.
- Custom DERP only if relay sovereignty is needed.
