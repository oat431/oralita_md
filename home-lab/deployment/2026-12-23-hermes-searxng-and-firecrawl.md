---
title: "Hermes Search on SearXNG, and the Firecrawl Plan"
tags: [homelab, deployment, searxng, firecrawl, hermes]
created: 2026-12-23
---

# Hermes search on SearXNG (done) and Firecrawl (next) — 2026-12-23

**Start here tomorrow:** section 2, step 1. Firecrawl is cloned on `flowero` but has not been started.

| Item | State |
|---|---|
| Hermes searches through SearXNG on `flowero` | ✅ Done and tested |
| Hermes reads web pages (`web_extract`) | ❌ Broken until Firecrawl runs |
| Firecrawl | ⚠️ Cloned, not started |
| SearXNG engine tuning | ⚠️ Tested, not applied |

## 1. Done: Hermes uses SearXNG on flowero

**Why:** all six Hermes profiles on the Windows PC pointed at `http://localhost:7008`. Nothing was listening there, so Hermes quietly used a free public search instead.

**Changed** (on the PC only):

```bash
# run for: default, auditor, designer, manager, operator, worker
hermes -p <profile> config set SEARXNG_URL http://100.73.143.25:7004   # SearXNG over Tailscale
hermes -p <profile> config set web.search_backend searxng              # stays on SearXNG if an API key is added

# the MCP server keeps its own copy of the address
hermes -p default config set mcp_servers.searxng.env.SEARXNG_URL http://100.73.143.25:7004
```

**Checked:** a real search with each profile's settings was answered by SearXNG with no fallback. One MCP call returned results.

**Way back:** each profile folder has `config.yaml.bak-20261223-searxng`. The old address was `http://localhost:7008`.

Keep Tailscale on. Without it, expect Hermes to fall back to public search without saying so. `one-shot keyless rescue` in `logs/agent.log` means it did.

## 2. Start Firecrawl

**Where:** `flowero`, `~/application/firecrawl` (git clone of `main`, commit `25528c1c5`).

**Decisions:**

- **Valkey: share** `local-valkey`, using database `/1`.
- **Postgres: keep Firecrawl's own.** Theirs needs the `pg_cron` extension, changes 16 server-wide settings and is built for Postgres 17. `local-postgres` is version 18 and also serves Keycloak and Infisical. A separate database on it would not separate any of that.
- **Port 7009 on the Tailscale address only.** Firecrawl has no sign-in. Its default port `3002` is listed for the URL shortener in [[home-lab-apps]], and `7009` became free when Penpot was removed.

### Steps

1. In `.env`, delete the line `POSTGRES_DB=firecrawl`. Their Postgres allows `pg_cron` only in a database named `postgres`, so setup would fail. ❓ Read from their code, not run.
2. Add one line to `.env`. If the password has `@ : / #` in it, percent-encode them.

```ini
REDIS_URL=redis://:<valkey-password>@valkey:6379/1
```

3. Create `docker-compose.override.yaml` next to their compose file:

```yaml
services:
  api:
    image: ghcr.io/firecrawl/firecrawl:latest      # download their image, don't build
    restart: unless-stopped                        # their file sets no restart policy
    dns: [1.1.1.1, 9.9.9.9]                        # skip AdGuard, which blocks Google
    ports: !override ["100.73.143.25:7009:3002"]   # Tailscale only
    networks: [backend, db-network]                # db-network has the shared Valkey
    depends_on:
      redis: !reset null                           # stop waiting for their Redis
  playwright-service:
    image: ghcr.io/firecrawl/playwright-service:latest
    restart: unless-stopped
    dns: [1.1.1.1, 9.9.9.9]
  nuq-postgres:
    image: ghcr.io/firecrawl/nuq-postgres:latest
    restart: unless-stopped
  rabbitmq:
    restart: unless-stopped
  redis: {profiles: [unused]}                      # a profile nobody enables, so it never starts
  foundationdb: {profiles: [unused]}               # only needed when NUQ_BACKEND=fdb
  foundationdb-init: {profiles: [unused]}
networks:
  db-network:
    external: true
```

4. Start it:

```bash
cd ~/application/firecrawl
docker compose config --services   # expect only: api, playwright-service, nuq-postgres, rabbitmq
docker compose pull                # download the images
docker compose up -d --no-build    # start without building on the server
docker compose ps                  # all four should be up
```

5. Read a real page:

```bash
curl -s -X POST http://100.73.143.25:7009/v2/scrape -H 'Content-Type: application/json' -d '{"url":"https://example.com","formats":["markdown"]}'
```

It works when the reply has `"success":true` and some markdown.

6. Point Hermes at it, in each of the six profiles (Operator can do this), then type `/reload` in open chats:

```bash
hermes -p <profile> config set FIRECRAWL_API_URL http://100.73.143.25:7009   # use your own instance
hermes -p <profile> config set web.extract_backend firecrawl                 # read pages with it
```

7. Add Firecrawl to [[home-lab-apps]]. Save the output of `docker compose images` as the versions to return to.

**If it fails:** read `docker compose logs api`, then `docker compose logs nuq-postgres`. If it was already started with the wrong `POSTGRES_DB`, run `docker compose down` first, so the next start makes a new database. ❓

**Way back:** run `docker compose down`, then delete the override file and the `REDIS_URL` line. `local-postgres` is never touched.

## 3. Optional: tune SearXNG

These were tested by asking for the engines through the API. `settings.yml` is unchanged.

| Setting | Now | Change to | Measured on 2026-12-23 |
|---|---|---|---|
| `bing` | on | off | 1 of 24 results on topic |
| `yahoo` | off | on | 21 of 21 on topic |
| `default_lang` | `auto` | `en-US` | Thai text in 7 of the top 10 for an English query |

"On topic" means the result mentions two words from the query. Thai searches still return Thai, and `:th ` before a query asks for more.

```bash
cd ~/application/searxng
sudo cp core-config/settings.yml core-config/settings.yml.bak-20261223   # way back
sudo nano core-config/settings.yml                                        # sudo: the container's user owns it
docker compose restart                                                    # loads the new settings
```

```yaml
search:
  default_lang: en-US    # was auto

engines:
- name: bing
  disabled: true         # was false
- name: yahoo            # new entry
  disabled: false
```

Change only these lines. To undo, copy the backup over `settings.yml` and restart.

## Open items

| Item | Owner |
|---|---|
| Section 2, steps 1 to 5 | Panomete |
| Check Firecrawl, then step 6 | Operator |
| Section 3 | Panomete |
| `fireclaw` database on `local-postgres` is empty and unused: keep or drop | Panomete |
| Record Firecrawl as an exception to the one-Postgres rule | Panomete to approve, Operator to draft |
| [[port-convention]]: its firewall rule allows `100.73.0.0/16`, which misses devices such as the laptop. Tailscale uses `100.64.0.0/10` | Panomete |
