# Package Dependency Graph

> **Purpose.** Codify the import direction rules from [`ARCHITECTURE.md` §4](../../ARCHITECTURE.md#4-package-dependency-rule). Arrows point **toward the depended-on package**, never the reverse.

```mermaid
flowchart BT
  Contracts["libs/contracts\n(root of the graph)"]
  Shared["libs/shared\n(pure cross-language helpers)"]
  DB["libs/db\n(Prisma client/schema)"]
  ApiLibs["libs/api-libs\n(repo/pubsub/eventbus/middleware)"]
  VisionLibs["libs/vision-libs\n(onnx/ffmpeg/bytetrack CGo)"]

  AppsApi["apps/api"]
  AppsVision["apps/vision"]
  AppsWeb["apps/web"]

  Contracts -- "(forbidden to import)" --> Contracts
  Shared --> Contracts
  DB --> Contracts
  ApiLibs --> Contracts
  ApiLibs --> Shared
  ApiLibs --> DB
  VisionLibs --> Contracts
  VisionLibs --> Shared

  AppsApi --> Contracts
  AppsApi --> ApiLibs
  AppsApi --> DB
  AppsApi --> Shared

  AppsVision --> Contracts
  AppsVision --> VisionLibs
  AppsVision --> Shared

  AppsWeb --> Contracts
  AppsWeb --> Shared
```

## Forbidden edges

The following are **not** in the graph above and **must not** be added:

- `apps/*` ← `apps/*` (no app imports another app).
- `apps/api` ← `libs/vision-libs` (cross-core leakage via Go-side glue).
- `apps/vision` ← `libs/api-libs` or `libs/db` (a vision core that talks to a database directly).
- `apps/web` ← `libs/api-libs`, `libs/db`, `libs/vision-libs` (no Node/CGo on the browser).
- Any `libs/*` ← `apps/*` (reverse direction).
- `libs/contracts` ← any sibling (must remain a leaf at the root of the graph).

## Enforcement

The CI step named `verify-deps` (planned in M0) runs dependency-cruiser against these rules. Any new violation fails the build; a lint exception requires an ADR.
