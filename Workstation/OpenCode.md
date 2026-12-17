---
type: workstation
created: 2026-12-16
tags: [workstation, opencode, tools]
---

# OpenCode

## Version and config

- CLI: `opencode v2.5.1`
- Global config: `~/.config/opencode/opencode.json`
- CLI/TUI config: `~/.config/opencode/cli.json`
- Config reloads live; `/reload` forces full reload. No restart needed after config edits.

## Default model

- `model`: `opencode-go/deepseek-v4.1-flash`
- Displayed as **OpenCode Go DeepSeek V4.1 Flash 1214** (provider `opencode-go`).
- Previous default was local `bonsaimlx/bonsai2`.
- Other local providers preserved in config: `bonsaimlx`, `omlx`, `ollama`. (Config contains a local oMLX API key — do not copy config contents into this vault.)

## MCP servers

| Server | Status | Notes |
|---|---|---|
| `bitwarden` | disabled | `/opt/homebrew/bin/npx -y @bitwarden/mcp-server@2026.7.0`; has `"disabled": true` |
| `playwright` | disabled | `npx @playwright/mcp@latest`; `"disabled": true` |
| `github` | enabled, **failing** (HTTP 400, 2026-12-17) | remote `https://api.githubcopilot.com/mcp/`, `oauth: false`, header `Authorization: Bearer {env:GITHUB_PERSONAL_ACCESS_TOKEN}` |

- Bitwarden MCP was verified connected (59 tools) before being disabled.
- GitHub added 2026-12-16 with `opencode mcp add --global --url https://api.githubcopilot.com/mcp/ --header 'Authorization=Bearer {env:GITHUB_PERSONAL_ACCESS_TOKEN}'`.
- Hosted GitHub endpoint does not support DCR/OAuth in OpenCode; PAT auth required (`oauth: false`).
- **Env interpolation note:** initial `{env:GITHUB_PERSONAL_ACCESS_TOKEN}` failed with HTTP 400 `Authorization header is badly formatted` because the running OpenCode service had not inherited the shell env (PAT was exported in `~/.zshrc` line 15 after the TUI/service started). A temporary file-backed fix (`{file:...}` + `~/.config/opencode/secrets/github_pat`) worked (`✓ github connected`, 49 tools), then was reverted at user request to `{env:GITHUB_PERSONAL_ACCESS_TOKEN}`; secret file and dir removed. Still failing on 2026-12-17: run `opencode service restart` from a shell that has the variable, then check `opencode mcp list`.
- Optional: limit GitHub toolsets via `X-MCP-Toolsets` header to reduce context/tool count (e.g. `repos,issues,pull_requests`).

## Permissions (added 2026-12-16)

Global `permissions` array for Bitwarden (last matching rule wins):

- Deny `bitwarden_*`
- Allow: `bitwarden_status`, `bitwarden_unlock`, `bitwarden_lock`, `bitwarden_sync`, `bitwarden_generate`
- Ask: `bitwarden_list`, `bitwarden_get`

Effect observed: denied tools removed from live tool catalog; `bitwarden` MCP later disabled entirely by default.

## Pre-existing config

- Existing keys preserved untouched: `agent` (disable explore, restrict build task), `subagent_depth: 1`, local provider definitions, `mcp.servers`.
- These are V1-style fields still accepted in V2; migration optional (see [[Open Tasks]]).

## Related

- [[Bitwarden]]
- [[Decisions]]

## Project MCP: Cloudflare (this repo only)

- `opencode.json` at the vault root: remote server `cloudflare` (`https://mcp.cloudflare.com/mcp`), OAuth; no token in the repo.
- Connected 2026-12-16. It exposes one tool per API operation (`cloudflare_<product>_<operation>`), used through Code Mode.
- Permissions: `cloudflare_docs` and `cloudflare_search` allowed; every API operation (reads and writes) is set to ask.
- Sign in: `/mcps` → `cloudflare`. Grant Tunnel, Access and DNS permissions (plus `Access: Organizations Write` to rename the organization). Change scopes with `opencode mcp logout cloudflare` and sign in again.

