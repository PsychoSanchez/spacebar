---
type: home
created: 2026-12-16
tags: [spaceber, index]
---

# Spaceber

Operations memory vault: what we manage, what we changed, why, and what comes next.
**Never store secrets here** — no passwords, private keys, session tokens, or API keys.

## Memory

- [[Context]] — people, machines, access paths, working conventions
- [[Decisions]] — choices made and their rationale
- [[Open Tasks]] — unresolved items and next steps
- [[2026-12-16]] — first journal entry (VPS, Tailscale, Pi, Cloudflare, OpenCode, Bitwarden, vault)
- [[2026-12-17]] — documentation refresh

## Infrastructure

- [[Contabo VPS]] — `vmd188874` / `62.171.158.98` / `100.95.182.41`
- [[Tailscale]] — tailnet devices, ACL/firewall exposure
- [[Local Network]] — `192.168.2.0/24` host inventory
- [[Cloudflare]] — zones, tunnels, Access
- [[Raspberry Pi]] — `berberrypi5`, local self-hosted app runner
- [[Dokploy Migration Plan]] — draft Coolify → Dokploy move for the Pi

## Workstation

- [[OpenCode]] — model, MCP servers, permissions
- [[Claude]] — Claude Code MCP configuration
- [[Bitwarden]] — CLI, MCP, SSH agent
- [[Coolify CLI]] — `coolify` CLI for the Pi's Coolify API
- [[AGENTS]] — workspace instructions for AI agents

## Quick access

```bash
# VPS over Tailscale (public port 22 is closed)
ssh -i ~/.ssh/blinked blinked@100.95.182.41

# Shared tmux session on the VPS (created if missing)
ssh -t -i ~/.ssh/blinked blinked@100.95.182.41 'tmux new -A -s ops'

# Raspberry Pi
ssh berberrypi5@192.168.2.78
ssh -t berberrypi5@192.168.2.78 'tmux new -A -s ops'
```
