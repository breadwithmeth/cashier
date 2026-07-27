# Data Flow Diagram

> **Purpose.** Photon-to-dashboard view of one event's data flow through the platform — including persistence and fanout.

```mermaid
flowchart TB
  PHOTON[(Camera photons)]
  INGEST["apps/vision pipeline"]
  RPC["gRPC\nIngestService.Ingest(stream)\nevents.EventEnvelope"]
  INGRESS["apps/api IngestService impl"]
  DEDUP["Redis dedup set\nkey=event_id; TTL = retention window"]
  PG[("PostgreSQL\nevents (append-only, ADR-0010)\nstores/cameras/users")]
  RD[("Redis pub/sub channel\nevents:<store_id>#<kind>")]
  QUEUE[("BullMQ queue\nfor heavy/async derived analytics")]
  WS["WebSocket gateway"]
  OP["apps/web (operator console)"]
  WORKER["future apps/workers"]
  AUDIT[("PostgreSQL audit\nappend-only")]
  ACTIONS["REST action endpoints\n(emit audit before return)"]

  PHOTON --> INGEST --> RPC --> INGRESS
  INGRESS -- "check" --> DEDUP
  DEDUP -- "if duplicate: ack only" --> INGRESS
  INGRESS -- "append" --> PG
  INGRESS -- "publish" --> RD
  INGRESS -- "enqueue (rare)" --> QUEUE
  RD --> WS --> OP
  QUEUE --> WORKER
  OP -- "POST /v1/stores/.../actions" --> ACTIONS
  ACTIONS -- "write audit row" --> AUDIT
  ACTIONS -- "side effects\n(notifications, device commands)" --> SED[(Notification / device adapters)]
```

## Notes

- Idempotency is enforced **twice**: the gRPC emitter dedups best-effort, and the api ingress dedups again on Redis `event_id` keys (ADR-0010).
- Audit happens **before** the action's response returns; if audit fails, the action fails.
- The worker queue is a future path; `apps/api` services are expected to do most derivation synchronously so the operator sees real-time data.
