# libs/api-libs/ — TypeScript-Side API Helpers

> **Purpose.** TypeScript-side helpers for the API core: interfaces that abstract persistence (`Repository`), cache (`Cache`), pub/sub (`PubSub`), an internal `EventBus`, typed middleware helpers, and DTO builders. Importable only by `apps/api` (and future `apps/workers`).

---

## Responsibilities

- Define the `Repository<T>`, `Cache`, `PubSub`, `EventBus`, and `BlobStore` interfaces — the **codified forms** of plugin surfaces E6/E7 from [`ARCHITECTURE.md` §16](../../ARCHITECTURE.md#16-extensibility-points-plugin-surfaces).
- Provide default implementations wired to PostgreSQL/Prisma and Redis that `apps/api` constructs at the composition root.
- Typed middleware helpers (auth resolution, tenant resolution, idempotency, request logging) that conform to Fastify's hook shape **without** importing Fastify types directly at the interface level — only the adapter layer does.
- DTO builders that translate Prisma models into the immutable shapes from `libs/contracts`.

## Allowed dependencies

- `libs/contracts`, `libs/shared`, `libs/db`.
- `fastify` (within the adapter subset only — see [`STYLE_GUIDE.md` §2](../../STYLE_GUIDE.md#2-typescript-conventions)).
- `ioredis`/`redis`, `bullmq` (worker-queue only) — used by default implementations and never exposed across the interface.
- `zod` for input validation in handlers.

## Forbidden dependencies

- Any vision-side package (`libs/vision-libs`).
- Any `apps/*`.
- Camera/frame/inference types from `libs/contracts/detection`, `libs/contracts/tracks` (those are vision-internal data; the API only deals with events and audit, not raw detections).
  - **Clarifying note:** the API *does* deal with `Track` indirectly within truncated event payloads only when the deriver places one there. Direct dependence on tracking types from the API side is still forbidden — use the truncated, contract-defined `TrackRef` shape instead.
- Raw SQL drivers (`pg`) directly — repository implementations always route via `libs/db`.

## Coding conventions

- Interfaces and implementations live in separate files (`*.interface.ts`, `*.prisma.ts`).
- DTOs are immutable; the `Repository` never returns the raw Prisma object to a caller.
- All middleware helpers degrade gracefully: a request missing auth context returns `401` with a structured error code from `libs/contracts/errors`.
- The library never reads `process.env` directly; it accepts config via a typed `Config` argument at construction time (ADR-0014 enforced at compile boundary).

## Future extensions

- A read-replica repository implementation selected via config.
- A Kafka-backed `EventSink` adapter (additive; alternative impl, not a new surface).
- Pluggable auth providers behind the `AuthProvider` interface.

## Examples

- New repository for an `InventorySnapshot` table:
  - Add `inventory-snapshot.interface.ts` in this library.
  - Add `inventory-snapshot.prisma.ts` default implementation.
  - `apps/api/src/repositories/` instantiates it from config.
  - Route modules see only the interface.

## Architecture notes

- This library is what makes `apps/api`'s storage **replaceable**. A repository impl swap never touches `apps/api` source.
- This separation also gives workers a precise, narrow library to import without picking up Fastify-only code.
