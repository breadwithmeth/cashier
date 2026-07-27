# Tenancy

> **Purpose.** Document how the platform partitions data and behavior by `store_id`. A multi-store fleet is the assumed production shape; single-store deployments are a degenerate case (one `store_id`).

## Responsibilities

- Every persisted entity owned by `apps/api` (events, camera rows, user-store assignments, audit) carries a non-null `store_id`.
- Every query path through `apps/api` enforces `store_id` at the repository layer; a request that lacks `store_id` is a bug and the repository must refuse it (return a structured error).
- A user is granted a set of `store_id`s by their authorization profile; the auth middleware resolves that set into the request context, and the service layer intersects queries with it.

## Interactions

- Schema lives in `apps/api/prisma/schema.prisma` (M2).
- Repository interfaces enforce tenancy; default implementations in `libs/api-libs` rely on the `Context` carrying `storeId`.
- The auth middleware (see `docs/api/middleware-chain.md`) is **the only** place a `store_id` set is established per request; services read it from `Context`, never from a request body.

## Future evolution

- Cross-store aggregation mode (an operator with multiple `store_id`s seeing a fleet view) is additive — a query that joins across `store_id` values the actor is allowed.
- Move toward a row-level-security backstop in PostgreSQL is a possible future ADR; today, application-level enforcement is the gate.
