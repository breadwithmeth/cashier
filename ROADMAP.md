# ROADMAP.md — Implementation Roadmap

> **Purpose.** This file transforms the architecture into an ordered, milestone-driven plan. Each milestone is **small enough to ship in a single implementation session** and **self-contained enough to verify in isolation**. No milestone is permitted to depend on a later milestone. This file states *what* and *when*, not *how*; the *how* lives in the relevant `docs/` and folder `README.md` files.

---

## Guiding Rules

1. **Contracts first.** Anything consumed by two sides of the system is built before the consumers.
2. **Vertical slices per milestone.** Each milestone ends with something runnable and observable, even if narrow.
3. **No business logic before its plugin surface exists.** A detector is wrapped by an interface before any YOLO is wired.
4. **Tests accompany implementation.** A milestone without its planned tests is not done.
5. **ADRs over rewrites.** If a milestone reveals an architectural problem, stop and add an ADR; do not silently deviate.

---

## Milestones

### M0 — Repo Skeleton & Contract Scaffolding
**Outcome:** Empty, compiling apps and libs wired together; `libs/contracts` empty but present; build/lint/typecheck green; CI placeholder.

- Folder READMEs for all top-level directories (this file's vertical structure).
- `libs/contracts` package with empty submodules (`events/`, `geometry/`, `tracks/`, `detection/`, `rpc/`, `ids/`, `errors/`, `versioning/`).
- Empty `apps/api`, `apps/vision`, `apps/web` with build scripts and dependency rules.
- Dependency-cruiser or equivalent rule (configured, not necessarily enforced) per [ARCHITECTURE.md §4](ARCHITECTURE.md#4-package-dependency-rule).
- CI workflow that fails on structural rule violations.

**Done when:** `make verify` passes; CI green; no implementation code is present.

### M1 — Event Envelope & Geometry Contracts
**Outcome:** `EventEnvelope`, `EventKind`, `RawDetection`, `BBox`, `Point`, `FrameSize`, `Track`, `TrackId`, `CameraId`, `StoreId`, `SessionId`, `EventId` all defined in `libs/contracts` and emitting **byte-identical JSON** from Go and TypeScript.

- Define protobuf/gRPC `IngestService.Ingest(stream EventEnvelope)`.
- Codegen targets set up for Go (`buf` or `protoc-gen-go`) and TS (`protoc-gen-ts` or `buf`).
- Cross-language contract harness in `tests/contract/` using golden JSON.

**Done when:** `tests/contract` passes; an ADR records the chosen types and field types.

### M2 — API Skeleton + Persistence
**Outcome:** `apps/api` boots, exposes `/healthz` and `/readyz`, connects to PostgreSQL via Prisma with a minimal schema (stores, cameras, events-as-append-only).

- Libs `libs/api-libs` with `Repository`, `Cache`, `PubSub`, `EventBus` interfaces.
- Default Prisma persistence implementation.
- gRPC `IngestService` server that writes envelopes to PostgreSQL and pushes to Redis.
- Idempotency on `event_id` via Redis.
- Smoke test that pushes a synthetic envelope through and reads it back from PG.

**Done when:** a synthetic envelope round-trips end-to-end in `tests/integration/`.

### M3 — REST + WebSocket Surface (MVP read paths)
**Outcome:** Authenticated REST endpoints for stores, cameras, and events; WebSocket channel streaming live events to a single client.

- OAuth2 middleware stubbed against a fake IdP for now (ADR freezes real IdP at M7).
- Tenant resolution middleware (every read enforces `store_id`).
- REST routes are thin adapters over service modules.
- WS gateway subscribing to Redis channels for fan-out.

**Done when:** a client script can subscribe and receive events emitted by the synthetic ingestor from M2.

### M4 — Vision Skeleton (No Real Inference)
**Outcome:** `apps/vision` boots with a DummyDetector and DummyTracker and emits synthetic events over gRPC to the API.

- Plugin registry framework for E1–E5 surfaces.
- Dummy implementations according to `libs/contracts` interfaces.
- FFmpeg decoder integration (or a stub decoder for CI).
- gRPC emitter with bounded backpressure.

**Done when:** the dummy pipeline produces 10 synthetic events/sec sustained for 60 s without drops, all visible on the WS stream.

### M5 — Real Detection (ONNX/YOLO plugin)
**Outcome:** Replace DummyDetector with an ONNX Runtime-backed YOLO plugin. Configurable via `vision.detector`.

- ONNX Runtime CGo bindings isolated in `libs/vision-libs/onnx`.
- YOLO plugin class-mapping (labels live in the plugin, NOT in contracts).
- Inference latency metrics (p50/p95/p99).
- Golden-frame test set fixtures in `tests/inference/`.

**Done when:** accuracy test on golden frames passes within tolerance; latency budget for inline path is measurable.

### M6 — Real Tracking (ByteTrack plugin)
**Outcome:** Replace DummyTracker with ByteTrack. Configurable via `vision.tracker`.

- ByteTrack port/ bindings isolated in `libs/vision-libs/bytetrack`.
- Track association, birth/death, health metrics.
- Track continuity test on golden video sequences.

**Done when:** track-continuity metric on golden sequences beats DummyTracker by ≥30 % on identity switches.

### M7 — Event Derivation (retail rule set)
**Outcome:** Plug EventDeriver configured with `vision.deriver`. Produces Entry/Exit/Queue/Shelf events from tracks.

- Pure-Go test fixtures exercising each rule independently.
- TTLs and hysteresis reviewed and frozen via an ADR.

**Done when:** synthetic tests + golden-sequence e2e tests produce expected event sequences.

### M8 — Web Operator Console (MVP)
**Outcome:** `apps/web` ships a first usable dashboard: live event feed, store heatmap of entry/exit counts, camera selector, event filter.

- Vite/React shell, typed `libs/contracts` TS import.
- WebSocket client resilient to drops and gaps.
- OAuth2 sign-in using the real IdP — this is the milestone where ADR-0003 fuses with implementation.

**Done when:** an operator can log in and watch live events from M4-M7 pipelines.

### M9 — Observability & Operational Hardening
**Outcome:** Each process exposes Prometheus metrics, structured logs, `healthz`/`readyz`; distributed traces propagate across the gRPC boundary.

- Dashboards in `deploy/` (Grafana JSON) per `docs/monitoring/`.
- Trace propagation end-to-end.
- Runbook stubs in `docs/monitoring/runbooks/`.

**Done when:** a single event produces a continuous trace from vision to the dashboard in the traces backend.

### M10 — Deployment Compositions
**Outcome:** `docker-compose` full-prod single-node and `deploy/` Kubernetes multi-node manifests both deployable from `main`.

- Secrets management immutable-config policy respected.
- mTLS between vision and api established.

**Done when:** `docker compose up` boots a full dev stack; `kubectl apply` of `deploy/` boots the multi-node topology.

### M11 — Security & Privacy Hardening + IdP Integration
**Outcome:** OAuth2 with real IdP, mTLS enforced, audit logging on privileged endpoints, privacy controls (clip retention off by default).

- Pen-test stubs in `tests/security/`.
- Privacy gates per [ARCHITECTURE.md §12.2](ARCHITECTURE.md#122-privacy-hard-lines) implemented as code-level guards + tests.

**Done when:** security gate tests pass and ADR-0009 privacy statement is enforced as testable invariants.

### M12+ — Future Plugins (Additive)
Queue of additive extensions, each behind its existing plugin surface, **never** architecturally invasive:

- Alternative detector (e.g., RT-DETR).
- Alternative tracker (e.g., StrongSORT).
- POS/checkout integration (a new event sink or REST endpoint — additive).
- Edge inference shim (out of scope per `README.md` §7; would require new ADR).
- Multi-store RBAC roles and dashboards.

These do not have committed dates and are tracked only as ADR drafts until chosen.

---

## How to Update This Roadmap

- Adding a milestone requires: stating outcome, definition-of-done, and the new ADR numbers it consumes.
- Reordering milestones requires: justifying that no milestone depends on a later one; record in `DECISIONS.md`.
- Removing a milestone requires: an explicit deprecation ADR.
