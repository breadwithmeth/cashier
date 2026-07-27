# Vision Engine Diagram

> **Purpose.** Decompose `apps/vision` into stages with their bounded buffers and plugin surface names (E1-E5 per [`ARCHITECTURE.md` §16](../../ARCHITECTURE.md#16-extensibility-points-plugin-surfaces)).

```mermaid
flowchart TB
  CFG["Config (frozen at boot, ADR-0014)"]
  REG["Plugin Registry (ADR-0015)"]

  subgraph Stages["Pipeline Stages — bounded pull model (ADR-0012)"]
    direction TB
    SRC["CameraSource"] --> Q1[/"bounded Q1"/]
    Q1 --> DEC["Decoder (E4 = 'ffmpeg')"]
    DEC --> Q2[/"bounded Q2"/]
    Q2 --> DET["Detector (E1 = 'onnx-yolo')"]
    DET --> Q3[/"bounded Q3 / RawDetection[]"/]
    Q3 --> TRK["Tracker (E2 = 'bytetrack')"]
    TRK --> Q4[/"bounded Q4 / Track[]"/]
    Q4 --> DER["EventDeriver (E3 = 'retail.v1')"]
    DER --> Q5[/"bounded Q5 / RetailEvent[]"/]
    Q5 --> SINK["EventSink (E5 = 'grpc-to-api')"]
  end

  DIAG["PipelineDiagnostic emitter\n(drops, gaps, decode errors)"]

  CFG --> REG
  REG --> DEC
  REG --> DET
  REG --> TRK
  REG --> SINK
  REG --> DER

  Q1 -. "full" .-> DIAG
  Q2 -. "full" .-> DIAG
  Q3 -. "full" .-> DIAG
  Q4 -. "full" .-> DIAG
  Q5 -. "full" .-> DIAG
  DIAG --> SINK

  SINK -- "gRPC stream\nevents.EventEnvelope" --> API["apps/api IngestService"]
```

## Notes

- Each bounded queue has a configured capacity; when full, the producer drops the *oldest* element and increments a counter (ADR-0012).
- Pipeline diagnostics are emitted through the same gRPC sink and surface in `apps/api` as `EventKind.PipelineDiagnostic` events.
- The `EventDeriver` is pure Go with zero I/O, which makes the retail rules trivially testable.
