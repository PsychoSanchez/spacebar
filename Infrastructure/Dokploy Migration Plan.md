---
type: plan
created: 2026-12-16
status: draft
tags: [infrastructure, raspberry-pi, coolify, dokploy, migration]
---

# Dokploy migration plan (draft)

Draft plan for moving [[Raspberry Pi]] workloads from Coolify 4.7.11 to Dokploy. **No decision to migrate has been made.** Coolify stays for now; agent access goes through [[Coolify CLI]] (connected 2026-12-16).

> **Outdated inventory (2026-12-17):** the bloq-planner, bolt-wrapped and invidious resources, the standalone MongoDB and the GitHub runner were deleted on 2026-12-16. Only `kaafix` (app, minio, gluetun, dragonfly) and Pi-hole remain; see [[Raspberry Pi]] and [[Cloudflare]] before using the tables or steps below.

## Why (and why not)

- **For:** cleaner compose-first UI; first-party API/CLI (and reportedly MCP) for agent-driven deploys; Swarm makes multi-node possible later.
- **Against:** no resource savings (Dokploy is also Next.js + Postgres + Redis + Traefik, similar ~0.5–0.8 GB idle; Coolify measured ~0.6–0.8 GB on 2026-12-16); manual rebuild of every resource; Swarm networking changes.
- **Go/no-go gate:** migrate only if Coolify + `coolify-cli` proves insufficient for agentic handling, or the Dokploy UX is clearly preferred after a trial.

## Inventory (read-only, 2026-12-16)

| Coolify project | Resource | Type | Image / source | Host ports | Persistent data | Routing |
|---|---|---|---|---|---|---|
| kaafix | `kaafix-rs` | application | built image (git commit `bff6683`) | `7788→3000` | none | Traefik `Host(192.168.2.78)` (bare LAN IP on :80) |
| kaafix | `minio` | application | built image | `9000`, `9001` | bind `/miniodata` | sslip.io host (`…79.244.152.125.sslip.io`) |
| kaafix | `gluetin-windscribe` (gluetun) | application | built image | `8888` | bind `…/gluetun/wireguard/wg0.conf` (**contains WireGuard private key**) | sslip.io host |
| kaafix | `dragonfly-database-…` | database | `dragonflydb/dragonfly` | none | volume `dragonfly-data-hsso8wgo0kcwco0cgwc8oc0c` | internal |
| bloq-planner | `prelive-bloq-planner-nextjs` app | application (compose) | `lego-planner:prelive` | `3001→3000` | bind logs only | `prelive-bloq-planner.psychosanchez.com` |
| bloq-planner | `mongodb` | compose service | `mongo:latest` | `27017` (**exposed on LAN**) | volume `jokoosssgow8c00osc00kok0_mongodb-prelive-data` (corrupt, archived — see [[2026-12-16]]) | internal |
| bolt-great-wrapped-2025 | `precious-puma-…` | application | built image (commit `ff635ad`) | `3333` | none | `bolt-wrapped-2025.alexaronov.work` |
| pi-hole | `pihole` | service | `pihole/pihole:latest` | `53/tcp+udp`, `67/udp`, `25080`, `25443` | bind `/data/coolify/services/sowwgc0o4csgoc8sogo4so0c/etc-pihole` | direct ports |

**Outside Coolify (unaffected by the migration):** `cloudflared` host service (token-based tunnel; ingress rules live in the Cloudflare dashboard), GitHub Actions runner `actions.runner.PsychoSanchez-bloq-planner.berberrypi5`.

**Not running (found via CLI, 2026-12-16):**

| Coolify project | Resource | Type | State |
|---|---|---|---|
| invidious | `invidious-stack` (invidious, companion, invidious-db) | service | exited — decide whether to migrate or drop |
| (unassigned) | `mongodb-database-tkc0ow4cc4k4wwwoo88s4k8w` | standalone MongoDB, `mongo:7`, not public | exited:unhealthy — likely an earlier Mongo attempt; confirm and drop |

### Build sources (from `coolify app get`, 2026-12-16)

| App | UUID | Source | Build pack | Notes |
|---|---|---|---|---|
| Prelive Bloq Planner | `jokoosssgow8c00osc00kok0` | `git@github.com:PsychoSanchez/bloq-planner.git` `main` | docker compose `/docker-compose.prelive.yml` | Deploy key via Coolify private key; fqdn set in compose (`SERVICE_FQDN_APP`) |
| kaafix-rs | `ss440soko8wckg8kc004ow8c` | `git@github.com:PsychoSanchez/kaafix.git` `main` | Dockerfile `/Dockerfile` | `7788:3000`; health path `/health` (check disabled) |
| minio | `aw0g0gcw8ss8044s0o4osows` | **inline Dockerfile stored in Coolify** (no git) | dockerfile | Export the Dockerfile text before migrating |
| gluetin-windscribe | `g0c800sssw4480sgocsg0o4g` | **inline Dockerfile stored in Coolify** (no git) | dockerfile | Unhealthy; export the Dockerfile; no env vars |
| bolt-wrapped-2025 | `ys0cksg0ow4wwww4wo4g4sko` | `git@github.com:PsychoSanchez/bolt-team-wrapped-2025.git` `main` | Dockerfile `/Dockerfile` | `3333:3333`; no env vars |

