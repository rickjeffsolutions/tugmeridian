# TugMeridian API Reference

**Version:** 2.3.1 (internal — changelog says 2.2.9, idk, Riku bumped it last week without telling anyone)
**Base URL:** `https://api.tugmeridian.io/v2`
**Auth:** Bearer token, see §Authentication. WebSocket uses ticket-based (explained below, eventually)

> **NOTE:** v1 endpoints are deprecated as of March but we haven't killed them yet because Port Vantaa is still on them. Don't document v1 to new integrators. Just don't.

---

## Authentication

```
POST /auth/token
```

Request:
```json
{
  "client_id": "your_client_id",
  "client_secret": "your_client_secret",
  "scope": "dispatch.read dispatch.write tidal.subscribe compliance.export"
}
```

Response:
```json
{
  "access_token": "tmrd_live_eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```

Tokens expire in 1 hour. Refresh before expiry or you'll get 401s mid-shift and the dispatchers will yell at you (ask me how I know). There's a `/auth/refresh` endpoint I haven't documented yet — TODO before the Rotterdam demo.

---

## Dispatch Endpoints

### List Active Dispatches

```
GET /dispatches
```

Query params:
| Param | Type | Description |
|-------|------|-------------|
| `port_id` | string | required. LOCODE format (e.g. `FIHEL`, `NLRTM`) |
| `status` | string | `pending`, `active`, `completed`, `cancelled`. Default: `active` |
| `limit` | int | max 100, default 25 |
| `offset` | int | pagination offset |
| `from_ts` | ISO8601 | filter by dispatch created time |

Example response:
```json
{
  "dispatches": [
    {
      "id": "dsp_7x9mKR4bPqW2",
      "vessel_imo": "9395044",
      "vessel_name": "MSC AURORA",
      "port_id": "FIHEL",
      "berth": "Vuosaari_B7",
      "tug_ids": ["tug_HELS_021", "tug_HELS_034"],
      "eta": "2026-05-06T04:15:00Z",
      "tidal_window_start": "2026-05-06T03:45:00Z",
      "tidal_window_end": "2026-05-06T06:00:00Z",
      "status": "pending",
      "crew_confirmed": false,
      "created_at": "2026-05-05T22:01:44Z"
    }
  ],
  "total": 1,
  "limit": 25,
  "offset": 0
}
```

### Create Dispatch

```
POST /dispatches
```

```json
{
  "vessel_imo": "9395044",
  "port_id": "FIHEL",
  "berth": "Vuosaari_B7",
  "tug_ids": ["tug_HELS_021"],
  "eta": "2026-05-06T04:15:00Z",
  "notes": "Captain requests 2-tug assist, aft thruster offline"
}
```

The `tug_ids` array is validated against the tidal window automatically. If you try to assign a tug that's already committed during the same window you'll get a `409 Conflict` with a `tug_conflict` error code. This was CR-2291, took forever.

### Update Dispatch

```
PATCH /dispatches/{dispatch_id}
```

Partial updates only. You can change `status`, `tug_ids`, `berth`, `notes`. You cannot change `vessel_imo` or `port_id` after creation — that was a deliberate decision, complain to Aleksandr not me.

### Crew Assignment

```
POST /dispatches/{dispatch_id}/crew
```

```json
{
  "assignments": [
    {
      "tug_id": "tug_HELS_021",
      "crew": [
        { "crew_id": "crew_8812", "role": "master" },
        { "crew_id": "crew_9043", "role": "engineer" },
        { "crew_id": "crew_7751", "role": "deckhand" }
      ]
    }
  ]
}
```

Crew availability is checked against their rest-hour log (STCW compliance, see §Compliance). Returns `422` if any crew member is in a mandatory rest period. The minimum crew config per tug is 3 persons — this is hardcoded, not configurable, I know it's annoying, JIRA-8827.

---

## Tidal Feed

This is the part everyone always asks about at integrations calls.

### Get Current Tidal Data

```
GET /tidal/{port_id}/current
```

Returns the live tidal state for the port. We pull from NOAA, SHOM, and FMI depending on region — don't ask me which one wins when they disagree, the algorithm is Dmitri's and I don't fully understand it.

```json
{
  "port_id": "FIHEL",
  "timestamp": "2026-05-05T23:00:00Z",
  "water_level_m": 0.34,
  "trend": "rising",
  "next_high": "2026-05-06T05:12:00Z",
  "next_low": "2026-05-06T11:47:00Z",
  "source": "FMI",
  "confidence": 0.91
}
```

### Get Tidal Forecast

```
GET /tidal/{port_id}/forecast
```

Query params:
- `hours` — how far ahead, max 72, default 24
- `interval_min` — data interval in minutes, 15 or 60, default 60

Returns array of predictions. Used by the dispatch planner to compute valid tidal windows. The confidence score drops off after ~48h, below 0.6 we flag it in the UI as "estimated." This threshold was calibrated against TransUnion— wait no wrong tab, it was calibrated against Finnish Meteorological Institute validation data, Q3 2024.

### WebSocket: Subscribe to Tidal Events

First get a WS ticket:
```
POST /tidal/ws-ticket
```
Response: `{ "ticket": "wst_a7K2mPxQr9Bv...", "expires_in": 30 }`

Then connect:
```
wss://ws.tugmeridian.io/v2/tidal?ticket=wst_a7K2mPxQr9Bv...
```

Subscribe to a port:
```json
{ "action": "subscribe", "port_id": "NLRTM" }
```

