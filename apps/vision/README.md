# apps/vision/ — Vision Core (Go / FFmpeg / ONNX Runtime / ByteTrack / gRPC)

> **Purpose.** The Vision Core owns the entire pipeline that turns camera feeds into retail events. It is the second independently-deployable core (see [`ARCHITECTURE.md` §3](../../ARCHITECTURE.md#3-the-two-independently-deployable-cores)). It must compile against a stub persistence returning only `libs/contracts` shapes. **No business logic in this folder depends on YOLO; YOLO is a plugin** ([ADR-0004](../../DECISIONS.md#adr-0004--yolo-is-a-plugin-not-a-business-dependency)).

---

## Responsibilities

- Discover and pull RTSP/RTMP streams from configured cameras.
- Decode video frames via FFmpeg into typed `Frame` values (per contract).
- Run the configured `Detector` plugin (default ONNX/YOLO) to produce `RawDetection`s.
- Run the configured `Tracker` plugin (default ByteTrack) to associate detections into `Track`s.
- Derive `RetailEvent`s from tracks via the configured `EventDeriver` (pure functions).
- Emit envelopes via the configured `EventSink` (default gRPC to the API) with bounded backpressure.
- Maintain per-session track memory and heartbeat diagnostics.
- Expose `/healthz` and `/readyz`, Prometheus metrics, structured logs.

## Folder layout (intent)

```
apps/vision/
├── cmd/
│   └── cashier-vision/        # main package; composition root
├── internal/
│   ├── config/               # loaded once, frozen after boot
│   ├── pipeline/             # stage glue: bounded-buffer pull pipeline (ADR-0012)
│   ├── sources/              # camera source implementations (RTSP/RTMP/dummy)
│   ├── decoders/             # FFmpeg-backed decoder; dummy decoder for CI
│   ├── plugins/              # registry shell for E1-E5 surfaces
│   ├── deriver/              # retail event derivation rules (pure Go)
│   ├── sink/                 # gRPC emitter; bounded backpressure
│   ├── session/              # session heartbeat, restart epoch
│   └── observability/        # slog logging, prometheus metrics, health
├── README.md
└── PACKAGE.md                # Vision PACKAGE documentation
```

## Allowed dependencies

- `libs/contracts`, `libs/vision-libs`, `libs/shared`.
- The Go stdlib and Go modules named in [`STYLE_GUIDE.md` §3](../../STYLE_GUIDE.md#3-go-conventions).
- FFmpeg (libav) and ONNX Runtime through CGo bindings confined to `libs/vision-libs`.

## Forbidden dependencies

- **`apps/api`, `apps/web`.**
- **`libs/api-libs`, `libs/db`** and any database driver.
- HTTP/web frameworks — the vision core speaks gRPC outbound only.
- Direct imports of `gorgonia`/`tensorflow` or any non-ONNX runtime (the runtime is an interface; alternative runtimes drop in through `libs/vision-libs`).
- Wasm-pack/JVMTI bindings (these are not in scope).
- Hard-coded YOLO class labels anywhere except the YOLO plugin folder (`libs/vision-libs/onnx-yolo`).
- Any logic that writes to PostgreSQL or Redis.

## Coding conventions

- Every function that performs I/O accepts `ctx context.Context` as its first argument.
- All inter-stage channels are bounded (per [ADR-0012](../../DECISIONS.md#adr-0012--bounded-buffer-pull-pipeline-with-explicit-drop-counters)); sizes are config, never magic numbers.
- Plugins self-register via `init()` and a documented registry key ([ADR-0015](../../DECISIONS.md#adr-0015--plugin-registry-keyed-by-string-identifier)).
- Track IDs are scoped to a single ingestor session; **never** propagated outside that scope.
- The `EventDeriver` is pure Go and has zero I/O; this enables table-driven tests for every retail rule.
- Configuration is read once (ADR-0014) and validated at boot; unknown values fail fast.
- Structured logging via `log/slog` with the project field names.
- No raw pixel/frame data may leave this process in steady state. If clip/snapshot retention is enabled per store, frames are written through the `BlobStore` interface only.

## Future extensions

- Alternative detector plugin (`"rt-detr"`), alternative tracker plugin (`"strongsort"`); both drop in without changes outside their own folders.
- Switchable frame preprocessor (resolution resampling, flip-correct) added as an additional stage in `internal/pipeline/`.
- Edge inference shim (out of scope per [`README.md` §7](../../README.md#7-non-goals-explicitly-out-of-scope)) would require a new ADR.

## Examples

- Replacing the dummy decoder with the FFmpeg decoder in CI: toggle `vision.decoder = "ffmpeg"` in config; no code change.
- Adding a new event kind: implement a deriver rule in `internal/deriver/`, register the `EventKind` in `libs/contracts`. The wiring is additive; nookers don't touch the pipeline structure.

## Architecture notes

- The pipeline is a pull model with backpressure (ADR-0012). Each stage has a bounded buffer; under pressure the oldest frame is **dropped with a counter**, never silently stashed.
- Sessions are tied to a vision-ingestor restart epoch; the API marks the prior session `session_ended=abrupt` on a heartbeat timeout.
- Pipeline diagnostics (`PipelineDiagnostic` events) are how the rest of the system learns about drops, gaps, and decoder errors. Silent loss of any kind is forbidden.
