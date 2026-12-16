---
type: infrastructure
created: 2026-12-16
tags: [infrastructure, cloudflare, tunnel]
---

# Cloudflare

Managed through the project-scoped MCP server, see [[OpenCode]].

## State (changed and verified 2026-12-16)

- Zones: `psychosanchez.com`, `alexaronov.work` (no DNS tunnel records left in the latter)
- Zero Trust org `alexaronov.cloudflareaccess.com`; login method: one-time PIN
- Access app `Coolify` on `coolify.psychosanchez.com`, policy `Coolify owner` (two allowed emails: owner plus a `mozmail.com` relay alias), 24 h sessions

| Tunnel | Route | Protection |
|---|---|---|
| `berberrypi5` | `coolify.psychosanchez.com` → `:8000` | Cloudflare Access |
| `berberrypi5` | `github-webhook.psychosanchez.com` → `:8000` | only `^/webhooks/source/github/events(/manual)?$`, otherwise 404 |
| `contabo-blinked` | `bloq-planner.psychosanchez.com` | unchanged |

- Keep the webhook path rule fully anchored: with `^/webhooks/`, `/webhooks/../login` reached the Coolify login.
- Removed: DNS for `prelive-bloq-planner`, `yt`, `bolt-wrapped-2025`, `bloq-planner-1`, `food-sku-stats`, `food-skus-stats`; tunnel `bloq-planner-ber6`.
- Previous settings: `~/backups/berberrypi5/cloudflare-before-20261216.json` on the Mac.

## Related

- [[Raspberry Pi]]
- [[Contabo VPS]]
