# PACKAGE.md — libs/contracts

## Why it exists
The only place the two language worlds (Go and TS) coincide. It exists because drifting data shapes are the most expensive, most invisible class of bug in a multi-language system. It is the root of the entire dependency graph ([`package-dependency-graph.md`](../../docs/architecture/package-dependency-graph.md)). See [`ADR-0002`](../DECISIONS.md#adr-0002--contracts-as-the-only-shared-code).

## Public interfaces
All exports here are data:
- `events/` — `EventEnvelope`, `EventKind`, payload oneof.
- `geometry/` — `BBox`, `Point`, `FrameSize`.
- `detection/` — `RawDetection`, `DetectionClass`, `Score`.
- `tracks/` — `Track`, `TrackId`, `TrackRef`, `TrackState`.
- `ids/` — `CameraId`, `StoreId`, `SessionId`, `EventId` newtypes.
- `rpc/` — `.proto` files; gRPC service definitions; codegen outputs (committed).
- `storage/` — `BlobStore` interface and minimal credentials-less storage key shapes.
- `errors/` — canonical error codes shared across the wire.
- `versioning/` — `SCHEMA_VERSION` constants and migration semantics.

## Internal components
None, by design — no behavior is allowed in this package. The only "internal" substructure is the codegen pipeline output for Go and TS, committed for reproducibility.

## Responsibilities
- Be **additive**: new kinds, fields, error codes, ids can be added; removing or renaming requires an ADR.
- Produce byte-identical JSON from Go and TS for every type; this is verified by `tests/contract/`.
- Preserve protobuf field numbers permanently.
- Document, in the comment above each message, the JSON representation both sides must produce.

## Anti-patterns
- Adding a method to a contract type; contracts are data, not objects.
- Letting model/detector class labels leak inside (labels belong in detector plugins).
- Storing domain hierarchies here (e.g., per-retailer configurations).
- Changing a field number on a protobuf wire format.
- Knock-on: any edit to `libs/contracts` must run `make contract-test` to lock down JSON shape.

## Forbidden responsibilities
- Any framework dependency (Fastify plugin, Go middleware).
- Any Node / CGo / DOM import.
- Any business logic (no derivations, no DB queries, no inference).
- Any `apps/*` import (this package is a leaf at the root of the graph).

## Future plugins
- This package itself is *not* a plugin host. It defines **plugin interface shapes** that other packages host. New plugin surface shapes are additive (e.g., a future `AdminService` gRPC surface adds to `rpc/` with an ADR).
