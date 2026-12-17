---
type: memory
created: 2026-12-16
tags: [memory, tasks]
---

# Open Tasks

## Raspberry Pi and Cloudflare

- [ ] Confirm sign-in at `coolify.psychosanchez.com` with the emailed code.
- [ ] Disable key expiry for `berberrypi5` in the Tailscale admin console.
- [ ] Rename the Zero Trust organization display name to `alexaronov` (needs re-sign-in with `Access: Organizations Write`).
- [ ] Decide on backups for Coolify and Pi-hole (none scheduled).
- [ ] Fix stale `sslip.io` domains for gluetin and minio in Coolify.
- [ ] Fix the minio data path (`/miniodata` vs `/data`).
- [ ] Hardening (LAN only): proxy password on `8888`, Traefik dashboard `8080` and minio ports open to the LAN, passwordless sudo, no firewall.
- [ ] Enable the memory cgroup: add `cgroup_enable=memory cgroup_memory=1` to `/boot/firmware/cmdline.txt` and reboot (interrupts Pi-hole DNS).
- [ ] Optional: replace the Coolify API token with one without delete permission.
- [ ] Optional: `apt autoremove` (25 packages).
- [ ] Optional: delete the old backups on the Pi and Mac once no longer wanted.
- [ ] Decide on migrating to Dokploy (go/no-go gate in [[Dokploy Migration Plan]]).

## Bitwarden

- [ ] Run `bw login` interactively (email, master password, 2FA) — CLI was `unauthenticated` at vault creation.
- [ ] Verify MCP end-to-end after login: enable `bitwarden` server, call `status`, then `unlock`, test `list`/`get` with approval prompt. Re-disable afterwards if desired.
- [ ] Optional: separate Bitwarden account/profile via `BITWARDENCLI_APPDATA_DIR` for per-item allowlisting.
- [ ] Optional: add `~/.ssh/config` per-host entries for the Bitwarden agent keys, then remove plaintext private keys from `~/.ssh` (Pi login via the agent verified 2026-12-16).

## Local network

- [ ] Optional fingerprint of unidentified hosts `192.168.2.40`, `.83`, `.97`, `.98`.
- [ ] Re-check ARP-cached non-responders `.81`, `.87`, `.102`.

## VPS

- [ ] Confirm whether host-level `mongod` (running alongside Docker MongoDB) is intentional.
- [ ] Optional: Tailnet Lock.

## OpenCode

- [ ] Fix `github` MCP: still HTTP 400 `Authorization header is badly formatted` on 2026-12-17. Run `opencode service restart` from a shell that has `GITHUB_PERSONAL_ACCESS_TOKEN`.
- [ ] Optional: migrate legacy config keys (`agent`, `provider`, `subagent_depth`) to V2 shapes.
- [ ] Decide whether `bitwarden` MCP should stay disabled by default (currently yes).

## Claude Code

- [ ] If enabling `github` MCP: supply a PAT header; the hosted endpoint does not support Claude Code's OAuth/DCR.
- [ ] For any new Claude Code project, disable `github` via `/mcp` if it should stay off.

## Done (details in the journal)

- [x] Pi: system upgrade, Tailscale, key-only SSH, unused services off, Coolify cleanup.
- [x] Coolify behind Cloudflare Access; webhook route limited; dead routes removed.
- [x] Push-to-deploy for `kaafix`.
- [x] Old Coolify deploy keys removed on GitHub.
- [x] VPS `ops` tmux session closed.
