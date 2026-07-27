# Monitoring Documentation

> **Purpose.** The single source of truth for logging, metrics, tracing, health, and runbooks. Every process exposes the surfaces named here; every alert references the runbook named here.

## Responsibilities

- Document the **structured logging field names** (project-wide, enforced by `tests/contract`):
  - `ts`, `level`, `msg`, `module`, `trace_id`, `span_id`, `store_id`, `camera_id`, `session_id`, `event_id`, `kind`
  - Logging library: `pino` (TS) and `log/slog` (Go) — see [`STYLE_GUIDE.md` §6](../../STYLE_GUIDE.md#6-logging--telemetry-conventions).
  - Logs are JSON, one stream per process; stdout; leveled by config.
  - No PII (no face data, no track-to-identity maps, no raw frames logged) per [`ADR-0009`](../../DECISIONS.md#adr-0009--no-facial-recognition-no-cross-session-reidentification).
- Document the **Prometheus metrics** exposed per process (`/metrics`):
  - Common: `cashier_http_requests_total`, `cashier_grpc_inflight`, `cashier_event_ingest_total`, `cashier_event_ingest_duration_seconds`, `cashier_ws_subscribers`.
  - Vision: `cashier_frame_decoded_total`, `cashier_frame_dropped_total{stage}`, `cashier_detection_time_seconds`, `cashier_track_births_total`, `cashier_track_deaths_total`, `cashier_event_emit_total`.
  - API: `cashier_repo_op_duration_seconds`, `cashier_audit_writes_total`, `cashier_idempotency_hits_total`.
- Document the **distributed tracing model** ([`ADR-0013`](../../DECISIONS.md#adr-0013--structured-logs-everywhere--w3c-trace-context)):
  - W3C `traceparent` propagated across gRPC metadata and Fastify request context.
  - The vision pipeline creates a root span per frame batch; the API extends the span on ingestion; the WS gateway emits a final span when an event reaches an operator subscriber.
- Document the **health endpoints**:
  - `/healthz` — liveness. Returns 200 if the process is alive and the configuration is loaded (no DB/network check).
  - `/readyz` — readiness. Returns 200 only if the process is able to take traffic (DB connected, gRPC upstream reachable for vision, etc.).
- Document the **runbook list** (placeholder directory `../../docs/monitoring/runbooks/` — to be populated during M9):
  - Vision ingest unresponsive
  - API 5xx spike
  - Redis idempotency set full
  - Frame-drop rate exceeds threshold
  - mTLS cert rotation

## Interactions

- Each app's `observability/` subfolder **implements** what this document describes.
- `deploy/observability/` ships the dashboards and scrape configs referencing these surfaces.
- Any new metric must be added here **and** to the dashboard JSON in `deploy/observability/`.

## Future evolution

- OpenTelemetry Collector as a sidecar (deferred to M9 ADR).
- Alerting rule versioning — currently in `deploy/observability/` as Prometheus rule files; a future ADR may move these to a more managed store.

## Anti-patterns

- Logging at info level inside a hot loop (per-frame).
- Metric cardinality explosion — never put a `camera_id` label directly on a hot counter without a pre-aggregated alternative.
- Treating `/healthz` and `/readyz` interchangeably. They are different surfaces with different consumers.
- Returning non-JSON logs (no `fmt.Println`, no `console.log`).
