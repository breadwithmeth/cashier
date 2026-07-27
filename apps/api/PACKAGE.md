# PACKAGE.md — apps/api

## Why it exists
The API Core is the consumer-facing, queryable, persistence-owning core. It exists so that *every* read and write of canonical state happens through a typed, tenanted, audited path — and so the Vision Core can remain free of storage, auth, and presentation concerns. It is one of two independently-deployable cores ([`ARCHITECTURE.md` §3](../../ARCHITECTURE.md#3-the-two-independently-deployable-cores)).

## Public interfaces
External surfaces (all defined at the contract layer and elaborated in [`docs/api/`](../../docs/api/README.md)):
- **gRPC ingress** — `IngestService.Ingest(stream EventEnvelope) -> Ack` (mTLS only; the only writer to the events table).
- **REST surface** — `/v1/*` routes (see [`docs/api/`](../../docs/api/README.md)); OAuth2 + multiple middlewares.
- **WebSocket surface** — `/v1/ws`; subscription + resumption protocol.

Internal interfaces (consumed only inside this package):
- `IngestController` — receives envelopes, dedupes via `IdempotencyService`, persists via `EventRepository`, fans out via `EventBus`.
- `Service<T>` per aggregate (Stores, Cameras, Events, Audit, Actions) — pure business logic, no I/O beyond repository/cache/pubsub.
- `Repository<T>` and `Cache`, `PubSub`, `EventBus` — interfaces from `libs/api-libs`.

## Internal components
- `src/main.ts` — composition root: build config, register repository implementations, wire middlewares, start servers.
- `src/config/` — schema-validating loader; frozen after boot ([`ADR-0014`](../../DECISIONS.md#adr-0014--configuration-is-immutable-after-startup)).
- `src/http/`, `src/ws/`, `src/ingest/` — surface adapters; thin.
- `src/services/` — business logic with pure domain helpers from `src/domain/`.
- `src/repositories/` — concrete (Prisma) implementations of `libs/api-libs` interfaces; **only** writers of SQL.
- `src/auth/` — OAuth2 + RBAC; tenant resolution lives here.
- `src/plugins/` — registry for E6/E7 (Repository / BlobStore) so storage is swappable.
- `src/observability/` — pino, Prometheus, tracing, `/healthz`, `/readyz`.
- `prisma/` — schema and migrations.

## Responsibilities
- Persist events (append-only), project them to read models, fan them out via Redis, audit privileged actions, expose them to authenticated tenants.
- Enforce tenancy at every read.
- Maintain typed request/response shapes via `libs/contracts`.
- Stay self-sufficient when `apps/vision` is down (serves cached/historical data).

## Anti-patterns
- Returning Prisma-derived types from REST or WS handlers — always project to `libs/contracts`.
- Putting business logic in route handlers.
- Reading `process.env` outside `src/config/`.
- Skipping the middleware chain for a "quick" endpoint.
- Importing detection/tracks contract types directly (use only `TrackRef` truncated form inside event payloads).

## Forbidden responsibilities
- Touching cameras, frames, models, or any vision-pipeline concept.
- Importing `apps/vision`, `apps/web`, or `libs/vision-libs`.
- Issuing raw SQL outside repository implementations.
- Storing passwords (OAuth2 tokens only, never persisted as passwords).

## Future plugins
- E6 Repository — alternative impl (e.g., read-replica routing) selected by `api.repository`.
- E7 BlobStore — selected by `api.blobstore`.
- AuthProvider abstraction — alternative IdPs (planned once real IdP chosen at M11).
- Worker process reuse — `apps/workers` will share `libs/api-libs` and reuse the same service/repository layer for derived rollups.
