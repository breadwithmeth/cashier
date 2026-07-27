# PACKAGE.md — libs/vision-libs

## Why it exists
Because CGo bindings to FFmpeg and ONNX Runtime, and any plugin code that needs them, **must** live in an importable library — **not** in the pipeline glue inside `apps/vision/internal/`. This separation is what makes the vision pipeline replaceable with a dummy in CI. Importing this library is permitted only by `apps/vision` (per [`package-dependency-graph.md`](../../docs/architecture/package-dependency-graph.md)).

## Public interfaces
Each submodule exposes one plugin shape from `libs/contracts`:
- `onnx` / `yolo` — registers the `Detector` plugin `"onnx-yolo"` and exposes the typed ONNX session constructor.
- `ffmpeg` — registers the `Decoder` plugin `"ffmpeg"`.
- `bytetrack` — registers the `Tracker` plugin `"bytetrack"`.
- `blobstore/fs` — registers a filesystem `BlobStore` (additive).
- (future) `nvdec` / `videotoolbox` — accelerators as alternative `Decoder` plugins.
- Pure helpers for frame pools, ring buffers, and small drawing utilities used by test fixtures.

## Internal components
- Each `internal/cgo` subpackage isolates CGo; public types are pure Go types from `libs/contracts`.
- Each plugin self-registers with a string key in `init()` (ADR-0015) and documents the key in its file header comment.

## Responsibilities
- Implement concrete plugins for surfaces E1, E2, E4, E7 (when blob store is on the vision side).
- Self-register with the vision plugin registry at import time.
- Keep CGo handles **inside** their own packages; crossing a package boundary without converting to pure Go types is forbidden.
- Document each plugin's config keys and tuning parameters inline.

## Anti-patterns
- Exposing a CGo handle to callers outside the package.
- Wiring a config-read path here (config is read in `apps/vision` before the plugin runs; the plugin receives its settings as a typed struct passed at registration).
- Calling out to the network (downloads, telemetry, remote models) from a plugin.
- Re-implementing the `Detector`/`Tracker`/`Decoder` interface — that would be a new package; this library only registers and exposes them.

## Forbidden responsibilities
- Importing any `apps/*`.
- Importing `libs/api-libs` or `libs/db` (no DB access from the vision side).
- Storing state to disk outside the read-only model weights mount.
- Establishing identity across sessions (ADR-0009) inside tracker plugins.

## Future plugins
- `strongsort`, `sort`, `co-detr`, `rt-detr` added as sibling packages with new registry keys.
- Hardware-accelerated decoders (`nvdec`, `videotoolbox`). Each requires an ADR documenting the operator burden.
