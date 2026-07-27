# Plugin Surfaces

> **Purpose.** Restate the seven plugin surfaces defined in [`ARCHITECTURE.md` §16](../../ARCHITECTURE.md#16-extensibility-points-plugin-surfaces) with their canonical contract locations, registration conventions, and the configuration keys that select them.

## Interactions

- Each surface name appears in `apps/vision/README.md`, `apps/api/README.md`, and at the contract layer in `libs/contracts/`.
- Configuration keys live in the schema files at `configs/`.
- Tests under `tests/integration/` use the `"dummy"` or fake variants to validate the registration mechanism independent of any concrete implementation.

## Future evolution

Adding a plugin is additive; **changing** a surface's signature, removing a surface, or merging two surfaces requires an ADR (see [`CONTRIBUTING.md` §7](../../CONTRIBUTING.md#7-adr-process)).

---

## E1 — Detector

| Aspect | Value |
|--------|-------|
| Consumed by | `apps/vision` |
| Interface home | `libs/contracts/detection` |
| Implementation folder | `libs/vision-libs/onnx`, `libs/vision-libs/yolo` (default), `internal/dummy` |
| Config key | `vision.detector` (default: `"onnx-yolo"`) |
| Observed metrics | inference latency p50/p95/p99, detections per frame |

Sketch of the surface contract (intent, not implementation):

```
Detector
  Detect(frame: Frame) -> []RawDetection
```

The vision pipeline depends only on `Detector`. New detectors (`rt-detr`, `co-detr`) drop in without any pipeline change.

Rules:
- The plugin's class labels are **owned by the plugin**, not by the platform.
- The plugin never makes outbound calls (no telemetry, no remote model fetches). Weights are loaded from a configured file path.
- The plugin never persists anything; it is pure inference.

Forbidden responsibilities: emitting `Track`s, deciding events, opening network sockets for camera streaming.

---

## E2 — Tracker

| Aspect | Value |
|--------|-------|
| Consumed by | `apps/vision` |
| Interface home | `libs/contracts/tracks` |
| Implementation folder | `libs/vision-libs/bytetrack` (default), `internal/dummy` |
| Config key | `vision.tracker` (default: `"bytetrack"`) |
| Observed metrics | track births/deaths per second, identity switches, association time |

Sketch:
```
Tracker
  Update(detections: []RawDetection, frame: Frame) -> []Track
  Reset()  // called on session restart
```

Rules:
- Tracks are **scoped to a session** and **never** reuse IDs across ingestor restarts ([`ADR-0009`](../../DECISIONS.md#adr-0009--no-facial-recognition-no-cross-session-reidentification)).
- Plugins receive detections and a frame; they do **not** receive pixel buffers for storage.

Forbidden: cross-session memory, persistence, emitting events directly.

---

## E3 — EventDeriver

| Aspect | Value |
|--------|-------|
| Consumed by | `apps/vision` |
| Interface home | `libs/contracts/events` (`EventDeriver`) |
| Implementation folder | `apps/vision/internal/deriver` (default: `"retail.v1"`) |
| Config key | `vision.deriver` (default: `"retail.v1"`) |
| Observed metrics | deriver step time, events produced per second |

Sketch:
```
EventDeriver
  Derive(tracks: []Track, time: Time) -> []RetailEvent
```

Rules:
- Pure functions — no I/O. Everything testable in table-driven form.
- TTLs and hysteresis parameters are config, not magic numbers ([ADR-0014](../../DECISIONS.md#adr-0014--configuration-is-immutable-after-startup)).
- All emitted events have a stable `event_id` generated from a session-scoped sequence.

Forbidden: access to cameras, detector/tracker internals, persistence.

---

## E4 — Decoder

| Aspect | Value |
|--------|-------|
| Consumed by | `apps/vision` |
| Interface home | `libs/contracts` (`Decoder` shape) |
| Implementation folder | `libs/vision-libs/ffmpeg` (default), `internal/dummy` |
| Config key | `vision.decoder` (default: `"ffmpeg"`) |

Rules:
- Both real and dummy decoders expose the same surface; CI pipelines select `"dummy"` to avoid shipping FFmpeg into unit-test containers.

Forbidden: running on the camera, parsing business frame tags.

---

## E5 — EventSink

| Aspect | Value |
|--------|-------|
| Consumed by | `apps/vision` |
| Interface home | `libs/contracts/events.EventSink` |
| Implementation folder | `apps/vision/internal/sink/grpc` (default: `"grpc-to-api"`) |
| Config key | `vision.sink` (default: `"grpc-to-api"`) |

Rules:
- Bounded backpressure: if the upstream queue is full, the sink drops the **oldest** buffered batches with a counter (ADR-0012) — never silently stashes.
- Reconnect with replay within bounded backlog; overflows produce `PipelineDiagnostic { gap_detected }` envelopes.

Forbidden: writing to any table, caching at scale, holding frames after emit acknowledgment.

---

## E6 — Repository (relational)

| Aspect | Value |
|--------|-------|
| Consumed by | `apps/api`, `apps/workers` (future) |
| Interface home | `libs/api-libs` (interface) |
| Implementation folder | `libs/api-libs` (Prisma default) |
| Config key | `api.repository` (default: `"prisma-postgres"`) |

Rules:
- Repository methods consume `libs/contracts` types and never expose Prisma-generated types.
- The events repository is **append-only** ([ADR-0010](../../DECISIONS.md#adr-0010--append-only-events-with-corrections-as-new-records)).
- Repositories never execute raw SQL outside their own package.

Forbidden: HTTP route handling, WebSocket fan-out, calling other repositories in a tight loop without a transaction.

---

## E7 — BlobStore

| Aspect | Value |
|--------|-------|
| Consumed by | `apps/vision` (write), `apps/api` (read) |
| Interface home | `libs/contracts/storage` |
| Implementation folder | `apps/api/src/plugins/blobstore/*` or `libs/vision-libs/blobstore/*` |
| Config key | `vision.blobstore` / `api.blobstore` (default: `"fs"` local; additive `"s3"`) |

Rules:
- Used **only** for clip/snapshot retention, which is disabled by default and gated per store ([`ADR-0009`](../../DECISIONS.md#adr-0009--no-facial-recognition-no-cross-session-reidentification)).
- Keys include `store_id`, `session_id`, frame timestamp; enabling operators to audit content.

Forbidden: storing un-redacted frames outside the retention window, foregrounding this storage in any business-logic path.
