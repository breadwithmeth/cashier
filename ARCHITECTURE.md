# ARCHITECTURE.md — Complete Architecture

> **Raison d'être.** This document is the authoritative description of how the Cashier-AI platform is structured and how its parts interact. Every implementation decision in every future session must trace back to a statement here or to an ADR in `DECISIONS.md`. If a future requirement cannot be traced here, it is a change to the architecture and must be handled via a new ADR first.

---

## Table of Contents

1. [Conceptual Model](#1-conceptual-model)
2. [Process Architecture](#2-process-architecture)
3. [The Two Independently-Deployable Cores](#3-the-two-independently-deployable-cores)
4. [Package Dependency Rule](#4-package-dependency-rule)
5. [Data Flow (End-to-End)](#5-data-flow-end-to-end)
6. [The Contracts Layer](#6-the-contracts-layer)
7. [Vision Engine Internals](#7-vision-engine-internals)
8. [API Internals](#8-api-internals)
9. [Event Model](#9-event-model)
10. [Storage Model](#10-storage-model)
11. [Cross-Cutting Concerns](#11-cross-cutting-concerns)
12. [Security Model](#12-security-model)
13. [Observability Model](#13-observability-model)
14. [Deployment Topologies](#14-deployment-topologies)
15. [Failure, Restart, and Consistency](#15-failure-restart-and-consistency)
16. [Extensibility Points (Plugin Surfaces)](#16-extensibility-points-plugin-surfaces)
17. [Invariants the System Must Always Satisfy](#17-invariants-the-system-must-always-satisfy)
18. [Glossary](#18-glossary)

---

## 1. Conceptual Model

The platform is best understood as **four planes** that communicate through **two typed channels**.

```
                            PLANE                          CHANGES BY
┌────────────────────────────────────────────────────────────────────────┐
│  1. INGESTION     cameras → retail vision engine (decode/detect/track) │   apps/vision
│  2. INTERPRETATION tracks → retail events (entry/exit/queue/shelf)      │   apps/vision
│  3. PERSISTENCE   events → postgres + object storage + cache           │   apps/api
│  4. PRESENTATION  events + cursors → websocket/rest → react client     │   apps/api + apps/web
└────────────────────────────────────────────────────────────────────────┘

         CHANNEL 1: gRPC typed events       (vision  ─▶ api)
         CHANNEL 2: REST/WS typed queries    (client  ─▶ api)
```

- **Plane 1 + 2** live in `apps/vision` (Go). They never touch a database or a client.
- **Plane 3 + 4** live in `apps/api` (TypeScript). They never touch a camera or a model.
- The **only** shared knowledge between the two cores is the contents of `libs/contracts`.

Every other rule in this document is a consequence of this separation. Read further sections as elaborations, not exceptions.

---

## 2. Process Architecture

At steady state, the platform runs **five long-lived process types**, each independently deployable and independently restartable:

| Process | Language | Responsibility | Persistence | Statefulness |
|---------|----------|----------------|-------------|--------------|
| **vision-ingestor** | Go | Per-camera pipeline: decode → detect → track → event-derive → emit | none (stateless except per-track memory) | stateful within a session, reboot-safe via checkpoint cursors |
| **vision-aggregator** *(optional, >1 ingestor)* | Go | Fans events from N ingestors into single ordered gRPC stream to api | none | stateless |
| **api** | TS/Fastify | Accept events over gRPC, persist, serve REST/WS, drive notifications | PostgreSQL, Redis | stateless horizontally; Redis holds live cursors |
| **web** | TS/React | Operator dashboard and store console | none | stateless SPA |
| **workers** *(optional, derived analytics)* | TS | Background jobs: queue dwell-time rollups, report generation | PostgreSQL, Redis | stateless, queue-driven |

Any process may have **N replicas**. State that must survive a restart lives in PostgreSQL or Redis, never in process memory. The single exception is **active track memory** inside `vision-ingestor`, which is purely transient and rebuilt from the next frames after a restart — see [§15](#15-failure-restart-and-consistency).

---

## 3. The Two Independently-Deployable Cores

### 3.1 Vision Core (`apps/vision`)

- **Owns:** cameras, decode, inference, tracking, event derivation, gRPC emission.
- **Does not own:** databases, HTTP/S servers, client auth, dashboards, billing, users.
- **Lifecycle:** can be restarted freely. Track memory is lost but recovers within seconds.
- **Scaling:** one process *per camera set* (a "camera group"). Scale by running more instances. A `vision-aggregator` merges streams when the API expects a single upstream.

### 3.2 API Core (`apps/api`)

- **Owns:** typed REST surface, WebSocket surface, event ingestion endpoint, persistence, RBAC, notifications dispatch, audit log.
- **Does not own:** cameras, frames, models, tracking, anything pixel-related.
- **Lifecycle:** stateless; any replica can serve any request. Restart is non-destructive.
- **Scaling:** horizontal behind a load balancer. WebSocket subscriptions are pinned to a node via sticky session or a Redis-backed pub/sub fan-out.

### 3.3 The hard rule

> **The API Core and the Vision Core share code only through `libs/contracts`.**
>
> The API Core must compile when given a fake gRPC server whose messages match `libs/contracts`.
> The Vision Core must compile when given a fake PostgreSQL whose schema matches `libs/contracts`.
>
> Any PR that violates this is rejected.

---

## 4. Package Dependency Rule

Dependency direction is **strictly downward and toward contracts**.

```
                     libs/contracts
                  (types, schemas, IDs)
                         ▲
            ┌────────────┼────────────┐
            │            │            │
        apps/vision   apps/api    apps/web
            │            │
        libs/vision-libs   libs/api-libs        libs/shared
```

Concretely:

- `apps/vision` may import `libs/contracts`, `libs/vision-libs`, `libs/shared`. It **must not** import `apps/api`, `apps/web`, or `libs/api-libs`.
- `apps/api` may import `libs/contracts`, `libs/api-libs`, `libs/shared`, `libs/db`. It **must not** import `apps/vision`, `apps/web`, or `libs/vision-libs`.
- `apps/web` may import `libs/contracts` and its own internal modules. It **must not** import `apps/*` or anything that touches Node built-ins.
- `libs/contracts` imports **nothing** from `apps/*` or `libs/*` (zero reverse deps). It is the root of the dependency graph.

A Mermaid rendering of this rule lives in `docs/architecture/package-dependency-graph.md`.

A package lint will eventually be enforced via a dependency-cruiser or equivalent configuration in `configs/`. See `ROADMAP.md` for the milestone.

---

## 5. Data Flow (End-to-End)

The full path of one retail event, from photon to dashboard:

```
  CAMERA (RTSP/RTMP)
        │
        ▼
[vision-ingestor]  ── 1. Pull stream (FFmpeg)
        │
        ▼
        2. Decode to ndarray frames (HxWx3, BGR or RGB per contract)
        │
        ▼
        3. Detector plugin (ONNX/YOLO) ─▶ list<RawDetection{bbox,class,score}>
        │                                (interface: libs/contracts/Detector)
        ▼
        4. Tracker plugin (ByteTrack) ─▶ list<Track{id, bbox, class, age, health}>
        │                                (interface: libs/contracts/Tracker)
        ▼
        5. EventDeriver (pure functions over tracks) ─▶ list<RetailEvent>
        │                                              (interface: libs/contracts/EventDeriver)
        ▼
        6. gRPC emitter ─▶ api:IngestService.Ingest(stream<RetailEvent>)
        │
        ▼
[apps/api]  ── 7. Validate + idempotency (event_id dedup via Redis)
        │
        ▼
        8. Persist to PostgreSQL (events table, append-only)
        │
        ├─▶ 8a. Update derived counters (snapshot tables)
        ├─▶ 8b. Publish to Redis channel for fan-out
        └─▶ 8c. Enqueue background worker messages if heavy
        │
        ▼
        9. WebSocket subscription fan-out ─▶ authorized operator sessions
        │
        ▼
[apps/web]  ── 10. React component renders the live event
```

**Two latency budgets** that any future change must respect:

- **Inline (camera → dashboard):** target ≤ 2 seconds p95 for event visibility on the operator console.
- **Persistence (event received → durably stored):** target ≤ 100 ms p95 per event on the ingestion path.

Numbers above are *targets*; the ADR that freezes them is `DECISIONS.md` ADR-0011.

---

## 6. The Contracts Layer

`libs/contracts` is the **only** place where the two language worlds agree. It is deliberately tiny and stable.

### 6.1 What lives there

| Submodule | Purpose | License-to-change |
|-----------|---------|-------------------|
| `events/` | `RetailEvent`, `EventKind`, `EventEnvelope` (the unit passed over gRPC) | Frozen. New event kinds are *additive*. Field removal requires an ADR. |
| `geometry/` | `BBox`, `Point`, `FrameSize` | Frozen. |
| `tracks/` | `Track`, `TrackId`, `TrackState` | Frozen. |
| `detection/` | `RawDetection`, `DetectionClass`, `Score` | Frozen. |
| `rpc/` | gRPC service + message definitions (`.proto` + generated TS) | Additive. Breaking change requires ADR. |
| `ids/` | Typed ID newtypes (`CameraId`, `StoreId`, `SessionId`, `EventId`) | Frozen. |
| `errors/` | Canonical error codes shared across the wire | Additive. |
| `versioning/` | Schema version constants and migrations rules | Frozen shape; bumpable content. |

### 6.2 Cross-language guarantee

The Go side and the TypeScript side must produce **byte-identical JSON** for any type defined in `libs/contracts`. This is verified by contract tests in `tests/contract/`. Any type that cannot satisfy this rule must not enter `libs/contracts`.

### 6.3 What must never live there

- Business logic (no derivations, no DB queries, no inference).
- Frameworks (no Fastify plugins, no Go HTTP middlewares).
- Anything that imports an `apps/*` package.
- Anything model-specific (no YOLO label lists — those live in the detector plugin).

---

## 7. Vision Engine Internals

Detailed in `docs/pipeline/` and `apps/vision/README.md`. Summary:

```
┌────────────────── apps/vision ──────────────────┐
│                                                │
│  CameraSource ──▶ Decoder ──▶ DetectorPlugin   │
│       (FFmpeg)                 (ONNX/YOLO)      │
│          │                       │             │
│          ▼                       ▼             │
│      FrameQueue ◀── backpressure ─ TrackerPlugin│
│      (bounded)                 (ByteTrack)      │
│          │                       │             │
│          └───────────┬───────────┘             │
│                       ▼                         │
│                  EventDeriver                   │
│                       │                         │
│                       ▼                         │
│                  gRPC Emitter                   │
│                       │                         │
└───────────────────────┼─────────────────────────┘
                        ▼  (libs/contracts/rpc)
                   apps/api IngestService
```

Key invariants:

- The pipeline is a **bounded-buffer pull model**: downstream stages backpressure upstream; frames are dropped with counters, never silently stashed.
- Plugins are loaded through a **registry** keyed by a string. The default config wires `"detector: onnx-yolo"` and `"tracker: bytetrack"`. Alternative implementations (`"detector: dummy"`, `"tracker: sort"`) are selectable without recompilation.
- The deriver layer is **pure Go functions** over `[]Track`. No I/O. This makes it trivially testable.

---

## 8. API Internals

Detailed in `apps/api/README.md` and `docs/api/`. Summary:

```
┌──────────────────── apps/api ────────────────────┐
│                                                  │
│  [gRPC ingress]   [REST surface]   [WS surface]  │
│       │               │                │         │
│       ▼               ▼                ▼         │
│   IngestService   HttpRoutes     WsGateway        │
│       │               │                │         │
│       └───────────────┼────────────────┘         │
│                       ▼                          │
│                   EventBus (internal)             │
│                       │                          │
│        ┌──────────────┼───────────────┐           │
│        ▼              ▼               ▼          │
│   PersistenceSvc  NotificationSvc  WorkerQueue    │
│   (Prisma/PG)     (Redis pubsub)    (BullMQ)     │
└──────────────────────────────────────────────────┘
```

Key invariants:

- Every request goes through a **chain of typed middlewares** (auth, tenant resolution, idempotency, logging, tracing). The chain format is defined in `apps/api/README.md` and never bypassed.
- The REST surface is a **thin adapter**: business decisions live in service modules, never in route handlers.
- The gRPC ingress is the only writer to the events table; REST and WS are read-only plus operator-side action endpoints.

---

## 9. Event Model

### 9.1 The unit

Everything that crosses the gRPC channel and everything stored is an **`EventEnvelope`** (defined in `libs/contracts/events`). Skeleton of intent (not implementation):

```
EventEnvelope {
  envelope_id: GUID              // unique per envelope, idempotency key
  event_id:    GUID              // logical event, deduplicated on this
  occurred_at: UTC timestamp with monotonic guard per camera
  schema_version: uint           // from libs/contracts/versioning
  camera_id:  CameraId
  store_id:   StoreId
  session_id: SessionId          // restart epoch of the ingestor
  kind:       EventKind          // additive enum
  payload:    oneof payloads     // per-kind, schema-validated
  trace_parent: optional         // W3C trace context
}
```

### 9.2 Event kinds (v1)

Entry, Exit, QueueFormed, QueueResolved, ShelfInteraction, CartPlaced, CartRemoved, CheckoutAssist, StoreSummaryTick, Heartbeat, PipelineDiagnostic. Adding a kind is **additive**; see `docs/events/` for the lifecycle of an event kind.

### 9.3 Idempotency

- The API deduplicates on `event_id` using a Redis SET with a TTL aligned to a configurable retention window.
- Persistence is **append-only**. Updates to events happen by writing a *new* envelope marked as a `Correction`.
- No event is ever **deleted**; supersession is expressed, not physical.

---

## 10. Storage Model

| Data | Engine | Owner | Replaceable? |
|------|--------|-------|--------------|
| Canonical events, stores, cameras, users, audit | PostgreSQL via Prisma | `apps/api` | Yes — behind `Repository` interfaces in `libs/api-libs` |
| Live websocket cursors, rate limits, pub/sub fan-out, idempotency sets | Redis | `apps/api` | Yes — behind `Cache`/`PubSub` interfaces in `libs/api-libs` |
| Frame snapshots / clips (optional retention) | Object storage (pluggable) | `apps/vision` writes; `apps/api` reads | Yes — behind `BlobStore` interface in `libs/contracts/storage` |
| Model weights, labels | Read-only mounted volume | `apps/vision` | No — these are inputs, not state |

See `docs/storage/` for the full schema intent and migration policy.

### 10.1 Migration policy

- Prisma migrations are the source of truth for relational schema.
- Migrations are **forward-only**. A down-migration is allowed only in pre-1.0 development; thereafter, "rollback" means "deploy a forward migration that reverses the previous behavior."
- Every migration maps to an entry in `DECISIONS.md` only if it changes a contract; pure index/optimization migrations do not require ADRs.

---

## 11. Cross-Cutting Concerns

| Concern | Mechanism | Where defined |
|---------|-----------|---------------|
| Configuration | Hierarchical: defaults → env → file → CLI flag, resolved at startup, **immutable after** | `docs/deployment/configuration.md`, `configs/` |
| Secrets | Process env only. No secrets in config files; no secrets in containers, only reference paths. | `docs/deployment/secrets.md` |
| Logging | Structured JSON logs (Go `slog`, TS `pino`), one stream per process, level via env | `docs/monitoring/logging.md` |
| Metrics | Prometheus exposition per process, scraped by an external Prometheus | `docs/monitoring/metrics.md` |
| Tracing | W3C Trace Context end to end; gRPC carries it; Fastify propagates it | `docs/monitoring/tracing.md` |
| Health | `/healthz` (liveness) and `/readyz` (readiness) per process | `docs/monitoring/health.md` |
| Tenancy | Multi-store; every row scoped by `store_id`; queries must include it | `docs/architecture/tenancy.md` |
| Time | UTC everywhere; monotonic clock inside a process; never trust wall clock for ordering across processes | `STYLE_GUIDE.md` |

---

## 12. Security Model

### 12.1 Trust boundaries

```
[Camera]──untrusted──▶[vision]──(mTLS gRPC)──▶[api]──(TLS+OAuth2)──▶[client]
                          │
                          └─▶ [(optional) object storage, mTLS]
```

- Cameras are **untrusted sources**. Their streams are never executed; only decoded.
- `vision ↔ api` is **mTLS** with certificates rotated by the deployment layer.
- `client ↔ api` uses **OAuth2 bearer tokens** issued by an external IdP (env-configured). The API never stores passwords.
- The web client never has direct access to vision gRPC; it only ever sees sanitized events.

### 12.2 Privacy hard lines

1. **No facial recognition.** Detection produces person *bounding boxes*, never identity.
2. **No persistent re-identification across sessions.** Track IDs are scoped to a single ingestor session and discarded on restart.
3. **No raw frame leaves `apps/vision` in steady state.** The optional clip/snapshot retention feature must be explicitly enabled per store and is configurable in duration.
4. **Operator actions are audited.** Every privileged endpoint writes an audit record to PostgreSQL before returning.

These are not preferences; violating any of them requires a public ADR in `DECISIONS.md` with rationale.

---

## 13. Observability Model

Three classes level-by-level:

1. **Health** — liveness and readiness, binary / healthz.
2. **Metrics** — counters for events in, events out, frame drops, detections, inference latency p50/p95/p99, tracker redis associations, ws subscribers, queue depth, db pool.
3. **Traces** — per-event trace spanning `vision → gRPC → api ingress → persist → ws fan-out`.

Distributed tracing between Go and TS relies on W3C `traceparent` propagation. The full matrix is in `docs/monitoring/`.

---

## 14. Deployment Topologies

### 14.1 Single-node (dev / small store)

```
┌──────── docker-compose host ────────┐
│  postgres · redis · apps/api       │
│  apps/vision · apps/web            │
│  prometheus · grafana (optional)   │
└────────────────────────────────────┘
```

### 14.2 Multi-node (production, horizontal)

```
[cameras]
    │
    ▼
[vision-ingestor × N]   ──(per camera group)
    │   gRPC (+ aggregator)
    ▼
[api × M]  ──▶  [postgres primary + replicas]
    │             [redis cluster]
    │
    ▼
[web × static]  ──▶  [operator browsers]
```

The API can run with one replica and scale to dozens; the vision engine scales by adding more ingestors. Everything is specified in `deploy/` for the chosen orchestrator.

### 14.3 Recommended orchestrator

`DECISIONS.md` ADR-0006 freezes the choice (Docker Compose for dev, Kubernetes for prod). Alternatives (`nomad`, `systemd`) are *explicitly* listed as future-evolution with the conditions under which they would be adopted.

---

## 15. Failure, Restart, and Consistency

- **Vision restart.** The ingestor drops active tracks. New `session_id` is emitted. Downstream events include a `Heartbeat(session_start)` envelope. The API marks the prior session as `session_ended=abrupt` after a no-heartbeat timeout.
- **API restart.** WebSocket clients reconnect; idempotency dedup keys in Redis protect against duplicate envelopes delivered after a restart. The Redis TTL is a safety net, not the primary dedup — `event_id` is.
- **gRPC stream drop.** The emitter buffers up to a bounded backlog and replays on reconnect. If the backlog overflows, it drops oldest with a counter; the API will detect gaps via `session_id` + monotonic `occurred_at` and emit a `PipelineDiagnostic { kind: gap_detected }`.
- **PostgreSQL failure.** The API returns 503 on writes; ingestion backpressures upstream via gRPC `UNAVAILABLE`. Read traffic fails over to replicas if configured.
- **Redis failure.** WebSocket fan-out pauses; ingestion continues to PostgreSQL (idempotency may degrade within the failure window; corrected on Redis recovery via a reconciliation job).

No component is permitted to **lose data silently**. All loss is converted to a `PipelineDiagnostic` event with a counter.

---

## 16. Extensibility Points (Plugin Surfaces)

The platform explicitly defines **seven plugin surfaces**. Each is an interface in or referenced by `libs/contracts`, has a registry in the relevant core, and is documented in `docs/architecture/plugin-surfaces.md`.

| # | Surface | Default impl | Config key | Documented in |
|---|---------|--------------|-----------|---------------|
| E1 | Detector | ONNX/YOLO | `vision.detector` | `docs/ai/` |
| E2 | Tracker | ByteTrack | `vision.tracker` | `docs/tracking/` |
| E3 | EventDeriver | retail rule set | `vision.deriver` | `docs/events/` |
| E4 | Decoder | FFmpeg | `vision.decoder` | `docs/pipeline/` |
| E5 | EventSink | gRPC to api | `vision.sink` | `docs/pipeline/` |
| E6 | Repository (relational) | Prisma/PostgreSQL | `api.repository` | `docs/storage/` |
| E7 | BlobStore | filesystem/S3 | `api.blobstore` | `docs/storage/` |

Adding a plugin is an additive change (new registry entry + new default config value). **Removing** a plugin surface, or changing its signature, requires a public ADR.

---

## 17. Invariants the System Must Always Satisfy

These invariants are checkable by tests in `tests/`. A future implementation that breaks any of them is by definition a regression.

1. The API folder compiles against a stub gRPC server implementing only `libs/contracts/rpc`.
2. The Vision folder compiles against a stub persistence returning only `libs/contracts` shapes.
3. `libs/contracts` has no dependency on any `apps/*` or other `libs/*` package.
4. No `apps/web` import path resolves to Node-only built-in modules.
5. Every persisted event has a stable `event_id`, a non-null `occurred_at`, a `schema_version`, and a valid `store_id` referencing a known store.
6. No raw frame (pixel buffer) is serialized into a gRPC message in steady state.
7. Configuration is read once at startup; subsequent reads to the live environment are forbidden after the "config frozen" point.
8. Every long-lived process exposes `/healthz` and `/readyz` and is observable by `docker/` and `deploy/` tooling.

---

## 18. Glossary

| Term | Meaning |
|------|---------|
| **Plane** | One of ingestion / interpretation / persistence / presentation. |
| **Core** | Either the vision core (`apps/vision`) or the API core (`apps/api`). |
| **Envelope** | The unit broadcast over gRPC and persisted; see §9.1. |
| **Session** | A restart epoch of a `vision-ingestor`; identified by `SessionId`. |
| **Track** | A short-lived identity assigned to a moving object during a session. |
| **Retail event** | A business-meaningful fact derived from tracks (entry, exit, queue, etc.). |
| **Plugin surface** | One of the seven replaceable interfaces in §16. |
| **Contract** | Any symbol defined in `libs/contracts`. |
| **Append-only** | A table that is only inserted into; corrections are new records. |

---

**End of ARCHITECTURE.md.** For incremental decisions, see `DECISIONS.md`. For implementation order, see `ROADMAP.md`.
