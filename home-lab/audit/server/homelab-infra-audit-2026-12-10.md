---
tags: [homelab, audit, server, move-back]
---

# Homelab Infrastructure Audit: `flowero` — Move Back (2026-12-10)

> **Date:** 2026-12-10 (UTC+7)
> **Checklist:** [[Homelab-Infra-Checklist]]
> **Context:** Server moved back from Bangkok to the hometown. Router was reset (DHCP/IP reservation removed), packages updated (kernel `7.0.0-48` installed while `7.0.0-38` was running), then a full 9-section pass was done before and after the reboot.
> **Status:** All services restored and verified. Two router-side items remain (DHCP reservation + DHCP/DNS advertisement) plus the `:53` UFW rules — both are user-side by policy.

> **Update (same day, ~15:45):** router/UFW items verified complete, Penpot decommissioned, and every container stack pulled to current builds. Full record: [[2026-12-10-penpot-removal-and-updates]].

---

## Move-Back Findings & Fixes (what today's work actually was)

| # | Finding | Root cause | Fix applied |
|---|---------|-----------|-------------|
| 1 | **AdGuard absent** — no container, nothing on `:53`, LAN devices fell back to router DNS | `docker compose down` was run on 2026-10-12 per [[adguard-move-cleanup]]; `down` removes containers (volumes were kept) | `cd ~/dns && docker compose up -d` → container back, config volume intact (202,908 filter rules loaded) |
| 2 | **`/etc/resolv.conf` hijacked** — rewritten by Tailscale to `100.100.100.100` at boot, overriding the static file from [[2026-08-24-searxng-dns-outage-fix]] | `tailscale` prefs had `CorpDNS: true` (accept-dns) — it manages `/etc/resolv.conf` when `systemd-resolved` is absent | `sudo tailscale set --accept-dns=false` + static file restored (backup: `/etc/resolv.conf.bak-tailscale-20261210`) |
| 3 | **Containers created at boot baked the Tailscale forwarder** | Docker writes `/etc/resolv.conf` at container **creation**, not restart | All *app + platform* stacks force-recreated; new containers show `ExtServers: [host(127.0.0.1) host(1.1.1.1)]` |
| 4 | **`github-stats-extended` unhealthy** (pre-existing) | Healthcheck used `http://localhost:9000` → resolved `::1`, Node listens on IPv4 only → connection refused | Healthcheck → `http://127.0.0.1:9000/api/status/up` (backup `docker-compose.yml.bak-20261210-healthcheck`); now `healthy` |
| 5 | **Pending kernel reboot** | Kernel `7.0.0-48` installed, `7.0.0-38` running | Rebooted; all 30 containers + 5 systemd services came back automatically |

---

## System Overview

| Item | Value |
|------|-------|
| **OS** | Ubuntu 26.04.1 LTS (resolute), headless |
| **Kernel** | `7.0.0-48-generic` (rebooted 2026-12-10) |
| **Hardware** | Intel i7-7700HQ (4C/8T), 34GB RAM, 98GB NVMe |
| **Disk** | 58G used / 98G (63%) |
| **RAM** | 9.8Gi used / 34Gi |
| **LAN IP** | 192.168.1.121 (DHCP — **no reservation**, see open items) |
| **IPv6** | `2405:9800:b500:9736:692:26ff:fe01:ecaf` (identical to pre-move) |
| **Tailscale IP** | 100.73.143.25 (direct peer to laptop) |
| **Hostname** | flowero |

---

## 1. Hardware & Base Platform

