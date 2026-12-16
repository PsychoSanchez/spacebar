---
type: workstation
created: 2026-12-16
tags: [workstation, claude, mcp]
---

# Claude Code

## Version and config

- CLI: `claude 2.1.350` (Claude Code), binary `~/.local/bin/claude` (symlink to `~/.local/share/claude/versions/2.1.350`)
- Main config: `~/.claude.json` (user-scoped MCP servers under `mcpServers`; per-project state under `projects.<path>`)
- Settings: `~/.claude/settings.json`
- Backup made before editing: `~/.claude.json.bak-spaceber`
- Auth: Claude.ai subscription (plan `pro`, `authProvider: firstParty`), verified with `claude auth status` on 2026-12-16.

## Auth routing warning (opencode-console)

- On 2026-12-16 at 18:47 the `opencode-console` installer rewrote `~/.claude/settings.json` to route Claude Code through OpenCode API billing: `env.ANTHROPIC_BASE_URL=https://opencode.ai/inference/anthropic`, `ANTHROPIC_DEFAULT_*_MODEL`, `OPENCODE_CONSOLE_HARNESS`, `apiKeyHelper` calling `opencode-console token`, `modelPicker`, plus `opencode-console hook claude-code` hooks (PreToolUse, UserPromptSubmit, UserPromptExpansion, SessionStart).
- Reverted by restoring the clean settings from `~/.claude/settings.json.opencode-console.bak` (only `enabledPlugins`, `effortLevel`, `tui`). Hijacked copy kept at `~/.claude/settings.json.opencode-hijacked.bak`.
- Do **not** keep OpenCode base URL / API key helper / hooks in Claude Code settings unless intentionally billing through OpenCode. Running `opencode-console` again may reapply them.
- Quick check: `claude auth status` should report `"authMethod": "claude.ai"` and no `env.ANTHROPIC_BASE_URL` in settings.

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
