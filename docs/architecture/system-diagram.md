# System Diagram

> **Purpose.** A single-image overview of the four planes and the two typed channels between them. Renderable as Mermaid.

```mermaid
flowchart LR
  subgraph Sources["Camera sources (untrusted)"]
    CAM1["RTSP/RTMP stream"]
    CAM2["RTSP/RTMP stream"]
  end

  subgraph Vision["Vision Core (Go) — apps/vision"]
    direction TB
    INGEST["vision-ingestor"]
    AGG["vision-aggregator (optional)"]
    INGEST -- "events" --> AGG
  end

  subgraph Infra["External infrastructure"]
    PG[("PostgreSQL")]
    RD[("Redis")]
  end

  subgraph API["API Core (TypeScript) — apps/api"]
    direction TB
    GRPCSVC["gRPC IngestService"]
    REST["REST surface"]
    WS["WebSocket surface"]
    SVC["service modules"]
    REPO["repository (Prisma)"]
    BUS["EventBus"]
    GRPCSVC --> SVC
    SVC --> REPO
    SVC --> BUS
    REST --> SVC
    WS <--> BUS
    REPO --> PG
    BUS --> RD
    GRPCSVC --> RD
  end

  subgraph Clients["Clients"]
    WEB["apps/web (operator console)"]
    CLI["future CLI / integrations"]
  end

  CAM1 --> INGEST
  CAM2 --> INGEST
  AGG -- "gRPC (mTLS)" --> GRPCSVC
  WEB -- "REST + WS / OAuth2" --> REST
  WEB --> WS
  CLI -- "REST" --> REST
```

## Notes

- `vision-aggregator` is dashed-only (optional) in M0-M3. Described as a future component in `ARCHITECTURE.md` §2.
- The dashed line from `vision:IngestService` to `api:IngestService` is the only producer-to-consumer channel; the producer side has zero awareness that anything beyond `libs/contracts/rpc` exists.
