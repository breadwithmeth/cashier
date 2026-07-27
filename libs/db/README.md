# libs/db/ — Prisma Client Access for the API Core

> **Purpose.** Encapsulates the generated Prisma client, schema imports, and a thin typed accessor layer so that `apps/api` and `apps/workers` (future) never touch Prisma types outside of repository implementations in `apps/api/src/repositories/` (or, in the limit, alternative repos in `libs/api-libs`).

---

## Responsibilities

- Expose the Prisma client (singleton, env-configured DSN).
- Re-export the generated schema types so that repository implementations have a single canonical import.
- Provide a `tx()` helper for transactional boundaries with a forced dependency on the typed `Context` (trace-aware).
- Refuse to expose Prisma types to callers outside the repository boundary — encapsulation is the whole point of this library.

## Allowed dependencies

- `libs/contracts` (so domain types can be derived from Prisma types within this library).
- `libs/shared`.
- `@prisma/client`, the Prisma migration CLI (dev dependency).

## Forbidden dependencies

- Any `apps/*`.
- Any vision-side library (`libs/vision-libs`, etc).
- Raw SQL drivers bypassing Prisma.
- Storage abstractions other than the relational client (no `ioredis`, no object storage).

## Coding conventions

- The Prisma client is constructed once at module load *inside* a guarded factory, not eagerly at import time.
- The migrations folder lives in `apps/api/prisma/migrations/`; this package exposes the *client*, the schema lives with the API core for migration clarity.
- Migrations are forward-only per [`ADR-0010`](../DECISIONS.md#adr-0010--append-only-events-with-corrections-as-new-records) and [`STYLE_GUIDE.md` §5](../STYLE_GUIDE.md#5-database-conventions).
- All public exports have a typed interface paired to a repository hedge in `libs/api-libs`.

## Future extensions

- A read-replica routing accessor — the `Repository` impl can swap which client it uses; this library exposes both single and pooled forms.

## Examples

- A repository depends on `libs/db` to get the client and produces a `libs/contracts` typed result. Page handlers never see the Prisma `EventRow`; they see `EventEnvelope`.

## Architecture notes

This library is the *only* place Prisma generated code appears in the project's public surface. It is critical for ADR-0008 (`Prisma as ORM`) compliance: Prisma slabs never leak past repository implementations.
