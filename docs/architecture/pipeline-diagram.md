# Pipeline Diagram

> **Purpose.** Frame-level lifecycle through the vision pipeline. Complements `vision-engine-diagram.md` which shows the static topology; this shows the per-frame lifecycle.

```mermaid
sequenceDiagram
  participant SRC as CameraSource
  participant DEC as Decoder
  participant DET as Detector (plugin)
  participant TRK as Tracker (plugin)
  participant DER as EventDeriver
  participant SINK as EventSink (gRPC)

  Note over SRC,SINK: One frame's journey (drop-oldest backpressure per ADR-0012)
  SRC->>DEC: frame N (or drop oldest if Q1 full)
  DEC->>DET: tensor HxWx3
  DET->>TRK: RawDetection[] for frame N
  TRK->>TRK: associate + birth/death of tracks
  TRK->>DER: Track[] (with current frame index)
  DER->>DER: pure reasoning over track history
  DER->>SINK: RetailEvent[] (may be empty for this frame)
  SINK->>SINK: buffered; emits with heartbeat
  alt PipelineDiagnostic required
    SINK->>SINK: append PipelineDiagnostic envelope
  end
```

## Notes

- Buffers are bounded; each arrow is a pull, not a push.
- The detector and tracker are plugins behind interfaces in `libs/contracts`; in CI tests, both are substituted with deterministic fake implementations selectable via config (`"dummy"`).
- The deriver has no concept of time intervals longer than a frame's view of tracks; longer-horizon analytics are produced downstream by `apps/api`/`apps/workers`.
