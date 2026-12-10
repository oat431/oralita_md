---
tags: [homelab, deployment, penpot, updates, maintenance]
---

# Penpot Decommission + Container Update Sweep — 2026-12-10

> Server `flowero` had been running since the October move-out; images dated June–July 2026.
> Penpot was retired in favour of FigCraft (both are design tools; one less stack to run).
> All remaining stacks were pulled to their current builds, one at a time, with rollback references kept.

---

## 1. Penpot — full removal

**Why:** replaced by FigCraft; Penpot was the largest idle stack on the box (5 containers + 11GB of images).

| Item | Detail |
|------|--------|
| Containers | `penpot-penpot-{frontend,backend,exporter,mcp,mailcatch}-1` — removed via `docker compose down` |
| Config | `~/application/penpot/` archived then deleted. Archive: `~/backups/penpot-removed-20261210/penpot-config.tar.gz` (compose + `.env` + `design.conf`) |
| Nginx | `design.conf` removed (backup in the same archive); `nginx -t` OK, reloaded. `design.panomete.com` is covered by the `*.panomete.com` wildcard → now hits `00-catch-all` (444) |
| Database | `penpot` DB **and** role dropped from shared `local-postgres` (23MB; no other DB touched) |
| Assets | volume `penpot_penpot_assets` (25MB) deleted |
| Valkey | Penpot used db 0 keys — **left alone** (shared instance; keys expire naturally, flushing could hit other apps) |
| Images | `penpotapp/{frontend,backend,exporter,mcp}` (2.16 + 2.17.1) and `sj26/mailcatcher` removed |
| Monitoring | No Uptime Kuma monitors referenced it |

**Rollback:** restore the tarball to `~/application/penpot/`, run `docker compose up -d`, restore `design.conf` to `sites-enabled`, recreate the DB (`CREATE DATABASE penpot; CREATE ROLE penpot;` — schema is re-created by Penpot on boot). Assets volume is gone, so old designs would need re-import if any export exists.

---

## 2. Container updates (before → after)

Order: DNS first, then apps, monitoring, own images, databases last.

| Service | Before | After | Notes |
|---------|--------|-------|-------|
| AdGuard Home | v0.107.78 | **v1.0.2** | Major jump; config YAML migrated v34→v35 automatically; upstreams + filters intact |
| ByteStash | 1.5.12 | **1.6.2** | |
| Homarr | (main build) | latest | 307 redirect, icon cache rebuilt |
| OTS | v1.21.9 | **v1.24.0** | tag bumped in compose |
| Portainer | lts | **2.45.5** | direct HTTP 400 is normal (HTTPS on 9443); tunnel 200 |
| SearXNG | 2026.7.26 | **2026.12.6** | search JSON verified with live results |
| Stirling PDF | 2.14.2 | **3.5.0** | Major jump; new credential-encryption key generated (backed up) |
| Grafana | 13.1.1 | **13.4.0** | |
| Prometheus | 3.13.1 | **3.16.0** | 4 targets up |
| Loki | 3.4.2 | **3.7.11** | Image is distroless — healthcheck had to be removed (see below) |
| Promtail | 3.4.2 | **3.6.11** | Positions file now persisted (see below) |
| Uptime Kuma | 2.5.3 | **2.5.13** | DB migration clean |
| flowero-gate / discover / guard | 2026-07 builds | latest GHCR | all healthy after start |
| github-stats-extended | v2.1.5 | **v2.3.1+** | source pulled, image rebuilt |
| Infisical | v0.167.23 | unchanged | pulled digest == running digest (no-op) |
| PostgreSQL | 18.x | **18.7** | healthy; DBs: keycloak, infisical, deerngo |
| Valkey | 9.x | **9.2.2** | |
| MongoDB | 8.x | **8.3.18** | |
| CouchDB | 3.x | **3.5.3** | LiveSync welcome endpoint verified |
| SeaweedFS | 4.40 | **4.57** | 4 containers; master leader, MaxVolumeId 7 intact |

---

## 3. Issues hit & fixes

**3a. Loki 3.7 is distroless — healthcheck broke promtail startup**

`grafana/loki:3.7.11` has no shell and no `wget`. The compose healthcheck (`wget ... http://localhost:3100/ready`) always failed → container marked `unhealthy` → `promtail` refused to start (`depends_on: service_healthy`). Loki itself was serving (`/ready` body `ready`, ring active).
Fix: removed Loki's healthcheck from `docker-compose.observability.yml` and changed promtail's dependency to `service_started`. Backups: `docker-compose.observability.yml.bak-healthcheck-20261210`.

**3b. Promtail replayed September logs**

Positions lived at `/tmp/positions.yaml` (container filesystem) → every recreate re-read all container logs from the start. Loki 3.7 rejects entries older than 7d (`reject_old_samples_max_age: 168h`) → thousands of HTTP 400s.
Fix: seeded a positions file at current EOF for all 26 container logs and persisted it via a host directory mount `./observability/promtail/pos:/positions` (config now `filename: /positions/positions.yaml`). Result: 0 replay errors, positions file updating.

**3c. AdGuard major upgrade**

Config auto-migrated (`config_migrator: upgrade yaml from=34 to=35`). Warning `permcheck ... /opt/adguardhome/work perm=0755 want=0700` is cosmetic. DNS + blocking verified after restart.

**3d. Stirling 3.x generated a credential-encryption key**

New in 3.x: `configs/credential-encryption.key` — losing it makes stored integration secrets unrecoverable. It lives in the host bind mount (`stirling-data/configs/`) and was also copied to `~/backups/stirling-pdf-20261210/credential-encryption.key`.

**3e. github-stats rebuild**

`git pull` (release branch) moved v2.1.5 → v2.3.1+; `docker compose build` succeeded; container healthy, `/api/status/up` 200, public `ghstatus.panomete.com` 302.

---

## 4. Verification

```
containers: 25 running, 0 unhealthy
public: grafana 302 · search 200 · container 200 · adguard 302 · overview 307 ·
        secret 200 · ots 200 · snippet 200 · pdf-tools 200 · status 302 ·
        ghstatus 302 · obsync 200 · api 401 · auth 302 · discovery 200
DNS: system resolver uses AdGuard; doubleclick.net -> 0.0.0.0
DB container resolvers: ExtServers [host(127.0.0.1) host(1.1.1.1)] (stale Tailscale forwarder now gone)
```

Post-update disk: 62G used / 98G (67%); 17.6GB of dangling old images retained as rollback.

---

## 5. Rollback references

- Config archives: `~/backups/pre-update-20261210/<project>.tgz` (14 projects)
- Image IDs per container: `~/backups/pre-update-20261210/rollback-images.txt`
- Rollback = retag the recorded image ID back onto the compose tag, then `docker compose up -d`.

---

## 6. Follow-ups

| Item | Notes |
|------|-------|
| Prune old images (~17.6GB) | after a day of confirmed-good running: `docker image prune -a` (keep `rollback-images.txt` first) |
| Backup cron | still missing since July — the largest remaining reliability gap |
| Stirling rar dependency | `unrar` missing → "PDF To Cbr" disabled (was likely already the case) |
| Homarr version label | image reports `main`; verify features in UI if something looks off |

---

## Related

- [[homelab-infra-audit-2026-12-10]]: the move-back audit this maintenance follows
- [[2026-12-10-move-back-setup]]: network/DNS recovery log
- [[home-lab-apps]]: service registry
