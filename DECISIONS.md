# DECISIONS.md — Architectural Decision Records (ADRs)

> **Purpose.** Every non-obvious architectural choice is recorded here as an ADR. An ADR exists so a future engineer can answer *"why did they do it this way and what would change to make us do it differently?"* Adherence to `CONTRIBUTING.md` requires new ADRs to be added whenever architecture deviates from what is documented elsewhere.

---

## ADR Format

Each ADR follows the Nygard template:

```
# ADR-NNNN: Title
- Status: proposed | accepted | deprecated | superseded by ADR-MMMM
- Date:    YYYY-MM-DD
- Context: (forces driving the decision)
- Decision: (the chosen option, stated plainly)
- Consequences: (positive, negative, neutral)
- Alternatives considered: (and why rejected)
- Open questions: (if any)
```

ADRs are immutable once `Accepted`, except to mark them `Deprecated` or `Superseded`. Corrections go in a new ADR.

---

## Index

| # | Title | Status |
|---|-------|--------|
| [ADR-0001](#adr-0001--separate-frontend-and-vision-cores-go-for-vision-typescript-for-apiweb) | Separate frontend and vision cores: Go for vision, TypeScript for API/web | Accepted |
| [ADR-0002](#adr-0002--contracts-as-the-only-shared-code) | Contracts as the only shared code | Accepted |
| [ADR-0003](#adr-0003--grpc-between-vision-and-api) | gRPC between vision and api | Accepted |
| [ADR-0004](#adr-0004--yolo-is-a-plugin-not-a-business-dependency) | YOLO is a plugin, not a business dependency | Accepted |
| [ADR-0005](#adr-0005--bytetrack-as-default-tracker-with-replacement-surface) | ByteTrack as default tracker with replacement surface | Accepted |
| [ADR-0006](#adr-0006--docker-compose-for-dev-kubernetes-for-prod) | Docker Compose for dev, Kubernetes for prod | Accepted |
| [ADR-0007](#adr-0007--postgresql-as-canonical-store-redis-as-cache-and-fanout) | PostgreSQL as canonical store, Redis as cache and fan-out | Accepted |
| [ADR-0008](#adr-0008--prisma-as-orm-for-the-api-core) | Prisma as ORM for the API core | Accepted |
| [ADR-0009](#adr-0009--no-facial-recognition-no-cross-session-reidentification) | No facial recognition, no cross-session re-identification | Accepted |
| [ADR-0010](#adr-0010--append-only-events-with-corrections-as-new-records) | Append-only events with corrections as new records | Accepted |
| [ADR-0011](#adr-0011--latency-budgets-2s-inline-100ms-ingest) | Latency budgets: 2s inline, 100ms ingest | Accepted |
| [ADR-0012](#adr-0012--bounded-buffer-pull-pipeline-with-explicit-drop-counters) | Bounded-buffer pull pipeline with explicit drop counters | Accepted |
| [ADR-0013](#adr-0013--structured-logs-everywhere--w3c-trace-context) | Structured logs everywhere + W3C Trace Context | Accepted |
| [ADR-0014](#adr-0014--configuration-is-immutable-after-startup) | Configuration is immutable after startup | Accepted |
| [ADR-0015](#adr-0015--plugin-registry-keyed-by-string-identifier) | Plugin registry keyed by string identifier | Accepted |

(More will be appended as the project evolves; see `CONTRIBUTING.md`.)

---

## ADR-0001 — Separate frontend and vision cores: Go for vision, TypeScript for API/web

- **Status:** Accepted (Date: 2026-07-27)

### Context
The platform has two distinct concerns: real-time CV pipelines with predictable latency under CPU/GPU pressure, and a business-API/dashboard layer with intensive schema and concurrency concerns. Forcing one language would impose either high friction on the CV side (Node GC pauses under inference) or friction on the business side (Go lacks mature ORMs and React ecosystem).

### Decision
- Vision pipeline is written in **Go**, suitable for deterministic latency, easier CGo bindings to FFmpeg and ONNX Runtime.
- API server and web client are written in **TypeScript**.

### Consequences
- (+) Each language in its strongest domain.
- (+) Vision core can be deployed on a beefy GPU node without Node.
- (-) Two language stacks to maintain.
- (-) Cross-language protocol overhead ⇒ see ADR-0002, ADR-0003.

### Alternatives considered
- All TypeScript (rejected: ONNX/FFmpeg/CGo ergonomics).
- All Go (rejected: React/Fastify/Prisma ecosystem).
- Rust for vision (rejected: steeper onboarding, no net benefit at v1).

### Open questions
None currently.

---

## ADR-0002 — Contracts as the only shared code

- **Status:** Accepted (Date: 2026-07-27)

### Context
Two languages must agree on data shapes. Any drift becomes a runtime defect.

### Decision
Only `libs/contracts` is shared. It contains **types and schemas only**, no logic. Code generation ensures byte-identical JSON in both languages.

### Consequences
- (+) Compile-time confidence that the two sides agree.
- (-) Discipline required to prevent drift.
- (-) `libs/contracts` becomes a stability bottleneck; additions are additive by policy.

### Alternatives considered
- Plain README describing shapes (rejected: too easy to drift).
- Code generation only on the Go side (rejected: TS hand-written mismatches likely).

### Open questions
None.

---

## ADR-0003 — gRPC between vision and api

- **Status:** Accepted (Date: 2026-07-27)

### Context
A high-rate event stream from vision to api; need bidirectional backpressure, schema enforcement, and good bindings in both Go and TS.

### Decision
Use **gRPC streaming** (`IngestService.Ingest(stream EventEnvelope)`) between the vision emitter and the API ingress.

### Consequences
- (+) Streaming backpressure is provided by gRPC flow control.
- (+) Schema is enforced via protobuf.
- (-) Adds runtime cost (protoc codegen, mTLS setup).
- (-) Browser clients cannot consume this directly (intentional; browsers go through WS via the API).

### Alternatives considered
- HTTP+JSON POST batch (rejected: cannot apply backpressure cleanly).
- Kafka between them (rejected: introduces a broker dependency and a stricter ops burden at v1; can be added later as a `vision.sink` plugin per ADR-0015).

### Open questions
Whether to introduce Kafka between vision and api at very high scale is deferred to a future ADR.

---

## ADR-0004 — YOLO is a plugin, not a business dependency

- **Status:** Accepted (Date: 2026-07-27)

### Context
This is one of the project's founding rules (P1). The deriver must reason about *tracks*, not *YOLO outputs*.

### Decision
The vision pipeline depends on a `Detector` interface (libs/contracts). `YOLO` (any version) is one plugin implementation of that interface, registered at startup by the `vision.detector` config key.

### Consequences
- (+) Future detectors (RT-DETR, CO-DET, custom) drop in.
- (+) Tests can use a `DummyDetector` for fast, deterministic CI.
- (-) Indirection cost: a tiny per-frame virtual call (negligible vs inference cost).

### Alternatives considered
- Hardcoded YOLO (rejected: makes replacement risky and untestable).

### Open questions
None.

---

## ADR-0005 — ByteTrack as default tracker with replacement surface

- **Status:** Accepted (Date: 2026-07-27)

### Context
Multi-object tracking is the second founding rule (P2). ByteTrack has good behavior on crowded retail scenes with partial occlusion.

### Decision
Default `vision.tracker = "bytetrack"`. The `Tracker` interface in `libs/contracts` remains the only thing business logic depends on.

### Consequences
- (+) StrongSORT, SORT, custom trackers drop in.
- (-) ByteTrack tuning parameters are owned by the plugin, not the platform.

### Alternatives considered
- Hardcoded ByteTrack (rejected: violates P2 and complicates tests).

### Open questions
Whether ByteTrack's second-pass association should be enabled by default per camera; decided under `docs/tracking/` defaults and frozen by an ADR if contested.

---

## ADR-0006 — Docker Compose for dev, Kubernetes for prod

- **Status:** Accepted (Date: 2026-07-27)

### Context
Operators need both a laptop-friendly single-node stack and a horizontally scalable prod stack.

### Decision
Single-source Docker definitions in `docker/`; `docker-compose` for dev; `deploy/` contains Kubernetes manifests for prod.

### Consequences
- (+) Same container images in both environments.
- (+) Lateral sidestep to Nomad/systemd in the future if needed.
- (-) Two manifest formats to maintain.

### Alternatives considered
- Helm-only (rejected: painful local dev).
- Bare `docker run` scripts (rejected: not declarative enough for ops).

### Open questions
Helm vs Kustomize for prod manifests — to be decided at M10 via a follow-up ADR.

---

## ADR-0007 — PostgreSQL as canonical store, Redis as cache and fan-out

- **Status:** Accepted (Date: 2026-07-27)

### Context
Need a durable, queryable canonical store and a low-latency pub/sub fan-out for WebSockets.

### Decision
PostgreSQL is the system of record. Redis is volatile cache, idempotency sets, and pub/sub channel for WebSocket event fan-out. Redis is never source of truth.

### Consequences
- (+) Data survives Redis failure.
- (-) Some duplication: events flow into PostgreSQL and Redis.

### Alternatives considered
- Single store only (rejected: WebSocket latency vs queryability conflict).
- Kafka for streaming (see ADR-0003 open questions).

### Open questions
Whether to add read-replicas in front of PG beyond a single primary; deferred to M9.

---

## ADR-0008 — Prisma as ORM for the API core

- **Status:** Accepted (Date: 2026-07-27)

### Context
Need a TS-first ORM with migrations, type-safe queries, and a single source of truth for schema.

### Decision
Prisma manages the PostgreSQL schema and is the only writer of application-level SQL in the API core.

### Consequences
- (+) Migrations are version-controlled and reviewable.
- (+) Schema lives in source control.
- (-) Prisma slabs must be encapsulated in repository implementations — never allowed to leak into route handlers.

### Alternatives considered
- Knex/TypeORM (rejected: weaker migration story).
- Raw SQL builders (rejected: type-safety loss).

### Open questions
Performance of Prisma for high-rate ingestion is to be measured at M2; fallback path: a small raw-SQL bypass module meeting the same `Repository` interface.

---

## ADR-0009 — No facial recognition, no cross-session re-identification

- **Status:** Accepted (Date: 2026-07-27)

### Context
Retail CV introduces surveillance concerns. Privacy is a hard architectural constraint, not a config switch.

### Decision
The platform detects *person bounding boxes* but does **not** perform facial recognition, and does **not** persistently re-identify individuals across sessions. Track IDs are scoped to a single ingestor session and discarded on restart.

### Consequences
- (+) Clear privacy stance, easier compliance posture.
- (-) Cannot support features that require persistent identity (e.g., "customer visited 3 times this week").

### Alternatives considered
- Optional opt-in re-id (rejected: opens an irreversible slippery slope; revisit only via an explicit superceding ADR — would require legal sign-off).

### Open questions
Whether to support opt-in, per-store aggregation that counts unique persons *within* a single session (allowed) vs across sessions (not allowed); this will be clarified in `docs/privacy/` (a to-be-added doc, not yet in the tree).

---

## ADR-0010 — Append-only events with corrections as new records

- **Status:** Accepted (Date: 2026-07-27)

### Context
Events may arrive out of order, duplicated, or need correction after arrival.

### Decision
The events table is **append-only**. Supersessions write a new envelope marked `Correction` referencing the original `event_id`. No row is ever deleted or mutated in place.

### Consequences
- (+) Audit trail is complete and replayable.
- (-) Queries must filter to "the latest envelope per `event_id`"; this is encapsulated in repository methods.

### Alternatives considered
- Soft update columns (rejected: obscures the audit story).

### Open questions
None.

---

## ADR-0011 — Latency budgets: 2s inline, 100ms ingest

- **Status:** Accepted (Date: 2026-07-27)

### Context
Operators expect near-real-time. Ingest must never block the pipeline irreversibly.

### Decision
- **Inline path** (photon → dashboard): ≤ 2 s p95.
- **Ingest path** (event received → durably stored): ≤ 100 ms p95.

### Consequences
- (+) Performance targets are measurable and tracked.
- (-) Aggressive targets force streaming and bounded buffers (ADR-0012).

### Alternatives considered
- No targets (rejected: drift toward "looks fine on laptop").

### Open questions
Tightening these budgets at M9 once baseline metrics exist.

---

## ADR-0012 — Bounded-buffer pull pipeline with explicit drop counters

- **Status:** Accepted (Date: 2026-07-27)

### Context
Unbounded pipelines hide latency and OOM silently.

### Decision
Every inter-stage channel is bounded. Downstream pulls from upstream. If a buffer is full, the producer drops the oldest with an incremented counter and emits a `PipelineDiagnostic` event.

### Consequences
- (+) Latency ceiling is known.
- (+) Loss is observable, never silent.

### Alternatives considered
- Unbounded queues (rejected).
- Drop newest (rejected: preserves older, still useful for cross-frame continuity but loses responsive info; default is drop oldest, configurable per stage).

### Open questions
None.

---

## ADR-0013 — Structured logs everywhere + W3C Trace Context

- **Status:** Accepted (Date: 2026-07-27)

### Context
Multi-process/multi-language system must be diagnosable.

### Decision
Logs are JSON-structured (`pino` on TS, `log/slog` on Go). Tracing uses W3C Trace Context, propagated through gRPC metadata and Fastify request context.

### Consequences
- (+) Logs are searchable, traces are joinable.
- (-) Local tooling burden: must standardize field names across languages (documented in `docs/monitoring/logging.md`).

### Alternatives considered
- OpenTelemetry-only (rejected: too heavy a dependency at v1).
- Plain text logs (rejected: harder to grep across services).

### Open questions
Whether to adopt OpenTelemetry Collector as a sidecar; deferred to M9.

---

## ADR-0014 — Configuration is immutable after startup

- **Status:** Accepted (Date: 2026-07-27)

### Context
Late binding from the environment is a source of subtle bugs.

### Decision
Each process reads configuration once at boot, validates it against a schema, then **freezes** it. Subsequent reads of `process.env` are forbidden after the freeze point.

### Consequences
- (+) Configuration is testable in unit tests.
- (+) Runtime behavior is reproducible.
- (-) Some config changes require a restart (acceptable).

### Alternatives considered
- Hot-reloading config (rejected at v1; revisit if operator UX demands it).

### Open questions
None.

---

## ADR-0015 — Plugin registry keyed by string identifier

- **Status:** Accepted (Date: 2026-07-27)

### Context
Both cores need extensibility without recompilation.

### Decision
Each plugin surface has a registry keyed by a string (`"onnx-yolo"`, `"bytetrack"`, etc.). Config selects by key; unknown keys fail fast at startup.

### Consequences
- (+) Drop-in plugins through config.
- (+) Test fixtures via key substitution (`"dummy"`).
- (-) Plugins must be importable by the binary; later dynamic loading is a future ADR.

### Alternatives considered
- Compile-time plugin selection (rejected: too rigid for tests).
- Dynamic loading (.so plugins) (deferred to a future ADR if needed for third-party plug-in distribution).

### Open questions
Whether registry keys should include a version (e.g., `"onnx-yolo@v1"`); deferred to M5 ADR.

---

## How to add an ADR

1. Increment the highest ADR number by 1.
2. Copy the template at the top of this file.
3. Add an entry to the index table.
4. Reference the ADR from any code or doc that depends on it.

ADRs are never deleted; supersession is via the `Superseded by` status.