- Coolify-level health checks are **disabled on all apps**; no memory limits set anywhere.
- Git repos are private SSH URLs: Dokploy needs a deploy key or GitHub App for each.

### Env var names (values stay in Coolify / Bitwarden)

- **bloq-planner prelive (31):** auth (`NEXTAUTH_*`, `GITHUB_ID/SECRET`, `GOOGLE_CLIENT_*`), Mongo (`MONGODB_*`, `MONGO_INITDB_*`), `ENCRYPTION_KEY`, `INVITE_CODE_SECRET`, Sentry (`SENTRY_*`), backups (`BACKUP_DIR`, `RETENTION_DAYS`), feature flags (`NEXT_PUBLIC_*`), session limits, `SERVICE_FQDN_APP`/`SERVICE_URL_APP` (Coolify magic vars — replace in Dokploy).
- **kaafix-rs (8):** `MINIO_*` (endpoint, bucket, region, keys), `REDIS_URL` (Dragonfly), `GLUETUN_PROXY`, `KAA_BASE_URL` — internal hostnames will change in Dokploy.
- **minio (2):** `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`.

**Still to collect:** inline Dockerfiles for minio and gluetun; which public hostnames the Cloudflare tunnel routes to which port (dashboard); Pi-hole service compose; whether Dragonfly holds anything that must survive.

## Approach

**Recommended: build on a fresh SD card / NVMe, keep the current card as rollback.**

1. Flash Debian 13 (trixie) arm64 to a new card; restore SSH key, user, `tmux`, Ghostty terminfo.
2. Enable memory cgroup (`cgroup_enable=memory cgroup_memory=1` in `/boot/firmware/cmdline.txt`) before installing anything.
3. Install Dokploy (official install script; check current docs). It runs `docker swarm init` and claims ports `80`, `443`, `3000`.
4. Run **Pi-hole as a standalone `docker compose` stack outside Dokploy** — DNS shouldn't depend on the PaaS, and it needs host ports `53`/`67/udp` which are awkward under Swarm.
5. Reinstall `cloudflared` (same tunnel token, from Bitwarden) and the GitHub Actions runner (re-register; old runner must be removed in GitHub).
6. Recreate resources in Dokploy (order below), restore data, test each on LAN.
7. Cutover: shut down the old card's Pi, boot the new card, verify. Rollback = swap cards back.

Alternative (in-place): stop Coolify, keep its `/data/coolify` and volumes, install Dokploy on the same OS. Faster but no clean rollback and leftover Coolify networks/containers. Not recommended.

## Per-resource steps

1. **Export first (old system, before touching anything):**
   - `coolify app env list <uuid> --show-sensitive` per app → store in **Bitwarden** (not in this vault, not left on disk).
   - Copy secrets-bearing files (`wg0.conf`) via Bitwarden or direct `scp` to the new card; never commit.
   - Archive volumes: `docker run --rm -v <vol>:/v -v $PWD:/b alpine tar czf /b/<vol>.tgz -C /v .`; rsync `/miniodata` and Pi-hole `etc-pihole`.
2. **kaafix-rs** — Dokploy application from the same git repo/branch; publish `7788` or route via Traefik by host.
3. **dragonfly** — confirm if it's cache-only; if so, recreate empty. Otherwise restore volume.
4. **minio** — Dokploy compose/app with bind or volume restored from `/miniodata`; replace sslip.io domain with a LAN hostname (Pi-hole local DNS).
5. **gluetun** — compose with `wg0.conf` mounted from a file only on the Pi; keep `8888` LAN-only.
6. **bloq-planner prelive** — **blocked on the MongoDB decision** ([[Open Tasks]]): fresh DB vs recovery. Pin a Mongo version (not `latest`), don't publish `27017`, add backups (Dokploy has S3 backups — could target the MinIO instance or off-box storage).
7. **bolt-wrapped-2025** — Dokploy application from git; domain `bolt-wrapped-2025.alexaronov.work`.
8. **Pi-hole** — standalone compose (step 4 above) with restored `etc-pihole`.

## Verification

- Each app answers on LAN port / hostname; public hostnames work through the Cloudflare tunnel.
- `dig @192.168.2.78 example.com` works; DHCP (if Pi-hole serves it) hands out leases.
- `docker stats` shows real memory numbers (cgroup enabled).
- Dokploy API key works from the Mac; agent access (CLI/MCP) verified read-only first.

## Hardening to do regardless of platform

- Stop publishing MongoDB `27017`, Traefik dashboard `8080`, MinIO `9000/9001` to the whole LAN unless needed.
- Add `ufw` (allow SSH, 53, 67/udp, 80, 443, needed app ports).
- Pin images (`mongo:latest`, `pihole:latest`).

## Open questions

- Which Cloudflare tunnel hostnames map to which local ports (dashboard check)?
- Is DHCP actually served by Pi-hole (port 67 is published)?
- Does Dokploy's MCP server exist/work on the current version? Verify against current docs before relying on it.
- Spare SD card / NVMe available for the fresh-install approach?
