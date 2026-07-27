# libs/vision-libs/ — Go-Side Vision Helpers and CGo Wrappers

> **Purpose.** Holds Go packages used by the vision pipeline: inference runtime wrappers (ONNX), decoder wrappers (FFmpeg), tracking module wrappers (ByteTrack), and small domain helpers that are **not** part of `apps/vision`'s pipeline glue. Importable only by `apps/vision`.

---

## Responsibilities

- Isolate CGo bindings so that the rest of the vision pipeline stays pure Go where possible:
  - `onnx/` — ONNX Runtime session wrapper exposing a typed `Detector` plugin.
  - `yolo/` — YOLO post-processing and class-label map (labels live **here**, never in contracts).
  - `ffmpeg/` — FFmpeg/libav decoder wrapper exposing `Decoder` plugin.
  - `bytetrack/` — ByteTrack implementation exposed as a `Tracker` plugin.
- Provide small reusable helpers for pipeline construction (frame pool, ring buffer, draw/text overlays used only by test fixtures).

## Allowed dependencies

- `libs/contracts`, `libs/shared` (Go side).
- CGo to FFmpeg (`libavcodec`, `libavformat`, `libavutil`, `libswscale`) and to ONNX Runtime (`onnxruntime_c_api.h`).
- Go modules listed in [`STYLE_GUIDE.md` §3.1](../../STYLE_GUIDE.md#31-cgo) — minimal extras.

## Forbidden dependencies

- `apps/*`.
- `libs/api-libs`, `libs/db`.
- Any database driver, HTTP/web framework, gRPC server-runtime (gRPC **client** is allowed here for the sink helper if needed).
- Passing CGo handles across package boundaries — public types are pure Go.

## Coding conventions

- CGo is contained within `internal` of each helper package; public API is pure Go types from `libs/contracts`.
- Memory is explicitly freed; `runtime.SetFinalizer` only with a documenting comment.
- Each plugin package self-registers a single string key into the relevant registry at `init()` time ([ADR-0015](../../DECISIONS.md#adr-0015--plugin-registry-keyed-by-string-identifier)). Keyed `"onnx-yolo"`, `"bytetrack"`, `"ffmpeg"`.
- Model weights, label files, and calibration data are **read-only** inputs; this package never writes them.

## Future extensions

- Alternative detectors (`rt-detr`, `co-detr`) as additional sub-packages with their own registry keys.
- Alternative trackers (`strongsort`, `sort`) added alongside `bytetrack/`.
- Hardware-accelerated decoders (`nvdec`, `videotoolbox`) wrapped as alternative decoders selectable via `vision.decoder`.

## Examples

- Adding an alternative tracker: create `strongsort/` sub-package, implement the `Tracker` interface, self-register key `"strongsort"`. Selecting it is a config change.

## Architecture notes

- This library is flat-out forbidden from exposing CGo types to `apps/vision`. Wrapping discipline is what keeps the pipeline testable: any plugin (including the real ones) can be replaced with a fake by config.
