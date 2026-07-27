# Storage Documentation

> **Purpose.** Codify the storage design: PostgreSQL as canonical store, Redis as cache/fan-out, and a pluggable blob store for clip/snapshot retention. Also codifies schema intent, retention policy, and migration rules.

## Responsibilities

- Document the **relational schema intent** for `apps/api`:
  - `stores` (one row per physical store)
  - `cameras` (per store; carries RTSP/RTMP URL refs, FPS)
  - `users`, `user_store_assignments`, `audit_log`
  - `events` (append-only — `event_id`, `envelope_id`, `kind`, `payload JSONB`, `occurred_at TIMESTAMPTZ`, `store_id`, `camera_id`, `session_id`, `schema_version`, `trace_id`)
  - `event_corrections` (referencing `event_id`), projections to `event_latest` (materialized view or generated)
  - Rollup snapshots: `store_occupancy_15m`, `queue_occupancy_15m` — populated by `apps/workers` later (additive)
- Document the **Redis use**:
  - `SET cashier:idempotency:<event_id>` with TTL — idempotency set (ADR-0010)
  - `PUB/SUB cashier:events:<store_id>` — fan-out to WS subscribers
  - `HASH cashier:conn:<client_id>` — WS cursor for resumption after reconnect
- Document the **BlobStore** surface (E7): used only when clip/snapshot retention is enabled per store; default `"fs"`, additive `"s3"`. Disabled by default per ADR-0009.
- Document the **migration policy** ([`STYLE_GUIDE.md` §5](../../STYLE_GUIDE.md#5-database-conventions)):
  - Forward-only.
  - Reviewed in PRs.
  - Never auto-run in prod.
  - Down-migration **forbidden** post-1.0.
- Document the **retention policy** (intent, refined by ops ADRs):
  - Events: indefinite for v1; archived batch job expected in M11+.
  - Audit: indefinite.
  - Clips/snapshots (when enabled): a configured store-level window, default 24h.

## Interactions

- `docs/api/` consumes repositories built on this design.
- `docs/events/` describes what flows into the events table.
- `docs/architecture/tenancy.md` describes how rows are partitioned by `store_id`.

## Future evolution

- Read-replica support — additive `Repository` implementation, M9+.
- Database-level row-level-security — possible future ADR.
- Streaming archival to object storage — biggest storage evolution to plan for, deferred to M11+.

## Anti-patterns

- Storing raw frames in PostgreSQL or Redis. Use the blob store for that (and only when retention is enabled).
- Hand-written SQL bypassing the repository boundary.
- Implicit `SELECT *` (always project explicit columns).
- Trusting Redis as source of truth for events.
