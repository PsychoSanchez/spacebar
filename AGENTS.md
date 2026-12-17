# AGENTS.md — Spaceber

## What this repo is

Spaceber is an **Obsidian vault and git-tracked operations memory** for the owner's infrastructure and workstation: a Contabo VPS, a Raspberry Pi app runner, a Tailscale tailnet, Cloudflare tunnels and Access, local network inventory, OpenCode configuration, and Bitwarden setup.

It is not an application codebase. The work here is to **keep operational knowledge accurate, organised, and useful for future sessions**.

## What we are working on

Current focus (as of 2026-12-17):

- Configuring the Raspberry Pi `berberrypi5` (`192.168.2.78`) as the local self-hosted app runner; Coolify runs `kaafix` and Pi-hole (see [[Raspberry Pi]] and [[Cloudflare]]).
- Operating and hardening the Contabo VPS (`vmd188874`, public `62.171.158.98`, tailnet `100.95.182.41`) — SSH is tailnet-only, `cloudflared` tunnel runs the `lego-planner-app` site.
- Maintaining the Tailscale tailnet between the VPS, the Pi and the MacBook Pro; managing UFW/fail2ban/SSH config.
- Configuring the local workstation: OpenCode default model `opencode-go/deepseek-v4.1-flash`, MCP servers (Bitwarden and Playwright disabled; GitHub enabled via PAT env `GITHUB_PERSONAL_ACCESS_TOKEN`), and Claude Code (GitHub MCP disabled by default).
- Bitwarden: CLI installed, desktop SSH agent active with 4 vault keys; CLI login and MCP end-to-end verification still pending (see [[Open Tasks]]).
- Keeping this vault as the single source of truth for what was done, why, and what remains.

## Start here

Before acting, read:

1. [[Home]] — index
2. [[Context]] — machines, access paths, conventions
3. [[Decisions]] — choices already made and why
4. [[Open Tasks]] — pending work
5. Latest entry in `Journal/` — what happened most recently

## Vault map

| Path | Purpose |
|---|---|
| `Home.md` | Dashboard and quick commands |
| `Memory/` | Context, decisions, open tasks |
| `Journal/YYYY-MM-DD.md` | Chronological log of work done |
| `Infrastructure/` | One note per system (VPS, Pi, Cloudflare, Tailscale, LAN) and plans |
| `Workstation/` | Local tools/config (OpenCode, Bitwarden, Claude, Coolify CLI) |
| `Templates/` | Daily note template |
| `Assets/` | Attachments |

## Rules for agents

- **Never store secrets** in this vault: no passwords, private keys, session tokens, API keys, or PATs. Record where a secret lives and how to use it, not the value.
- **Update memory after meaningful work**:
  - append completed work to today's `Journal/YYYY-MM-DD.md` (create from `Templates/Daily.md` if missing);
  - record lasting choices and rationale in `Memory/Decisions.md`;
  - update `Memory/Context.md` when machines/accounts/access paths change;
  - keep `Memory/Open Tasks.md` current (check off done items, add new ones);
  - update or add the relevant `Infrastructure/` or `Workstation/` note.
- **Keep links working**: use Obsidian wikilinks (`[[Contabo VPS]]`) and preserve YAML frontmatter (`type`, `created`/`date`, `tags`).
- **Verify before recording**: note commands/results and dates; distinguish confirmed facts from hypotheses.
- **Git**: commit coherent changes on `main` with clear messages. `.obsidian/workspace*.json` and `.DS_Store` are ignored — keep them out of git.
- **VPS access**: use Tailscale (`ssh -i ~/.ssh/blinked blinked@100.95.182.41`). Public port 22 is intentionally closed. Prefer the shared tmux session `ops` for sudo work; the user types passwords directly in the pane and the agent should not capture output while a password is being entered.
- **Pi access**: `ssh berberrypi5@192.168.2.78` (key-only; tailnet `100.123.58.31`). `sudo` needs no password, so treat commands there with care. Shared session: `tmux new -A -s ops`.
- **Coolify**: use the `coolify` CLI (context `berberrypi5`); its token can change and delete resources. Never print tokens or `--show-sensitive` output.
- **GitHub CLI**: `gh` is installed but not logged in; pass `GH_TOKEN="$GITHUB_PERSONAL_ACCESS_TOKEN"` per command.
- **Bitwarden MCP**: disabled by default in OpenCode (`"disabled": true`); when enabled, permission rules require approval for `bitwarden_list`/`bitwarden_get` and deny mutating tools. Do not store `BW_SESSION` in config.
- **Bitwarden SSH agent**: `SSH_AUTH_SOCK` points to the Bitwarden desktop socket; private keys remain in Bitwarden. Plaintext keys still exist in `~/.ssh` unless removed later.
- **OpenCode config**: `~/.config/opencode/opencode.json`; reloads live. `github` MCP uses PAT from env `GITHUB_PERSONAL_ACCESS_TOKEN` (exported in `~/.zshrc`; never copy secrets here); `bitwarden` and `playwright` are disabled. Changes to config outside this vault are not tracked in git — document them in `Workstation/OpenCode.md` if relevant.
- **Cloudflare MCP**: project-scoped in `opencode.json` (OAuth). API calls ask for approval; show each change before making it.
- **Claude Code**: user-scoped MCP servers live in `~/.claude.json` (`mcpServers`), per-project disable state in `projects.<path>.disabledMcpServers`. `github` MCP is configured disabled by default.
- **No destructive changes without user confirmation**; prefer read-only discovery and verification first.
