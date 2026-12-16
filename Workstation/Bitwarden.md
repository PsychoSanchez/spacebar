---
type: workstation
created: 2026-12-16
tags: [workstation, bitwarden, security]
---

# Bitwarden

## Desktop app / SSH agent

- Installed at `/Applications/Bitwarden.app`, version `2026.11.0` (Mac App Store build, sandbox container path).
- SSH agent enabled in desktop app; socket:

```text
~/Library/Containers/com.bitwarden.desktop/Data/.bitwarden-ssh-agent.sock
```

- Shell config: `~/.zshrc` exports `SSH_AUTH_SOCK` to that socket (formerly commented out).
- Also ran `launchctl setenv SSH_AUTH_SOCK "$HOME/Library/Containers/com.bitwarden.desktop/Data/.bitwarden-ssh-agent.sock"` for GUI-launched apps in current login session. (Not persistent across reboot; `.zshrc` handles terminals.)
- `ssh-add -L` verified 4 keys in vault:
  - `blinked (Contabo VPS)`
  - `root (Contabo VPS)`
  - `berberrypi5`
  - `github`
- Plaintext key files still exist in `~/.ssh` (including `blinked`, `contabo_vps`, `github`, `berberry5`); not removed yet.
- Desktop setting **Ask for authorization when using SSH agent** controls signing authorization; agent exposes all vault SSH keys (no per-key hide).

## Bitwarden CLI

- Installed via Homebrew: `bitwarden-cli 2026.11.2`
- Binary: `/opt/homebrew/bin/bw`
- Server: `https://bitwarden.com`
- Status at setup: `{"status":"unauthenticated"}` — login pending:

```bash
bw login
bw status
```

- Per-shell unlock for CLI usage:

```bash
bw unlock
# or
export BW_SESSION=$(bw unlock --raw)
```

- Do not persist `BW_SESSION` in files/config; session tokens are secrets.

## MCP server

- Package: `@bitwarden/mcp-server@2026.7.0` (pinned), run via `/opt/homebrew/bin/npx`.
- Added to OpenCode global config with `opencode mcp add bitwarden --global -- ...`; currently `"disabled": true` by default.
- No `BW_SESSION` stored in config; `unlock` tool uses a native macOS dialog so the master password never enters MCP/model context.
- Official server has no read-only mode or per-item allowlist; all vault tools exposed when enabled. Tool access mitigated by [[OpenCode]] permissions (read-only + ask on list/get) and server disabled by default.
- For true per-item scoping: separate Bitwarden account or org collection + separate CLI profile via `BITWARDENCLI_APPDATA_DIR` (verified env var exists in installed CLI). Example profile dir: `~/.config/bitwarden-opencode`.

## Security notes

- Bitwarden MCP warns it is local-only; never host publicly or expose over network.
- Whatever the model reads from the vault is sent to the model provider (`opencode-go`); share only what you're comfortable exposing.
- Vault files in Spaceber must never include master password, session tokens, or private keys.