| Item | Status | Notes |
|------|--------|-------|
| Hardware | ✅ | i7-7700HQ, 34GB RAM, fanless-friendly load |
| Storage | ✅ | 98GB NVMe, 63% used (was 70% before today's re-create pass) |
| UPS | ❌ | No UPS protection |
| Base OS | ✅ | Ubuntu 26.04.1 LTS, headless |
| Docker | ✅ | 29.10.1 + Compose 5.8.1 |
| Reboot state | ✅ | Reboot flag cleared, running newest installed kernel |

---

## 2. Networking

| Item | Status | Notes |
|------|--------|-------|
| Link | ✅ | `enp2s0` up, DHCP lease 192.168.1.121/24, gw 192.168.1.1 |
| Static IP | ⚠️ | Server holds `.121`; reservation row (MAC `04:92:26:01:ec:af`) to confirm in router UI |
| Host resolver | ✅ | Static `/etc/resolv.conf` (`127.0.0.1` + `1.1.1.1`), Tailscale DNS management **off** |
| AdGuard DNS | ✅ | Up, `0.0.0.0:53` + `[::]:53`, answers `example.com`, blocks `doubleclick.net` |
| Local DNS (router) | ✅ | DHCP DNS = `192.168.1.121` + `1.1.1.1`; DHCPv6 = AdGuard EUI-64 + Cloudflare spare (`fe80::1` remains as last-resort fallback) |
| Reverse proxy | ✅ | Nginx active, 19 sites enabled, config test OK |
| TLS/SSL | ✅ | Cloudflare edge |
| Firewall | ✅ | UFW active, default deny; 8 allow rules (22 v4/v6, 8888/9333 Tailscale-only, 53 v4/v6 from LAN) |
| UFW `:53` | ✅ | 4 rules present: v4 `192.168.1.0/24`, v6 `2405:9800:b500:9736::/64` (udp+tcp); nft counter confirms v6 hits |
| Tailscale | ✅ | Server + PC direct connection |
| Cloudflare Tunnel | ✅ | `cloudflared` active, tunnel reconnected automatically after move + reboot |

---

## 3. Remote Access & Exposure

| Item | Status | Notes |
|------|--------|-------|
| Cloudflare Tunnel | ✅ | `*.panomete.com` routed; 8 connection registrations in the last 40 min (reconnects after reboot, normal) |
| Tailscale | ✅ | Mesh VPN active, direct peer |
| SSH hardened | ✅ | Key-only, root blocked, `AllowUsers flowero` |
| fail2ban | ✅ | Active; counters reset by reboot (0 banned since boot) |
| No public IP | ✅ | Zero attack surface |

---

## 4. Container Management

| Item | Status | Notes |
|------|--------|-------|
| Docker + Compose | ✅ | 29.10.1 + 5.8.1 |
| Containers | ✅ | **25 running**, all healthy |
| Restart policy | ✅ | 9 `always` + 20 `unless-stopped` (+ AdGuard `unless-stopped`) |
| Compose projects | ✅ | 15 projects (`docker compose ls`), DB stacks on `db-network` |
| Container DNS | ✅ | App/platform containers inherit `127.0.0.1` + `1.1.1.1` |

---

## 5. Storage & Backups

| Item | Status | Notes |
|------|--------|-------|
| Disk | ✅ | 63% used, 40G free |
| Docker footprint | ⚠️ | Images ≈30.9G (7.2G reclaimable) + build cache ≈5.5G (4.95G reclaimable) |
| rclone | ✅ | OneDrive configured |
| Backup automation | ❌ | **Still no cron job** (open since July) |
| Restore test | ❌ | Never rehearsed |

---

## 6. Monitoring & Observability

| Item | Status | Notes |
|------|--------|-------|
| Grafana | ✅ | Healthy, `grafana.panomete.com` → 302 login |
| Prometheus | ✅ | Healthy |
| Loki + Promtail | ✅ | Healthy |
| Uptime Kuma | ✅ | Healthy, no DNS errors in logs after recreate |
| github-stats-extended | ✅ | Healthcheck fixed today → `healthy` |

---

## 7. Security

| Item | Status | Notes |
|------|--------|-------|
| Auto security updates | ✅ | `unattended-upgrades` active |
| SSH key-only | ✅ | Password disabled |
| fail2ban | ✅ | Active |
| Firewall | ✅ | UFW default deny |
| Secret management | ✅ | Infisical + OTS |
| Secrets in repo | ✅ | None found in compose files during today's pass (ByteStash JWT is app-generated, pre-existing) |

---

## 8. Services Running

### Infrastructure

| Service | Container | Status |
|---------|-----------|--------|
| AdGuard Home | `adguard` | ✅ Up (restored today) |
| Portainer | `portainer` | ✅ Up |
| Cloudflared | systemd | ✅ Active |
| Nginx | systemd | ✅ Active (19 sites) |

### Platform + Monitoring (project `platform`, 8 containers)

| Service | Container | Status |
|---------|-----------|--------|
| Flowero Gate | `flowero-gate` | ✅ healthy |
| Flowero Discover | `flowero-discover` | ✅ healthy |
| Flowero Guard (Keycloak) | `flowero-guard` | ✅ healthy |
| Grafana | `grafana` | ✅ healthy |
| Prometheus | `prometheus` | ✅ healthy |
| Loki | `loki` | ✅ healthy |
| Promtail | `promtail` | ✅ Up |
| Uptime Kuma | `uptime-kuma` | ✅ healthy |

### Self-hosted Apps

| Service | Container | Status |
|---------|-----------|--------|
| SearXNG | `searxng-core` | ✅ Up (explicit DNS 1.1.1.1/9.9.9.9) |
| Infisical | `infisical-backend` | ✅ Up |
| OTS | `ots-app-1` | ✅ Up |
| ByteStash | `bytestash-bytestash-1` | ✅ Up |
| Stirling PDF | `stirling-pdf` | ✅ healthy |
| Homarr | `homarr` | ✅ Up |
| ~~Penpot~~ | — | Decommissioned 2026-12-10 → [[2026-12-10-penpot-removal-and-updates]] |
| GitHub Stats Extended | `github-stats-extended` | ✅ healthy (fixed today) |

### Databases (updated later the same day — see [[2026-12-10-penpot-removal-and-updates]])

| Service | Container | Status |
|---------|-----------|--------|
| PostgreSQL 18 | `local-postgres` | ✅ healthy |
| Valkey 9 | `local-valkey` | ✅ healthy |
| MongoDB 8 | `local-mongodb` | ✅ healthy |
| CouchDB 3.5 | `local-couchdb` | ✅ healthy |
| SeaweedFS (4) | `seaweedfs-*` | ✅ Up |

### Nginx sites (19 enabled)

`00-catch-all`, `panomete.com`, `api`, `auth`, `discovery`, `grafana`, `status`, `overview`, `secret`, `ots`, `snippet`, `search`, `pdf-tools`, `adguard`, `container`, `s3`, + 3 added since July 2026.

---

## 9. Maintenance & Operations

| Item | Status | Notes |
|------|--------|-------|
| Runbook | ✅ | Vault `home-lab/` |
| Update schedule | ⚠️ | OS auto ✅; containers TBD |
| Disaster recovery | ⚠️ | Backup cron still pending |
| Disk hygiene | ⚠️ | ~12G reclaimable (images + build cache) |

---

## Verification Evidence (2026-12-10)

| Check | Result |
|-------|--------|
| SSH key auth | ✅ connected |
| Kernel after reboot | ✅ `7.0.0-48-generic` |
| `/etc/resolv.conf` after reboot | ✅ static file intact (no Tailscale rewrite) |
| AdGuard DNS on host | ✅ `dig @127.0.0.1 example.com` → answers |
| AdGuard blocking | ✅ `doubleclick.net` → `0.0.0.0` |
| LAN DNS from PC (v4) | ✅ `nslookup example.com 192.168.1.121` → answers |
| LAN DNS from PC (v6) | ✅ answers; Windows prefers AdGuard after `ipconfig /release6` + `/renew6` |
| LAN clients seen by AdGuard | ✅ 7 LAN IPs in the log (`.124/.128/.126/.104/.141/.112/.103`), 69 queries `IsFiltered:true` |
| Container DNS | ✅ `uptime-kuma`, `grafana`, `homarr` resolve externally |
| Public endpoints | ✅ grafana 302 · search 200 · container 200 · adguard 302 · overview 200 |
| Containers | ✅ 25 running, 0 unhealthy |

---

## Open Items

| # | Item | Owner | Notes |
|---|------|-------|-------|
| 1 | DHCP reservation row — confirm in router UI | **User (router)** | `04:92:26:01:ec:af` → 192.168.1.121; server stays .121, only the UI shows the reservation |
| 2 | ~~Router LAN DHCP DNS~~ | ✅ Done | Verified: PC + 7 LAN devices resolve through AdGuard |
| 3 | ~~Router IPv6 DNS~~ | ✅ Done | AdGuard EUI-64 + Cloudflare spare advertised |
| 4 | ~~UFW `:53` v4/v6 rules~~ | ✅ Done | 4 rules present; nft v6 counter confirms traffic |
| 5 | ~~DB containers stale forwarder~~ | ✅ Done | DB stacks were recreated in the 2026-12-10 update sweep — all now `127.0.0.1` + `1.1.1.1` |
| 6 | Backup cron + restore test | Ops | Open since July |
| 7 | Optional disk prune (~12G reclaimable) + 939MB stale `querylog.json.1` | Ops | `docker builder prune` + truncate the old AdGuard log |
| 8 | No UPS | User | Hardware decision |

---

## Related

- [[Homelab-Infra-Checklist]]: audit index
- [[2026-12-10-move-back-setup]]: the move-back runbook log (commands + evidence)
- [[adguard-move-cleanup]]: the October move-out guide this follows
- [[2026-08-24-searxng-dns-outage-fix]]: original static-resolv.conf fix, re-applied today
- [[homelab-infra-audit-2026-07-26]]: previous full audit
