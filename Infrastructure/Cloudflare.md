---
type: infrastructure
created: 2026-12-16
tags: [infrastructure, cloudflare, tunnel]
---

# Cloudflare

Managed through the project-scoped MCP server, see [[OpenCode]].

## State (read 2026-12-16, nothing changed)

- Zones: `psychosanchez.com`, `alexaronov.work`
- Zero Trust org `alexaronov.cloudflareaccess.com`; login method: one-time PIN; **no Access applications**

| Tunnel | Status | Routes |
|---|---|---|
| `berberrypi5` | healthy | `coolify.`, `github-webhook.`, `prelive-bloq-planner.`, `yt.` (`psychosanchez.com`), `bolt-wrapped-2025.alexaronov.work` |
| `contabo-blinked` | healthy | `bloq-planner.psychosanchez.com` |
| `bloq-planner-ber6` | down | `food-skus-stats.psychosanchez.com` |

- Dangling DNS (tunnel not listed): `bloq-planner-1.`, `food-sku-stats.psychosanchez.com`
- Coolify has no GitHub App; none of its 6 recorded deployments came from a webhook.

## Related

- [[Raspberry Pi]]
- [[Contabo VPS]]
