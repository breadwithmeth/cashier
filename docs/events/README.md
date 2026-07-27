# Events Documentation

> **Purpose.** The complete model of `RetailEvent`s: kinds, payloads, lifecycle, idempotency, and corrections. This is the contract between what the vision core emits and what the API core persists and serves.

## Responsibilities

- Document the `EventEnvelope` shape (see [`ARCHITECTURE.md` §9.1](../../ARCHITECTURE.md#91-the-unit)). Emphasize:
  - `envelope_id` (unique per envelope, idempotency)
  - `event_id` (logical, deduplicated)
  - `occurred_at` (UTC ms, monotonic-per-session)
  - `schema_version` (additive, from `libs/contracts/versioning`)
  - `session_id`, `camera_id`, `store_id`
  - `kind` (oneof the payload)
  - `trace_parent` (W3C)
- Document the v1 event kinds listed in [`ARCHITECTURE.md` §9.2](../../ARCHITECTURE.md#92-event-kinds-v1) along with their payloads, derivation source, and intended consumers.
- Document **kind lifecycle**: a kind is `Proposed` (文档 only) → `Accepted` (added to `libs/contracts/events`, contract tests) → `Deprecated` (no new envelopes of this kind are emitted, old ones retained) → `Removed` (not physically deleted from PG; just no longer queried by current API).
- Document **idempotency rules**:
  - The api ingress maintains a Redis `SET` of seen `event_id`s with a configurable TTL aligned to the expected gap between pipeline restarts.
  - Persistence is append-only; corrections always produce **new** envelopes ([ADR-0010](../../DECISIONS.md#adr-0010--append-only-events-with-corrections-as-new-records)).
  - The `event_id` is the canonical logical key; the `envelope_id` is the idempotency cache key.
- Document **correction flows**: how the deriver (or api re publisher) emits a `Correction` envelope referring to the original `event_id`. Query semantics: "the latest envelope per `event_id`".

## Interactions

- `docs/pipeline/` — births events from tracks.
- `docs/tracking/` — provides `TrackRef` for cross-referencing inside events.
- `docs/api/` — REST/WS surface exposing events to clients.
- `docs/storage/` — where `event_id` and `envelope_id` indexes live.

## Future evolution

- New event kinds are additive and require: (a) type in `libs/contracts/events`, (b) contract test for JSON shape, (c) inclusion in `docs/events/`, (d) derivation test in `apps/vision/internal/deriver`, (e) optional repository method in `libs/api-libs`. Renaming or removing a kind requires an ADR.
- Subscribing consumers should always read using the `schema_version` to gracefully handle additive fields.

## Anti-patterns

- Mutating an event in place. Never; corrections are new envelopes.
- Per-row policy TTLs in PostgreSQL. Events are retained indefinitely until explicitly archived by a future archival job (separate ADR).
- Emitting events with a wall-clock ordering assumption; only `session_id` + per-session monotonic counters establish order between vision and api.
- A producer other than the vision core emitting retail event kinds. Diagnostic kinds (PipelineDiagnostic, Heartbeat) may also originate from the api as administrative envelopes — explicitly documented per kind.
