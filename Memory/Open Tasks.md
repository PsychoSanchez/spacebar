---
type: memory
created: 2026-12-16
tags: [memory, tasks]
---

# Open Tasks

## Bitwarden

- [ ] Run `bw login` interactively (email, master password, 2FA) — CLI was `unauthenticated` at vault creation.
- [ ] Verify MCP end-to-end after login: enable `bitwarden` server (`disabled: false` or remove flag), call `status`, then `unlock` (native macOS dialog), test `list`/`get` with approval prompt. Re-disable afterwards if desired.
- [ ] Optional: create separate Bitwarden account/profile via `BITWARDENCLI_APPDATA_DIR` for true per-item allowlisting.
- [ ] Optional: test SSH via Bitwarden agent, add `~/.ssh/config` per-host entries with `IdentityFile` pointing to `.pub` + `IdentitiesOnly yes`, then remove plaintext private keys from `~/.ssh`.

## Local network

- [ ] Optional fingerprint of unidentified hosts `192.168.2.40`, `.83`, `.97`, `.98`.
- [ ] Re-check ARP-cached non-responders `.81`, `.87`, `.102` (may be sleeping/ICMP-blocked).

## VPS

- [ ] Confirm whether host-level `mongod` (running alongside Docker MongoDB) is intentional/needed.
- [ ] Optional: Tailnet Lock for coordination-server trust.

## Raspberry Pi (local app runner)

- [x] Delete Coolify leftovers.
- [ ] Optional: remove the old Coolify deploy keys from the `bloq-planner` and `bolt-team-wrapped-2025` GitHub repos.
- [x] Put Coolify behind Cloudflare Access, limit the webhook route, remove dead routes.
- [ ] Confirm sign-in at `coolify.psychosanchez.com` with the emailed code.
- [ ] Push-to-deploy: add GitHub repo webhooks pointing to `github-webhook.psychosanchez.com/webhooks/source/github/events/manual`.

- [x] Prelive MongoDB reset to an empty database (data not needed).
- [ ] Decide on database backups (Coolify has none) and pin the Mongo image instead of `mongo:latest`.
- [x] Fix `gluetin-windscribe` health check.
- [x] Install Tailscale on the Pi.
- [ ] Optional: disable key expiry for `berberrypi5` in the Tailscale admin console.
- [ ] Fix stale `sslip.io` domains in Coolify.
- [x] Full system upgrade and reboot (2026-12-16); `rpi-eeprom-update.service` fails only because the bootloader version is frozen.
- [ ] Optional: `apt autoremove` (25 packages).
- [x] Turn off unused services on the Pi.
- [x] SSH key-only login on the Pi (Bitwarden key verified).
- [x] Removed the unknown second SSH key on the Pi.
- [ ] Hardening (LAN only): proxy password, passwordless sudo, no firewall.
- [ ] Enable memory cgroup: add `cgroup_enable=memory cgroup_memory=1` to `/boot/firmware/cmdline.txt` and reboot (interrupts Pi-hole DNS).
- [x] Coolify API token: enable API access, create token at `/security/api-tokens` (`read`, `read:sensitive`, `deploy`), save to Bitwarden, add CLI context `berberrypi5` (see [[Coolify CLI]]), run `coolify context verify`.
- [x] Fill the gaps in [[Dokploy Migration Plan]] via the CLI (git sources, env var names, health checks).
- [ ] Export inline Dockerfiles (minio, gluetun) and check Cloudflare tunnel hostname → port mapping.
- [ ] Decide fate of stopped resources: `invidious-stack` and standalone `mongo:7` database `tkc0ow4cc4k4wwwoo88s4k8w`.
- [ ] Decide on migrating to Dokploy (go/no-go gate in [[Dokploy Migration Plan]]).
- [ ] Stop publishing MongoDB `27017` and Traefik dashboard `8080` to the LAN.
- [x] Close the old `ops` tmux session on the VPS.

## OpenCode

- [ ] Optional: migrate legacy config keys (`agent`, `provider`, `subagent_depth`) to V2 shapes if desired; currently preserved as-is.
- [ ] Decide whether `bitwarden` MCP should stay disabled by default (currently yes).
- [ ] After restarting the OpenCode session, verify `opencode mcp list` shows `✓ github connected` with env-based PAT (`GITHUB_PERSONAL_ACCESS_TOKEN` from `~/.zshrc`). If it fails with HTTP 400, confirm the new service inherits the exported env var.
- [x] GitHub MCP configured in OpenCode; previously verified connected (49 tools) using temporary file-backed PAT.

## Claude Code

- [ ] If enabling `github` MCP: supply a GitHub PAT header (`Authorization: Bearer <PAT>`) or local Docker GitHub MCP server with token; hosted endpoint does not support Claude Code's OAuth/DCR. Currently left without auth and disabled.
- [ ] For any new Claude Code project, disable `github` via `/mcp` or add to that project's `disabledMcpServers` if it should stay off.