You'll receive events like:
```json
{
  "event": "tidal_update",
  "port_id": "NLRTM",
  "water_level_m": 1.12,
  "trend": "falling",
  "timestamp": "2026-05-05T23:15:00Z"
}
```

And anomaly alerts:
```json
{
  "event": "tidal_anomaly",
  "port_id": "NLRTM",
  "type": "surge_warning",
  "severity": "high",
  "message": "Unexpected surge detected, +0.4m above forecast",
  "timestamp": "2026-05-05T23:17:00Z"
}
```

Heartbeat: send `{ "action": "ping" }` every 30s or the connection drops. We tried 60s, Rotterdam had issues. 30s it is.

---

## WebSocket: Dispatch Events

```
wss://ws.tugmeridian.io/v2/dispatches?ticket=wst_...
```

Same ticket mechanism. Subscribe by port:
```json
{ "action": "subscribe", "port_id": "FIHEL", "events": ["dispatch.created", "dispatch.updated", "crew.confirmed"] }
```

If you leave `events` empty you get everything. Most integrators do this then regret it because Rotterdam generates like 400 events/hour during peak shifts. No rate limiting on our side (yet, TODO before Q3).

Event types:
- `dispatch.created`
- `dispatch.updated`
- `dispatch.cancelled`
- `crew.confirmed`
- `crew.conflict` — someone tried to double-assign
- `vessel.eta_revised`
- `tug.unavailable` — mechanical or crew issue flagged by ops

---

## Compliance Export

This section took the longest to build. Don't touch the export formats without talking to Fatima first, she has the IMO contacts.

### STCW Rest Hours Export

```
GET /compliance/stcw/rest-hours
```

Query params:
| Param | Type | Notes |
|-------|------|-------|
| `port_id` | string | required |
| `crew_ids` | CSV | optional, defaults to all crew at port |
| `from` | ISO8601 | required |
| `to` | ISO8601 | required, max range 31 days |
| `format` | string | `json` (default), `csv`, `pdf` |

The PDF format is... not great. It works. Don't zoom in too much on the fonts. That's on the list.

CSV format includes headers:
```
crew_id,crew_name,role,shift_start,shift_end,rest_hours_preceding,compliant,violation_type
```

`violation_type` is empty string if compliant. Possible values: `insufficient_rest`, `excessive_hours`, `weekly_limit_exceeded`.

### MLC Work Record Export

```
GET /compliance/mlc/work-records
```

Same params as STCW. Returns MLC 2006 formatted records. We added this in February after two ports asked in the same week — voir ce qui arrive quand on attend que les clients demandent.

Format: JSON or XML. The XML schema is in `/docs/schemas/mlc_work_record_v1.xsd` — blocked since March 14 on getting that file actually into the repo, ask Riku.

### Port State Control Report

```
POST /compliance/psc/report
```

Generates a Port State Control inspection-ready summary. Requires `compliance.export` scope.

```json
{
  "port_id": "FIHEL",
  "vessel_imo": "9395044",
  "inspection_date": "2026-05-06",
  "include_sections": ["crew_rest", "watch_schedules", "tug_operations"]
}
```

Response is always PDF. We looked at returning JSON but the PSC inspectors print everything anyway so... why.

---

## Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `auth_expired` | 401 | Token expired |
| `auth_invalid` | 401 | Bad credentials |
| `port_not_found` | 404 | LOCODE not recognized |
| `tug_conflict` | 409 | Tug already assigned in window |
| `crew_rest_violation` | 422 | Crew in mandatory rest period |
| `tidal_window_closed` | 422 | Requested time outside safe tidal window |
| `dispatch_immutable` | 400 | Field cannot be changed after creation |
| `rate_limited` | 429 | Slow down |
| `internal` | 500 | Something broke on our end, open a ticket |

All errors return:
```json
{
  "error": "tug_conflict",
  "message": "human readable description",
  "details": {}
}
```

`details` varies by error type. For `tug_conflict` it includes which dispatch is holding the tug and the conflicting time window.

---

## Rate Limits

- REST: 300 req/min per token, 1000 req/min per IP
- WebSocket: 1 connection per port per token (open a second one and the first gets booted, we should fix this but, eh)
- Compliance exports: 10 per hour per port, PDF generation is expensive

Headers returned on every response:
```
X-RateLimit-Remaining: 287
X-RateLimit-Reset: 1746489600
```

---

## Changelog (API, not the app — Riku keeps those separate for some reason)

**2.3.1** — Added `confidence` field to tidal responses. Fixed PSC report crashing on vessels with no prior dispatches (oops).

**2.3.0** — MLC work records endpoint. WebSocket tidal anomaly events. Broke `tidal_window_closed` error for about 6 hours on the 18th, sorry.

**2.2.9** — Initial Rotterdam pilot support. `crew_conflict` event type added.

---

*Internal note: the sandbox env is `https://sandbox.api.tugmeridian.io/v2` — same auth, fake tidal data that cycles every 6h. Tell integrators to use it. Half of them hit prod directly anyway and we can't actually stop them with the current token system. Also don't share the sandbox creds below outside the partner portal.*

```
sandbox_client_id: tmrd_sandbox_client_8xKpQ2mRvT9
sandbox_client_secret: tmrd_sk_sandbox_Nv3Lw8ZpKx5Qm2Rj7Yt4Uc9Bd1Fh6Ga0Ie
```

*...yeah I know these are in the docs. Fatima said it's fine because it's the sandbox. It's fine.*