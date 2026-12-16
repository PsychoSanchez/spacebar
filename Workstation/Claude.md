---
type: workstation
created: 2026-12-16
tags: [workstation, claude, mcp]
---

# Claude Code

## Version and config

- CLI: `claude 2.1.348` (Claude Code), binary `~/.local/bin/claude`
- Main config: `~/.claude.json` (user-scoped MCP servers under `mcpServers`; per-project state under `projects.<path>`)
- Settings: `~/.claude/settings.json`
- Backup made before editing: `~/.claude.json.bak-spaceber`

## MCP servers

| Server | Scope | Transport | URL | State |
|---|---|---|---|---|
| `github` | user | `http` | `https://api.githubcopilot.com/mcp/` | disabled for known projects (`disabledMcpServers`) |

- Added 2026-12-16 with:

```bash
claude mcp add --transport http --scope user github https://api.githubcopilot.com/mcp/
```

- Disabled by default for every project currently in `~/.claude.json` (`quantumslide`, `manki`, `projects`, `spaceber`) by listing `github` in each project's `disabledMcpServers`.
- `claude mcp list` in Spaceber reports: `⊘ Disabled for this project (re-enable via /mcp)`.
- **Note:** Claude Code does not support GitHub's hosted MCP OAuth (dynamic client registration) — enabling requires a GitHub PAT header, e.g.:

```bash
claude mcp remove github -s user
claude mcp add --transport http --scope user github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer <GITHUB_PAT>"
```

- New projects not in `~/.claude.json` start with `github` enabled by default; disable per project via `/mcp` or add to that project's `disabledMcpServers`.

## Related

- [[OpenCode]]
- [[AGENTS]] (workspace instructions at repo root)
