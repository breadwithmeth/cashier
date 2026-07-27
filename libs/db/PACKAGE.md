# PACKAGE.md — libs/db

## Why it exists
The Prisma client is a generated artifact that, if scattered across `apps/api/src/`, becomes impossible to keep coherent. This library is the canonical, narrow gateway that lets repository implementations access the typed Prisma client without bleeding through any other layer. See [`ADR-0008`](../DECISIONS.md#adr-0008--prisma-as-orm-for-the-api-core).

## Public interfaces
- A singleton `PrismaClient` accessor constructed from a typed `Config` (DSN, pool size, timeouts).
- A `tx<T>(fn: (tx: TxClient) => Promise<T>): Promise<T>` helper for explicit transactional boundaries.
- Re-exports of generated Prisma schema types used **only** by repository implementations in `libs/api-libs` and `apps/api/src/repositories/`.
- A `healthCheck()` used by `apps/api/src/observability` to populate `/readyz`.

## Internal components
- A factory guarded by a module-local lock so the client is constructed exactly once.
- A tracing-aware `Prisma.middleware`-style wrap that injects `trace_id` and `store_id` into the slow-query span attributes (without leaking core logic).
- A pool/replica accessor planned for M9.

## Responsibilities
- Be the only window for SQL access in the API core.
- Expose typed, traced, transaction-aware access.
- Never let Prisma-generated types leak past the repository boundary (the *leak* point is enforced by linters and reviews, not by the Prisma API itself).

## Anti-patterns
- Calling Prisma from `apps/api/src/http/` (route handlers) — routes only see `libs/contracts` types via repositories.
- Re-using the client for queue or cache work — that is `libs/api-libs`'s `Cache` and `PubSub`, not this package.
- Mutating the schema inside this library — the schema (and migrations) live in `apps/api/prisma/`.

## Forbidden responsibilities
- Importing `apps/*`.
- Importing `libs/vision-libs`.
- Holding raw SQL drivers or alternative ORMs side-by-side.
- Performing tenancy enforcement — that is repository interfaces in `libs/api-libs`; this layer is plumbing only.

## Future plugins
- A read-replica routing variant of the client accessor selectable by config — additive, mirrors E6 surface work.
