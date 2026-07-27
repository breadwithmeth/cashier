# API Documentation

> **Purpose.** Document the three external surfaces of `apps/api` (REST, WebSocket, gRPC ingress), the middleware chain, the error model, and the conventions for adding endpoints. The web client (`apps/web`) is the reference consumer.

## Responsibilities

- Document the **REST surface** versioning and routes (v1):
  - `GET  /v1/me` — current user and authorized stores
  - `GET  /v1/stores/:id/occupancy` — current occupancy for a store
  - `GET  /v1/stores/:id/events` — historical events, paginated, filterable by kind and time
  - `GET  /v1/stores/:id/cameras` — camera inventory
  - `POST /v1/stores/:id/actions` — privileged operator actions (audit recorded before response)
  - `GET  /v1/stores/:id/audit` — audit trail (admin only)
  - Additive only — adding a route is okay; renaming requires an ADR.
- Document the **WebSocket surface**:
  - Connection: `/v1/ws` after OAuth2 handshake (cookie or bearer)
  - Subscribe frame: `{"sub": "events", "store_id": "...", "kinds": [...], "from": "<cursor-or-null>"}`
  - Server stream frames: `{"event": EventEnvelope}` with `envelope_id`, `event_id`
  - Resumption: client stores the last `event_id` received; on reconnect sends a resumption cursor; server replays from Redis-cached tail, then continues live.
- Document the **gRPC ingress** `IngestService.Ingest(stream EventEnvelope)` (server-stream side; client is `apps/vision`):
  - Server persists, dedups by `event_id`, publishes to Redis fan-out.
  - AuthN: mTLS only; the connectivity between vision and api is established by the deployment ([`docs/deployment`](../deployment/README.md)).
- Document the **middleware chain** (every HTTP/WS request traverses them in order; no handler may bypass):
  1. Request ID + trace context propagation
  2. Structured logging
  3. OAuth2 token validation
  4. Tenant resolution (loads the user's authorized `store_id` set)
  5. Idempotency (for write endpoints)
  6. Body validation (zod)
  7. Handler
  8. (Write endpoints only) audit recording
- Document the **error model**:
  - Every error response uses a structured body: `{"error": {"code": "...", "message": "...", "trace_id": "..."}}`
  - Codes belong to `libs/contracts/errors`. They are additive; renaming/removing requires an ADR.
  - Status codes are conventional (401, 403, 404, 409, 422, 5xx).
- Document the **rate limits**:
  - Read endpoints: token bucket per user
  - WS connections: per-user cap (config)
  - gRPC ingress: per-stream; backpressure rather than rate limit at v1

## Interactions

- `apps/api/README.md` is the operational mirror; this is the contract narrative.
- `docs/events/` describes the contents of events surfaced here.
- `docs/deployment/` describes the external auth gateway.

## Future evolution

- API versioning policy: routes may add fields additively within a major version; breaking changes ship under `/v2/` with an ADR.
- Throttling upgrades: per-store caps, burst allowances — additive config in `configs/`.
- A control-plane gRPC service (`AdminService`) for live config reloads — explicitly deferred; current stance is "restart to change config" (ADR-0014).
- The future `apps/workers` will consume the same repository + EventBus; nothing in the API surface changes.

## Anti-patterns

- Returning Prisma types from a handler — always project to `libs/contracts`.
- Bypassing the middleware chain — even for "internal" debug endpoints, write them as routes that hop through it.
- Returning an HTTP error without a `trace_id`.
- Hardcoding error strings — codes come from `libs/contracts/errors`.
- Letting a query endpoint write (other than audit). REST writes happen only on `/v1/stores/:id/actions`.
