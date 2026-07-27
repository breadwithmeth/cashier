# Tracking Documentation

> **Purpose.** Reference for the tracking discipline. Tracking is replaceable (ADR-0005); the goal is that operators can swap the default ByteTrack for an alternative tracker without touching anything outside the plugin folder or the config key.

## Responsibilities

- Document the `Tracker` interface from `libs/contracts/tracks`:
  - `Update([]RawDetection, Frame) -> []Track`
  - `Reset()` — invoked at session start
- Document the default implementation (`bytetrack` in `libs/vision-libs/bytetrack`) including the tuning knobs exposed via config (`vision.tracker.bytetrack.*`), their default values, and which ADR froze them.
- Document **scoping boundaries**:
  - Track IDs are scoped to a single `session_id` and are never reused across ingestor restarts (ADR-0009).
  - Tracks do **not** carry any biometric identity; "this is the same person" exists **within a session only**, never across.
  - `Track.health` is consumed by the deriver to decide on End-of-Track events; health is plugin-defined.
- Document the lifecycle of a `Track`:
  - Birth (after N consecutive detections or per plugin's anti-noise rule).
  - Updates (bbox smoothing, class confidence).
  - Death (after N consecutive missed frames, per plugin config).
- Document the metrics emitted by the tracker stage: births/s, deaths/s, identity switches, association time p95, lost-track re-associations.

## Interactions

- Detection is the only input to tracking (`docs/ai/`).
- The deriver is the only consumer of tracks (`docs/pipeline/`, `docs/events/`).
- Track IDs are passed into `RetailEvent` payloads as `TrackRef` (short-lived, session-scoped — see `libs/contracts/tracks`).

## Future evolution

- Alternatives (`strongsort`, `sort`, `deepsort-without-identity`) drop in as additional folders in `libs/vision-libs/`; each requires an ADR describing expected behavior changes and golden-sequence results.
- Re-identification across sessions is **forbidden** by ADR-0009; a future ADR **explicitly overriding** it would need legal sign-off and is therefore not in the current roadmap.

## Anti-patterns

- Tracker plugins persisting track state to disk or DB — never.
- Track ID leak beyond a session — never.
- Tracker emitting events — never (only the deriver does).
- Carrying forward track identity as biometrics — explicitly forbidden.
