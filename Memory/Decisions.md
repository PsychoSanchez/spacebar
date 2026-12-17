---
type: memory
created: 2026-12-16
tags: [memory, decisions]
---

# Decisions

## 2026-12-16

### Managed Tailscale instead of Headscale on the VPS itself
- **Decision:** Use Tailscale's hosted control plane with the client on the VPS and Mac.
- **Why:** Data plane is peer-to-peer WireGuard; only coordination/DERP is in the cloud. Running a control server on the VPS it protects creates a circular dependency, no HA, larger blast radius, and extra maintenance (certs, DB, upgrades, feature gaps). Direct connection was confirmed.
- **When to revisit:** If third-party independence is needed, use Tailnet Lock or Headscale on a *separate* host, not on the VPS itself.

### Close public SSH; allow only tailscale0
- **Decision:** Delete UFW `22/tcp` rules; allow all traffic on `tailscale0`; set `X11Forwarding no`.
- **Why:** SSH is reachable only over the tailnet; pubkey-only + root disabled + fail2ban remain. Verified public port 22 times out from the Mac while tailnet SSH works.
- **Risk/fallback:** Contabo VNC console if Tailscale fails.

### `cloudflared` restart policy
- **Decision:** `docker update --restart unless-stopped cloudflared`.
- **Why:** It was found exited for ~2 months with policy `no`; app and MongoDB were `always`. After reboot all three containers auto-started.

### OpenCode default model
- **Decision:** `model` = `opencode-go/deepseek-v4.1-flash` (displayed as OpenCode Go DeepSeek V4.1 Flash 1214).
- **Why:** User requested default; previous default was local `bonsaimlx/bonsai2`. Other local providers preserved.

### MCP servers disabled by default in OpenCode
- **Decision:** `playwright` and `bitwarden` MCP server entries have `"disabled": true`.
- **Why:** Playwright unnecessary by default; Bitwarden vault exposure should be opt-in. Configuration and permission rules remain ready.

### Bitwarden MCP pinned and permission-gated
- **Decision:** Pin `@bitwarden/mcp-server@2026.7.0`; no `BW_SESSION` stored in config; native macOS dialog unlock; global permission rules deny all Bitwarden tools except status/unlock/lock/sync/generate (allow) and list/get (ask).
- **Why:** Official server has no read-only mode/per-item allowlist; tool-level policy gives a human gate. For true item-level scoping use a separate Bitwarden account/profile via `BITWARDENCLI_APPDATA_DIR`.

### Bitwarden SSH agent over plaintext key files
- **Decision:** Export `SSH_AUTH_SOCK` to Bitwarden desktop app socket in `~/.zshrc` and `launchctl setenv`.
- **Why:** Vault already holds 4 SSH keys and desktop app agent is enabled; keys stay in Bitwarden. Plaintext `~/.ssh` keys were left untouched pending confirmation.

### Vault memory structure
- **Decision:** Git-tracked Obsidian vault at `~/projects/spaceber` with `Memory/`, `Journal/`, `Infrastructure/`, `Workstation/`, `Templates/`; ignore `.obsidian/workspace.json`.
- **Why:** Organised, linkable operational memory; UI state is machine-local and shouldn't cause git noise.

### GitHub MCP in Claude Code disabled by default
- **Decision:** Add user-scoped HTTP MCP `github` at `https://api.githubcopilot.com/mcp/`, list `github` in `disabledMcpServers` for all known Claude Code projects (including `spaceber`).
- **Why:** User requested disabled-by-default; Claude Code's disable toggle is per project in `~/.claude.json`, so all known projects were updated. GitHub hosted MCP needs a PAT header (no DCR/OAuth support in Claude Code); auth can be added when enabling.
- **Caveat:** New projects not yet in `~/.claude.json` start enabled; disable via `/mcp` there.

### GitHub MCP in OpenCode uses env-injected PAT
- **Decision:** Global OpenCode remote MCP `github` (`https://api.githubcopilot.com/mcp/`, `oauth: false`) uses header `Authorization: Bearer {env:GITHUB_PERSONAL_ACCESS_TOKEN}`, with PAT exported in `~/.zshrc`; enabled (no `disabled` flag).
- **Why:** GitHub hosted endpoint rejects OAuth/DCR in OpenCode; PAT required. The initial failure was the running OpenCode service not inheriting env added later; a temporary file-backed secret fixed it for the current process, but user preferred env-based auth and will restart OpenCode so the new service inherits the PAT. Temporary `~/.config/opencode/secrets/github_pat` removed.

### Keep Coolify on the Pi for now; agent access via coolify-cli
- **Decision (2026-12-16):** Do not switch to Dokploy yet. Install the official `coolify-cli` (Homebrew tap `coollabsio/coolify-cli`) for agent-driven handling; draft a Dokploy migration plan as an option.
- **Why:** Dokploy (Next.js + Postgres + Redis + Traefik, Swarm) has about the same idle footprint as Coolify (~0.6–0.8 GB measured), so switching saves no resources; migration is fully manual. The biggest memory user is an app (~1.4 GB Next.js). Rust options considered: Komodo (needs Mongo/FerretDB) and Kamal (CLI-only, Ruby + Go proxy) — kept as alternatives.

### Coolify behind Cloudflare Access (2026-12-16)
- **Decision:** `coolify.psychosanchez.com` requires Cloudflare Access (one-time PIN, two allowed emails); `github-webhook.psychosanchez.com` serves only the two GitHub webhook paths.
- **Why:** the tunnel exposed the Coolify login to the internet; push-to-deploy should keep working.

### Raspberry Pi access and footprint (2026-12-16)
- **Decision:** SSH key-only; Tailscale installed with `--accept-dns=false`; desktop, printing, Bluetooth, modem, NFS and VNC services disabled.
- **Why:** the Pi is a headless app runner and runs Pi-hole, so its own DNS settings stay untouched.

### Keep only what is used on the Pi (2026-12-16)
- **Decision:** delete stopped and unused apps, their data, the GitHub runner and old deploy keys. Keep Coolify, Pi-hole, `kaafix` and what it depends on.
- **Why:** user request. The prelive Bloq Planner data was not needed; the live site runs on Contabo.

### Push-to-deploy through a narrow public path (2026-12-16)
- **Decision:** GitHub repo webhooks to `github-webhook.psychosanchez.com`, with the tunnel path rule anchored to the two webhook endpoints.
- **Why:** a prefix rule allowed `/webhooks/../login` to reach the Coolify login.

