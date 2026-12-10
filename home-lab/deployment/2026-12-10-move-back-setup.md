---
tags: [homelab, deployment, move-back, dns, adguard]
---

# Move-Back Setup Log — 2026-12-10

> Server `flowero` returned from Bangkok to the hometown after ~2 months away.
> Router: reset (DHCP/IP reservation removed). Packages had been updated before this session (kernel `7.0.0-48` installed, `7.0.0-38` running).
> Full audit snapshot: [[homelab-infra-audit-2026-12-10]]

---

## Starting state (found on arrival)

| Check | State |
|-------|-------|
| Ethernet / DHCP | ✅ `enp2s0` up, leased **192.168.1.121**, gw 192.168.1.1 |
| Internet + DNS | ✅ |
| Tailscale | ✅ `100.73.143.25`, **direct** to laptop |
| Cloudflare Tunnel | ✅ active |
| Nginx | ✅ 19 sites |
| Docker | ✅ 29 containers up |
| AdGuard | 🔴 **container absent** (stack was `down`'d 2026-10-12 per [[adguard-move-cleanup]]; volumes kept) |
| Host resolver | 🟡 Tailscale-managed `100.100.100.100` |
| Kernel | 🟡 reboot pending (`7.0.0-48` installed) |
| Disk | 🟡 70% (65G/98G) |
| github-stats-extended | 🟡 unhealthy (healthcheck hit `localhost` → `::1`) |

The server came up on the **same LAN IP and the same IPv6 address** as before the move (`2405:9800:b500:9736:692:26ff:fe01:ecaf`), same AIS `/64` prefix.

---

## What was done (in order)

### 1. AdGuard restored (`~/dns`, project `dns`)

```bash
cd ~/dns && docker compose up -d
```

`compose down` removes containers but keeps named volumes; `dns_adguard-conf` + `dns_adguard-work` were intact, so the old config (2 upstreams: Quad9 DoH + Cloudflare DoH, 202k filter rules) came straight back. No first-run wizard.

> Cold start: the first forwarded query (`example.com`) timed out while filter lists were still loading; retries answered normally. `doubleclick.net` → `0.0.0.0` (blocked) is answered locally and works immediately.

### 2. Host resolver baseline restored

Cause: Tailscale had `CorpDNS: true`, and since `systemd-resolved` is disabled it rewrites `/etc/resolv.conf` on boot → `100.100.100.100`, clobbering the static file from [[2026-08-24-searxng-dns-outage-fix]].

```bash
sudo cp -P /etc/resolv.conf /etc/resolv.conf.bak-tailscale-20261210
sudo tailscale set --accept-dns=false
sudo tee /etc/resolv.conf >/dev/null <<'RCONF'
# Static resolv.conf — systemd-resolved is intentionally disabled so AdGuard
# (Docker container, bound to 0.0.0.0:53) owns port 53 on this host.
# AdGuard is primary; 1.1.1.1 is a fallback if the container is ever down
# (e.g. very early boot before Docker starts).
nameserver 127.0.0.1
nameserver 1.1.1.1
options edns0 trust-ad
RCONF
```

Verified `CorpDNS: false`, host resolves, and a fresh `db-network` container inherits `ExtServers: [host(127.0.0.1) host(1.1.1.1)]`. The static file **survived the reboot**.

> **Why the recreate pass:** Docker writes a container's `/etc/resolv.conf` at **creation**, not at restart. Every container created this boot had `<100.100.100.100, fd7a:115c:a1e0::53>` baked in — dead once `accept-dns=false`. `docker compose restart` does **not** fix it; only `up -d --force-recreate` regenerates the file.

### 3. Container recreate pass (app + platform only)

```bash
# apps
cd ~/dns && docker compose up -d --force-recreate
cd ~/application/bytestash && docker compose up -d --force-recreate
cd ~/application/homarr && docker compose up -d --force-recreate
cd ~/application/infisical && docker compose up -d --force-recreate
cd ~/application/ots && docker compose up -d --force-recreate
cd ~/application/portainer && docker compose up -d --force-recreate
cd ~/application/stirlingpdf && docker compose up -d --force-recreate
cd ~/application/github-stats-extended && docker compose up -d --force-recreate

# platform (monitoring + gate/guard/discover)
cd ~/platform && docker compose \
  -f docker-compose.observability.yml \
  -f docker-compose.platform.yml up -d --force-recreate

# penpot
cd ~/application/penpot && docker compose up -d --force-recreate
```

DB stacks (`postgres`, `valkey`, `mongodb`, `couchdb`, `seaweedfs`) were **left untouched** — they need no external DNS. They still carry the stale forwarder in `/etc/resolv.conf`; recreate them at the next maintenance window for full consistency.

`searxng` already had explicit `dns: [1.1.1.1, 9.9.9.9]` from the Aug 24 fix — untouched.

### 4. github-stats-extended healthcheck fix

`wget --spider http://localhost:9000/...` resolved `::1`, but Node binds IPv4 only (`0.0.0.0:9000`) → connection refused → `unhealthy`.

```
docker-compose.yml (backup: docker-compose.yml.bak-20261210-healthcheck)
-  test: ["CMD","wget","--spider","-q","http://localhost:9000/api/status/up"]
+  test: ["CMD","wget","--spider","-q","http://127.0.0.1:9000/api/status/up"]
```

`docker compose up -d` → **healthy** within 40s.

### 5. Reboot into kernel `7.0.0-48`

`sudo systemctl reboot`. SSH back in ~30s. All 5 systemd services active, **30 containers running**, AdGuard back up automatically (`restart: unless-stopped`).

---

## Verification evidence

```
uname -r                                  → 7.0.0-48-generic
/var/run/reboot-required                  → clear
head /etc/resolv.conf                     → static file (127.0.0.1 + 1.1.1.1)
dig @127.0.0.1 example.com                → answers
dig @127.0.0.1 doubleclick.net            → 0.0.0.0 (blocked)
nslookup example.com 192.168.1.121 (PC)   → answers   (v4 LAN path OK)
nslookup example.com <AdGuard IPv6> (PC)  → timed out (needs UFW :53 v6 rule)
docker ps                                 → 30 running, 0 unhealthy
grafana/search/container/adguard/overview → 302/200/200/302/200 via Cloudflare
```

---

## Phase 2 — applied & verified (user-side, 2026-12-10)

| Item | Status | Evidence |
|------|--------|----------|
| UFW `:53` rules | ✅ | `ufw status numbered` → `[4] 53/udp`, `[5] 53/tcp` from `192.168.1.0/24`; `[7] 53/udp`, `[8] 53/tcp` from `2405:9800:b500:9736::/64`. nftables counter on the v6 rule hit (27 packets) |
| Router DHCP DNS | ✅ | PC learns `192.168.1.121` + `1.1.1.1` via DHCP |
| Router IPv6 DNS | ✅ | PC learns `…:ecaf` + `2606:4700:4700::1111` via DHCPv6 |
| DHCP reservation | ⚠️ | Server still holds `.121`; reservation row itself can only be confirmed in the router UI (MAC `04:92:26:01:ec:af`) |
| Device-wide filtering | ✅ | AdGuard query log shows LAN clients: `192.168.1.124` (42), `.128` (39), `.126` (8), `.104` (10), `.141` (6), `.112` (4), `.103` (1); 69 entries with `IsFiltered: true`; PC `doubleclick.net` blocked by `\|\|doubleclick.net^` |

Notes:
- After the router change, Windows kept the router's `fe80::1` first in its DNS list until `ipconfig /release6` + `/renew6`; after renewal AdGuard is preferred. `fe80::1` remains last as a fallback.
- `querylog.json` flushes in ~1000-entry batches (`size_memory: 1000`), so file mtime is not a liveness signal — the UI query log is memory-backed and live.
- Broken filter list: `nextdns/cname-cloaking-blocklist` URL returns 404 on every refresh (pre-existing; remove/update it in AdGuard).
- Stale `querylog.json.1` = 939MB (rotated 2026-10-12); safe to truncate at the next cleanup.

Reference values (unchanged from above):

```bash
sudo ufw allow from 192.168.1.0/24 to any port 53 proto udp comment 'DNS v4 LAN'
sudo ufw allow from 192.168.1.0/24 to any port 53 proto tcp comment 'DNS v4 LAN'
sudo ufw allow from 2405:9800:b500:9736::/64 to any port 53 proto udp comment 'DNS v6 LAN'
sudo ufw allow from 2405:9800:b500:9736::/64 to any port 53 proto tcp comment 'DNS v6 LAN'
```

---

## Rollback (if AdGuard misbehaves)

```bash
cd ~/dns && docker compose down        # NOT -v
```

Host keeps working via the `1.1.1.1` fallback in the static resolv.conf. Router rollback: set DHCP DNS back to Automatic.

---

## Related

- [[homelab-infra-audit-2026-12-10]]: full 9-section snapshot
- [[adguard-move-cleanup]]: the October move-out counterpart
- [[adguard]]: component notes (resolv.conf + Tailscale gotcha)
- [[router-dns-setup]]: router walkthrough
