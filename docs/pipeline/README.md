# Pipeline Documentation

> **Purpose.** Narrative reference for everything between a camera socket and a `RetailEvent` envelope. This is the per-frame story behind `docs/architecture/pipeline-diagram.md`.

## Responsibilities

- Document the bounded-buffer pull pipeline (ADR-0012), stage by stage:
  1. `CameraSource` — pulls frames; configurable FPS cap; produces a typed `Frame`.
  2. `Decoder` (plugin E4) — turns encoded bytes into a typed `Frame` tensor matching `libs/contracts/geometry.FrameSize`.
  3. `Detector` (plugin E1) — produces `[]RawDetection` over a frame.
  4. `Tracker` (plugin E2) — maintains `[]Track` across frames; calls to `Reset()` between sessions.
  5. `EventDeriver` (plugin E3) — pure functions producing `[]RetailEvent`.
  6. `EventSink` (plugin E5) — emits `EventEnvelope`s over gRPC.
- Document the **drop policy per stage**: drop-oldest with a counter when the bounded buffer is full; emit a `PipelineDiagnostic` envelope with `kind = buffer_overflow` and the stage name.
- Document the **session lifecycle**: heartbeat envelopes when the ingestor boots and at a fixed cadence; `session_ended=abrupt` is inferred by `apps/api` when heartbeats stop arriving.
- Document the **frame numbering**: a monotonic per-session counter used in envelopes; resets when the session changes.

## Interactions

- Each stage here maps to a folder under `apps/vision/internal/`; the README of that folder restates the local conventions.
- The pipeline diagram (`docs/architecture/pipeline-diagram.md`) is authoritative visually; this document is authoritative narratively.

## Future evolution

- A **batching preprocessor** stage (resolution resampling, normalization) may be added as a stage between `Decoder` and `Detector`. This will be additive — `vision-engine-diagram.md` and this document update together.
- A secondary parallel pipeline branch (e.g., separate aesthetic-only detector) is a future extension and will require an ADR before implementation.

## Anti-patterns

- Storing entire frames longer than the pipeline journey. Frames are short-lived.
- Pushing from `CameraSource` into an unbounded queue. Always bounded buffers (ADR-0012).
- Mixing concerns across stages (e.g., detector emitting events).
- Adding "convenience" top-level sinks bypassing `EventSink` (e.g., a debug HTTP endpoint that exposes raw detections). A debug sink is fine *as a new sink plugin*, configured in; hardcoded shortcuts are not.
