# CHANGELOG

All notable changes to TugMeridian are documented here. I try to keep this up to date but no promises.

---

## [1.4.2] - 2026-04-18

- Fixed a gnarly race condition in the tidal sync pipeline where overlapping ETA updates from AIS feeds would occasionally clobber each other and produce ghost crew assignments (#1337). This was brutal to track down.
- SMS alert batching now respects port-specific quiet hours so dispatchers aren't getting blown up at 0300 for a vessel that's still six hours out
- Minor fixes

---

## [1.4.0] - 2026-03-03

- Overhauled the union shift rule engine to handle split-shift edge cases under ILWU and ILA agreements — previously it would just silently schedule someone into an overtime violation which, uh, was not great (#892)
- Emergency tow dispatch queue now surfaces the closest available pilot first instead of the one who's been idle longest; turns out idle time is a terrible proxy for proximity
- USCG compliance log exports now include the corrected vessel IMO fields and will no longer choke on foreign-flagged vessels with non-standard callsign formats (#1021)
- Performance improvements

---

## [1.3.1] - 2025-11-14

- Patched the harbor pilot availability grid so that back-to-back deep-draft assignments no longer double-count rest period minimums (#441). Ports with high tanker traffic were getting hit by this constantly.
- Tidal window calculations for restricted-draft berths now pull from the correct datum baseline — was accidentally using MLLW where the port config specified MLW, which caused some overly conservative scheduling windows
- Minor fixes

---

## [1.2.0] - 2025-09-27

- Initial rollout of the late-vessel cascade alerting system — when a container ship blows past its ETA threshold, TugMeridian now automatically flags every downstream crew rotation that's at risk and fires SMS to the duty supervisor instead of just logging it somewhere nobody checks
- Added configurable dwell-time buffers per berth type (ro-ro, tanker, container) so the auto-scheduler stops treating a car carrier like a harbor tug in terms of turnaround expectations
- Rewrote the shift handoff summary report from scratch because the old one was basically unreadable and I was embarrassed every time someone asked me to walk them through it