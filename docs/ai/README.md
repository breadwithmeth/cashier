# AI / Inference Documentation

> **Purpose.** Codify the inference discipline: model lifecycle, runtime selection, accuracy/latency budgeting, and the **plugin-bounded** responsibility of any model used by the vision pipeline. The platform is **inference-provider-agnostic** by design (ADR-0004).

## Responsibilities

- Document the default detector (`onnx-yolo`) implementation lives in `libs/vision-libs/onnx` + `libs/vision-libs/yolo`, exposing the `Detector` interface from `libs/contracts/detection`.
- Document how weights/labels/calibration are provisioned: read-only volumes; path declared in config; **no remote fetch** in steady state.
- Document the runtime choice (ONNX Runtime via CGo) and the conditions for swapping to alternatives:
  - Same `Detector` interface, new impl folder, new registry key, config toggle.
  - Performance and accuracy budgets are exercised in `tests/inference/` with golden frames.
- Document the latency targets ([ADR-0011](../../DECISIONS.md#adr-0011--latency-budgets-2s-inline-100ms-ingest)) and the metrics that guard them (`inference_latency_ms` histogram with p50/p95/p99 by store/camera).
- Document reproducibility: a fixture set pins a model version + a label set + a test set; ADR records every model version upgrade.

## Interactions

- `docs/tracking/` covers what the *tracker* does with detector outputs; the boundary is the `RawDetection[]` shape.
- `docs/pipeline/` describes how the detector stage fits into the frame lifecycle.
- `tests/inference/` is the executable companion of this document.

## Future evolution

- Alternative detectors (`rt-detr`, `co-detr`): drop in via new plugin folders in `libs/vision-libs/`; each requires an ADR stating expected tradeoffs.
- GPU acceleration in ONNX Runtime is a runtime selection — additive; requires an ADR acknowledging the operator burden of GPU nodes.
- Edge inference on cameras is **out of scope** per [`README.md` §7](../../README.md#7-non-goals-explicitly-out-of-scope).
- Model training is **out of scope** for this repo; weights arrive as artifacts.

## Anti-patterns

- Using YOLO labels in `libs/contracts` (the *business* code) — labels live inside the YOLO plugin only.
- Detector plugins depending on tracker state — the detector sees only a frame, never track IDs or history.
- Detector plugins emitting events.
- Calling remote model APIs in steady state (cloud inference is forbidden).
- Treating "faster" or "newer" as a reason to upgrade without ADR + regression run on the golden test set.
