# TugMeridian
> Tide-aware tugboat crew dispatch for port authorities that are tired of spreadsheets

TugMeridian is a real-time harbor operations platform that syncs tidal data, vessel ETAs, and union shift rules to automatically schedule tugboat crews and harbor pilots. It handles last-minute emergency tow dispatch, USCG compliance logging, and fires SMS alerts the moment a late container ship is about to detonate your entire crew rotation. Maritime scheduling has been broken for decades and nobody fixed it — so I did.

## Features
- Real-time tidal sync with automatic crew window recalculation on every tide change
- Matches tugboat availability against 47 configurable union shift rule templates
- Native integration with MarineTraffic AIS feeds for live vessel ETA ingestion
- Emergency tow dispatch queue with priority escalation and fallback pilot assignment
- Full USCG audit log export — one click, no cleanup required

## Supported Integrations
MarineTraffic, PierVantage, NOAA Tides & Currents API, Twilio, VesselFinder, HarborSync Pro, Stripe, CrewBase, TideMatrix, PagerDuty, PortLedger, ShiftWave

## Architecture
TugMeridian is built on a microservices backbone — the dispatch engine, tidal ingestion service, and compliance logger all run independently and communicate over an internal event bus. Crew state and shift data are persisted in MongoDB, which gives me the flexibility to model complex union rule documents without fighting a rigid schema. Real-time vessel position updates are cached in Redis as the long-term source of truth for AIS track history. The whole thing runs containerized on a single beefy VPS and has not gone down once in production.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.