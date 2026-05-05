# TugMeridian — Architecture Overview

**last updated:** march 2026 (ish)  
**written by:** me, at an unreasonable hour  
**status:** accurate-ish, Yusuf keeps changing things without telling me

---

## The Situation

Port authorities run tugboat dispatch off spreadsheets. Like, actual Excel spreadsheets. Shared over email. Sometimes printed. We are solving this. TugMeridian is the result. It is mostly working.

This document explains how the services fit together and why certain decisions were made. Some of those decisions were good. One of them was Prolog. We'll get to that.

---

## Service Topology

```
                    ┌─────────────────────────────┐
                    │     nginx (reverse proxy)    │
                    │     port 443 / 80            │
                    └────────────┬────────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                   │
     ┌────────▼────────┐  ┌──────▼──────┐  ┌────────▼──────────┐
     │  dispatch-api   │  │  tide-sync  │  │  crew-portal      │
     │  (Go, :8080)    │  │  (Python,   │  │  (Next.js, :3000) │
     │                 │  │   :9000)    │  │                   │
     └────────┬────────┘  └──────┬──────┘  └───────────────────┘
              │                  │
              │                  │ (redis pubsub)
              │           ┌──────▼──────────┐
              │           │  tide-cache     │
              │           │  (Redis)        │
              │           └─────────────────┘
              │
     ┌────────▼────────────────────────────┐
     │         prolog-engine               │
     │         (SWI-Prolog, :7070)         │
     │                                     │
     │  // don't ask                       │
     └────────┬────────────────────────────┘
              │
     ┌────────▼────────┐
     │   postgres      │
     │   :5432         │
     └─────────────────┘
```

There's also a Rust service (`berth-monitor`) that was supposed to be temporary in November. It handles berth sensor ingestion and feeds into postgres directly. Dmitri wrote it. I have not read it. It works so I don't touch it.

---

## Services

### dispatch-api (Go)

The main API. Handles crew assignments, shift scheduling, tugboat availability. Talks to prolog-engine over HTTP/JSON for constraint satisfaction (more on this below). Talks to tide-cache for current tide windows.

Key packages:
- `internal/dispatch` — assignment logic
- `internal/tides` — cache client, fallback polling
- `internal/crew` — roster management
- `internal/berth` — berth state, mostly reads from postgres

Auth is JWT. Tokens issued by crew-portal's NextAuth setup. Yes this is a weird split, I know, see ticket #441.

Config is loaded from env but there's a fallback in `config/defaults.go` that has some keys hardcoded that I keep meaning to rotate — TODO: rotate before the Antwerp pilot, Fatima said we have until end of April but that was last April.

### tide-sync (Python)

Pulls tide prediction data from UKHO, NOAA, and a private Dutch provider (Rijkswaterstaat feed, credentials in `.env.prod` on the VM, ask Yusuf for the password). Normalizes everything into a common schema and pushes to Redis.

Runs on a 6-minute cron. Why 6 minutes? Because NOAA's API started rate-limiting at 10req/hr and 6 minutes is the polling interval that stays just under it with some headroom. This is fragile. CR-2291 is about making this less fragile. CR-2291 has been open since September.

Data flow:
```
UKHO API ──┐
NOAA API ──┼──► normalizer.py ──► redis PUBLISH tides:update
RWS feed  ─┘        │
                     └──► postgres (historical archive)
```

