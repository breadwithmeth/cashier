# PACKAGE.md — libs/api-libs

## Why it exists
Because `apps/api` (and the future `apps/workers`) must be able to swap persistence/cache/pubsub implementations without touching service code. This library exists to define **interfaces and default implementations** for these plugin surfaces so that storage is pluggable (the platform's rule P3) and so that workers and the API share repository shapes.

## Public interfaces
- `Repository<T>` — the codified E6 surface; one interface per aggregate (`EventRepository`, `StoreRepository`, `CameraRepository`, `AuditRepository`).
- `Cache` — typed key/value abstraction used for idempotency and WS cursors.
- `PubSub` — publish/subscribe abstraction used by `EventBus` for WS fan-out.
- `EventBus` — typed internal bus that the ingress and WS gateway use; backed by `PubSub`.
- `IdempotencyService` — wraps `Cache` with the ADR-0010 dedup protocol.
- `AuthProvider` — OAuth2 verifier abstraction; default implementation is supplied by `apps/api` after the real IdP is chosen at M11.
- Middleware adapters for Fastify (`auth`, `tenant`, `idempotency`, `logging`, `trace`) — these are the **only** Fastify-typed exports of this library.
- DTO builders that translate Prisma models to contract DTOs.

## Internal components
- Default repository implementations under `impl/prisma/` consume `libs/db`.
- Redis-backed `Cache` and `PubSub` under `impl/redis/`.
- BullMQ-bridged queue helpers under `impl/queue/` (used by the future `apps/workers`).
- Pure shared validators (zod schemas) usable by both repository implementations and route handlers.

## Responsibilities
- Be the **single** place repository/cache/pubsub shapes are defined.
- Make persistence swaps additive: register an alternate concrete impl behind a new registry key.
- Keep `Fastify` types confined to middleware adapters; export service-layer interfaces in plain TS.
- Enforce tenancy at the repository boundary (every method either takes a `Context` with `storeId` or refuses).

## Anti-patterns
- Exposing Prisma types across the interface boundary.
- Reading `process.env` inside this library (config is passed in construction; ADR-0014).
- Adding SQL to repository interfaces — interfaces never see SQL; implementations do.
- Storing `event_id` dedup set in PostgreSQL "just in case" — no, that doubles write pressure; Redis is the documented cache layer (ADR-0010).
- Returning mixed promise/callback signatures.

## Forbidden responsibilities
- Importing `apps/*`.
- Importing `libs/vision-libs`.
- Holding HTTP servers / WS gateways (those belong to `apps/api`).
- Knowing anything about detectors, trackers, or cameras beyond the names referenced in events.

## Future plugins
- `AuthProvider` impl: real IdP chosen at M11.
- `ReadReplicaRepository` impl: route reads to a replica config-keyed.
- `KafkaEventBus` impl: future fan-out for very high scale (deferred to ADR tied to ADR-0003 open questions).
