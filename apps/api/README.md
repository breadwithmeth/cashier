# apps/api/ — API Core (TypeScript / Fastify / Prisma / PostgreSQL / Redis)

> **Purpose.** The API Core owns the reading side (REST + WebSocket), the writing side (gRPC event ingress), persistence (PostgreSQL via Prisma + Redis cache/fan-out), authentication, tenancy, audit, and notifications. It is one of the two independently-deployable cores (see [`ARCHITECTURE.md` §3](../../ARCHITECTURE.md#3-the-two-independently-deployable-cores)). It must compile against a stub gRPC server whose messages come only from `libs/contracts`.

---

## Responsibilities

- Implement a typed REST surface for stores, cameras, events, dashboards, and operator actions.
- Implement a WebSocket surface that streams events to authenticated subscribers via Redis pub/sub fan-out.
- Implement the gRPC `IngestService.Ingest(stream EventEnvelope)` server: validate, dedupe on `event_id`, persist appends.
- Manage PostgreSQL schema and migrations via Prisma.
- Enforce RBAC, multi-tenancy (`store_id` on every read), and audit logging.
- Forward events to Redis for WS fan-out and to a worker queue for heavier derived analytics.

## Folder layout (intent)

```
apps/api/
├── src/
│   ├── main.ts                  # composition root; bootstrap
│   ├── config/                  # config loading + validation (zod); frozen after boot
│   ├── ingest/                  # gRPC IngestService server
│   ├── http/                    # Fastify server, route modules (thin adapters)
│   ├── ws/                      # WebSocket gateway; Redis fan-out subscriber
│   ├── services/                # business logic; service modules
│   ├── repositories/            # repository implementations over Prisma
│   ├── auth/                    # OAuth2 + RBAC middleware
│   ├── domain/                  # pure domain logic shared by services
│   ├── plugins/                 # registry for E6/E7 (Repository/BlobStore)
│   └── observability/           # logging (pino), metrics, tracing, health routes
├── prisma/
│   ├── schema.prisma            # canonical schema (forward-only migrations)
│   └── migrations/
├── README.md
└── PACKAGE.md                   # API PACKAGE documentation (per docs/architecture/package-docs-schema.md)
```

## Allowed dependencies

- `libs/contracts`, `libs/api-libs`, `libs/db`, `libs/shared`.
- Fastify, Prisma, pino, Vitest, zod, and the libraries permitted in [`STYLE_GUIDE.md` §2](../../STYLE_GUIDE.md#2-typescript-conventions).

## Forbidden dependencies

- **`apps/vision`, `apps/web`.**
- **`libs/vision-libs`** and any Go-CGo artifact.
- Direct SQL drivers bypassing Prisma (e.g., raw `pg`). All SQL goes through repository implementations in `apps/api/src/repositories/` or `libs/api-libs`.
- Camera/frame/inference code of any kind.
- Hard-coded model labels or detection-class name lists outside the YOLO plugin (which lives elsewhere entirely).

## Coding conventions

- Route modules are thin adapters; all decisions belong in `services/`.
- Every request passes through the documented middleware chain (see [`docs/api/middleware-chain.md`](../../docs/api/middleware-chain.md)) — **never** bypass it.
- Every handler resolves the tenant (`store_id`) from the auth context; a query lacking `store_id` is a bug.
- All SQL is forward-migration-only (per [`ADR-0010`](../../DECISIONS.md#adr-0010--append-only-events-with-corrections-as-new-records)).
- Configuration is loaded once via `src/config/` and frozen ([`ADR-0014`](../../DECISIONS.md#adr-0014--configuration-is-immutable-after-startup)).
- Structured logging via pino with the field names in [`STYLE_GUIDE.md` §6](../../STYLE_GUIDE.md#6-logging--telemetry-conventions).
- All exported service/repository methods accept a typed `ctx` (Node `AsyncLocalStorage`-based) carrying `traceId`, `storeId`, `actorId`.

## Future extensions

- Worker process for batch derived analytics (described in [`ARCHITECTURE.md` §2](../../ARCHITECTURE.md#2-process-architecture)) would live as a separate process `apps/workers` — separate folder, same code base.
- Pluggable auth providers behind the existing `AuthProvider` interface.
- Read-replica support added as a new `Repository` implementation selected by config.

## Examples

- A new dashboard endpoint (`GET /v1/stores/:id/occupancy`) lives as: route module → service → repository → contracts. The route never sees a Prisma type.
- A new event kind addition is **additive**: register `EventKind` in `libs/contracts`, add a payload type, write a migration only if a derived counter table is needed; no ADR unless a field is removed.

## Architecture notes

- The gRPC ingress is the **only** writer to the events table.
- REST endpoints are read-only except privileged operator actions (which emit audit records).
- WebSocket clients authenticate once then receive only events for the `store_id` they are authorized to see.
- The API must remain independently deployable; a deployment that omits `apps/vision` should still boot and serve cached data plus operator endpoints.