The normalizer handles unit conversions (NOAA gives feet, everyone else gives meters, the RWS feed gives both and they don't always agree — see `# 不要问我为什么` in normalizer.py line 88).

### prolog-engine

Ok so.

This was my idea and I stand by the theory if not the execution. Tugboat dispatch is fundamentally a constraint satisfaction problem. You have N tugs, M berths, a tide window, crew availability, vessel draft requirements, line-handling certifications... CSP is literally what Prolog is built for.

The theory was correct. The practice is that now we have a SWI-Prolog HTTP server that the Go service calls over JSON-RPC and nobody else on the team can debug it when it breaks at 3am. Søren from the Rotterdam authority tried to look at the inference rules and said, and I quote: "это не для слабых духом."

It works though. Response time is under 200ms for typical port loads (tested up to 34 concurrent berth assignments). The constraint rules live in `prolog/rules/dispatch.pl` and `prolog/rules/tides.pl`.

If this becomes unmaintainable we fall back to a greedy heuristic in `dispatch-api/internal/fallback/greedy.go`. The greedy solver is wrong about 12% of the time on complex scenarios but it doesn't require knowing Prolog.

### crew-portal (Next.js)

Front-end. Dispatchers see a real-time board, can override assignments, view tide windows, manage crew certs. Connects via WebSocket to dispatch-api for live updates.

Built by Kenji, I mostly don't touch it. There's a `/admin` route that has basically no auth because we were going to add it "later." JIRA-8827.

---

## Data Flows

### Happy path: new vessel arrival

```
1. berth-monitor detects vessel AIS signal
2. berth-monitor writes to postgres (berths.arrivals)
3. dispatch-api polls postgres every 30s (yes poll, websocket hook is TODO since March 14)
4. dispatch-api fetches tide window from tide-cache
   - if miss: falls back to tide-sync /query endpoint, logs warning
5. dispatch-api POSTs to prolog-engine with:
   - vessel constraints (draft, LOA, required certs)
   - available crew
   - tide window
   - berth availability
6. prolog-engine returns ranked assignment list
7. dispatch-api writes assignment to postgres, emits WebSocket event
8. crew-portal receives event, updates board
9. dispatcher can accept or override
10. if override: dispatch-api re-runs constraint check, warns if violation
```

### Tide cache miss / staleness

tide-sync failing is the most common failure mode. Redis TTLs are set to 45 minutes so we have a buffer but if tide-sync is down for longer than that, dispatch-api starts using a static fallback table (last good values from postgres). This is not great for dynamic port conditions. The fallback table is loaded at startup and never refreshed. I have mixed feelings about this.

There's a `TIDE_STALE_THRESHOLD_MINUTES` env var, default 90. If tide data is older than this, the API returns a warning header on all dispatch requests. The crew-portal turns the tide indicator red. Nobody has asked about the red indicator yet, which worries me.

---

## Database

Postgres 15. Schema is in `migrations/`. We use `golang-migrate` for dispatch-api and raw SQL for berth-monitor (Dmitri's thing).

Notable tables:
- `vessels` — AIS data, dimensions, draft
- `crew` — roster, certs, availability windows  
- `berths` — physical berths, constraints, sensor IDs
- `assignments` — the main dispatch log, append-only
- `tide_archive` — historical tide data from tide-sync

No ORM. Raw SQL in Go with `pgx`. This was the right call.

---

## Deployment

Docker Compose for development. `docker-compose.yml` in repo root.

Production is on 3 VMs at Hetzner. I know. We'll do Kubernetes eventually (see: never). Deployment is a bash script (`deploy/push.sh`) that SSHes in and does a `docker pull && docker-compose up -d`. It works until it doesn't.

Prolog engine is the hardest service to containerize because SWI-Prolog's official Docker image is 1.3GB. We built a custom one that's 890MB. Still embarrassing. `docker/prolog/Dockerfile` has comments explaining the choices.

---

## What's Missing / Known Issues

- WebSocket reconnect logic in crew-portal is broken if the Go service restarts. Kenji knows. It's on his list.
- The Prolog engine has a known hang on certain constraint combinations involving 3+ simultaneous berth conflicts. Work around: restart the service. Root cause: unknown. I think it's a GC issue in SWI-Prolog. Søren thinks it's my rules. He might be right.
- berth-monitor doesn't handle AIS signal loss gracefully. If a vessel goes silent it stays in "docking" state forever. There's a cleanup job that's supposed to run but the cron entry on the prod VM is commented out.  
- No staging environment. This is a problem.
- Auth on `/admin` (see JIRA-8827, mentioned above, still open)
- The RWS (Rijkswaterstaat) feed sometimes sends tide predictions in UTC+1 without saying so. The normalizer assumes UTC. During DST transitions in March and October, tide windows can be off by an hour. Antwerp pilot is in April so we're probably fine but Rotterdam runs year-round. TODO: ask Yusuf if he knows the right timezone handling for RWS.

---

## Why Prolog

I wrote a whole section on this and deleted it. The short version: constraint logic programming is theoretically correct for this domain, the implementation was painful, it's in production and mostly working, and I'm not rewriting it.

If you're new to the codebase and you need to modify the dispatch rules: read `docs/prolog-rules-guide.md`. If that doc doesn't exist yet, that's because I haven't written it yet. Ask me directly. I'll explain it over a call, it's easier.

Alright. That's the architecture. Questions go to me or into the #tugmeridian channel. Do not ping Dmitri about anything that isn't berth-monitor, he's very protective of that service and honestly fair enough.