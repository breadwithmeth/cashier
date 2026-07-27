# libs/contracts/ — The Cross-Language Boundary

> **Purpose.** The root of the entire dependency graph. Contains **types, IDs, schemas, and protobuf definitions** that both Go and TypeScript import. Business logic, frameworks, Node/CGo bindings, and any behavioral code are forbidden here. Every change to this package is the most consequential change in the project.

---

## Responsibilities

- Define stable, versioned data shapes for `EventEnvelope`, `EventKind`, `Track`, `RawDetection`, `BBox`, `Point`, `FrameSize`, all IDs.
- Define `.proto` files for the gRPC `IngestService` and codegen outputs for both Go and TypeScript.
- Define the canonical error code set and schema version constants.
- Provide codegen instructions so that byte-identical JSON is produced across languages; this is asserted by `tests/contract/`.

## Folder layout (intent)

```
libs/contracts/
├── events/        # EventEnvelope, EventKind, payloads
├── geometry/      # BBox, Point, FrameSize
├── tracks/        # Track, TrackState, TrackId
├── detection/     # RawDetection, DetectionClass, Score
├── ids/           # CameraId, StoreId, SessionId, EventId (newtypes)
├── rpc/           # .proto and codegen targets
├── errors/        # canonical error codes
├── versioning/    # schema version constants + migration hint rules
├── README.md
└── PACKAGE.md
```

## Allowed dependencies

- Standard library of each language (TS types only; Go stdlib only).
- Protobuf and codegen tooling (devDependency, not runtime).
- **Nothing else.** It may not import `apps/*`, `libs/*` siblings, or any framework.

## Forbidden dependencies

- Any runtime library beyond the protobuf-generated artifacts.
- Any *behavioral* code — pure data definition only.
- Anything that imports a Node internal (FS, http) — invalidates browser-safe types.
- Anything that imports CGo artifacts.
- Anything specific to a model, label list, or detector implementation (those live in `libs/vision-libs`).

## Coding conventions

- Every type carries a `schema_version` where persisted or sent over the wire.
- IDs are newtypes (`CameraId`), never raw `string`.
- Enums are **additive**: new values append; deprecation marks a value `Deprecated`, never removes.
- Every message in `.proto` carries a header comment documenting the JSON shape both sides must produce.
- Field numbers are reserved permanently; never reused.
- Cross-language JSON shape tests live in `tests/contract/` and run in CI.

## Future extensions

- New event kinds additive.
- A second gRPC service for control-plane commands (e.g., `AdminService`) — additive; requires an ADR.
- A `v2/` namespace only if a breaking change is unavoidable; would require an ADR.

## Examples

- Adding a new event kind `ShelfRestock`: declare in `events/` with a payload type, register a `schema_version` bump, ensure JSON-shape test fixtures are added.
- Renaming a field is **never done silently**: deprecate, add a new field, migrate consumers, then an ADR is needed to remove the old field.

## Architecture notes

- This is the **only** package shared by the two cores. Its stability is the project's stability.
- Anything that "would be convenient" but breaks cross-language shape compatibility belongs elsewhere, not here.
