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
| `github` | connected | remote `https://api.githubcopilot.com/mcp/`, `oauth: false`, header `Authorization: Bearer {file:~/.config/opencode/secrets/github_pat}`; 49 tools exposed |

- Bitwarden MCP was verified connected (59 tools) before being disabled.
- GitHub added 2026-12-16 with `opencode mcp add --global --url https://api.githubcopilot.com/mcp/ --header 'Authorization=Bearer {env:GITHUB_PERSONAL_ACCESS_TOKEN}'`, then adjusted to PAT from secret file.
- Hosted GitHub endpoint does not support DCR/OAuth in OpenCode; PAT auth required (`oauth: false`).
- **Env interpolation issue:** initial `{env:GITHUB_PERSONAL_ACCESS_TOKEN}` failed with HTTP 400 `Authorization header is badly formatted` because the running OpenCode service did not inherit the shell env var (token was added to `~/.zshrc` after the TUI/service started; service env cache). Fixed by storing PAT in `~/.config/opencode/secrets/github_pat` (mode `0600`, dir `0700`, 40 bytes, no trailing newline) and referencing `{file:~/.config/opencode/secrets/github_pat}`. PAT is also exported in `~/.zshrc` line 15 for CLI use.
- `opencode mcp list` verified: `✓ github connected`.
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
