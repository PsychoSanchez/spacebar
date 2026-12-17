---
type: workstation
created: 2026-12-16
tags: [workstation, coolify, cli, agents]
---

# Coolify CLI

Official CLI for the Coolify API, used for agent-driven handling of the [[Raspberry Pi]] Coolify instance.

## Install

- Installed 2026-12-16 via Homebrew tap: `brew install coollabsio/coolify-cli/coolify-cli` → `coolify` 1.12.0 (`/opt/homebrew/bin/coolify`).
- Update: `brew upgrade coolify-cli` (or `coolify update`).

## Configuration

- Config file: `~/.config/coolify/config.json` (mode `0600`, outside this vault). Contains contexts **with tokens in plaintext** — never copy it here.
- Context `berberrypi5` → `http://192.168.2.78:8000`, **default**; added 2026-12-16, `coolify context verify` → connection OK, auth valid, Coolify 4.7.11. Token created with `read`, `read:sensitive`, `deploy`; later the same day updates and deletes also succeeded. Copy in Bitwarden.
- Default placeholder contexts created on first run: `cloud` (empty token), `localhost` (dummy token).
- Target instance: `http://192.168.2.78:8000` (LAN only). `GET /api/health` → `OK`; `/api/v1/*` requires a bearer token.
- No `COOLIFY_TOKEN` env var exists; the token comes from the context or `--token`.

## API token

- Created in Coolify UI at `/security/api-tokens` (API access must be enabled in Settings).
- Store a copy in Bitwarden (item name: `Coolify API token (berberrypi5)`).
- Add without the token appearing in the terminal transcript: copy it, then run
  `coolify context add -d berberrypi5 http://192.168.2.78:8000 "$(pbpaste)"`, then clear the clipboard.
- Suggested scopes: `read`, `read:sensitive` (needed to export env vars for [[Dokploy Migration Plan]]), `deploy`. Avoid `root` unless needed — `coolify mcp enable` requires a root team token.

## Usage

```bash
coolify context verify
coolify server list
coolify project list
coolify resource list
coolify app list
coolify app env list <uuid>          # add -s / --show-sensitive only when exporting to Bitwarden
coolify deploy uuid <uuid>
```

- `--format json` for agent-friendly output.

## MCP

- Coolify has a **server-side MCP server** toggled with `coolify mcp enable|disable` (requires root team token). Not enabled yet.

## Related

- [[Raspberry Pi]]
- [[Dokploy Migration Plan]]
- [[OpenCode]], [[Claude]]
