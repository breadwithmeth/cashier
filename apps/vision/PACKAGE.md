# PACKAGE.md — apps/vision

## Why it exists
The Vision Core is the real-time perceptron of the platform. It exists so that the entire pixel-pipeline — decode, detect, track, derive — runs in a process tuned for predictable latency under CPU pressure, with no database or HTTP framework in the way. It is one of two independently-deployable cores ([`ARCHITECTURE.md` §3](../../ARCHITECTURE.md#3-the-two-independently-deployable-cores)). Its independence is the reason the rest of the system can swap detectors ([`ADR-0004`](../../DECISIONS.md#adr-0004--yolo-is-a-plugin-not-a-business-dependency)) and trackers ([`ADR-0005`](../../DECISIONS.md#adr-0005--bytetrack-as-default-tracker-with-replacement-surface)) without rewrites.

## Public interfaces
- **gRPC outbound** — `EventSink -> IngestService.Ingest(stream EventEnvelope)` to `apps/api`.
- **Health** — `/healthz`, `/readyz`; `/metrics` Prometheus endpoint.
- **Diagnostic events** — `PipelineDiagnostic` and `Heartbeat` envelopes through the same gRPC sink.
- To the rest of the system, **this is the whole interface**. No other service reads from a vision process directly.

## Internal components
- `cmd/cashier-vision/` — composition root; linear bootstrap.
- `internal/config/` — loaded once and frozen (ADR-0014).
- `internal/pipeline/` — bounded-buffer pull pipeline (ADR-0012); stage glue.
- `internal/sources/` — camera source implementations (RTSP/RTMP, dummy).
- `internal/decoders/` — decoder plugin adapters; default selects `ffmpeg` via `vision.decoder`.
- `internal/plugins/` — registry shell for E1–E5 surfaces; pure registration, no logic.
- `internal/deriver/` — the **retail** `EventDeriver` rules (pure Go).
- `internal/sink/` — `EventSink` plugins; default `grpc-to-api`.
- `internal/session/` — session heartbeat, restart epoch.
- `internal/observability/` — slog logging, Prometheus metrics, health.

## Internal contracts
The five plugin surfaces are *stable*:
- `Detector.Detect(Frame) -> []RawDetection` (E1)
- `Tracker.Update([]RawDetection, Frame) -> []Track`, `Tracker.Reset()` (E2)
- `EventDeriver.Derive([]Track, Time) -> []RetailEvent` (E3)
- `Decoder.Decode(Packet) -> Frame` (E4)
- `EventSink.Emit([]EventEnvelope) -> Ack` (E5)

These capture intent only — the precise signatures live in `libs/contracts`.

## Responsibilities
- Produce a deterministic, monitored, replacable event stream from camera photons.
- Maintain bounded-buffer discipline (ADR-0012): no silent loss; always a counter + a diagnostic envelope.
- Maintain session identity scoped to a single ingestor restart (ADR-0009).
- Emit heartbeats so the API can detect abrupt termination.

## Anti-patterns
- Storing entire frames between stages beyond the bounded buffers' lifetime.
- Hardcoding YOLO class labels anywhere outside the YOLO plugin.
- Adding a detector link with hard dependency on a tracker type.
- Letting the deriver reach into detector/tracker internals.
- Unbounded channels "to smooth out bursts"; ADR-0012 forbids them.
- Bypassing `EventSink` (e.g., direct HTTP debug endpoints that emit events).

## Forbidden responsibilities
- Writing to PostgreSQL or Redis.
- Hosting an HTTP server (only Prometheus scrape and health endpoints are allowed, no business routes).
- Authenticating operator users.
- Re-identifying individuals across sessions (ADR-0009).
- Knowing the model architecture beyond the plugin interface.

## Future plugins
- E1 — `onnx-yolo` (default), `rt-detr`, `co-detr`, custom.
- E2 — `bytetrack` (default), `strongsort`, `sort`, custom.
- E3 — `retail.v1` (default), domain-specific derivers per store vertical (e.g., `pharmacy.v1`).
- E4 — `ffmpeg` (default), `nvdec`, `videotoolbox`.
- E5 — `grpc-to-api` (default); a future `kafka` sink for batch pipelines (deferred to a later ADR tied to ADR-0003 open questions).
