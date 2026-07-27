# PACKAGE.md — libs/shared

## Why it exists
Because some math and helpers must **literally be** the same in Go and TypeScript to prevent silent discrepancies — IoU/NMS for boxes, ID generation rules, time formatting. Instead of duplicating these across languages and hoping they don't drift, a single library documents the reference behavior in code comments and provides implement-paired helpers per language. It is importable from both cores without pulling in any framework.

## Public interfaces
- `bbox_iou(a, b) -> float` — IoU computation reference; the in-code comment is the spec.
- `bbox_nms(detections, threshold) -> []Detection` — non-maximum suppression reference.
- `format_utc(ms, precision) -> string` — RFC3339 UTC string per [`STYLE_GUIDE.md` §1.3](../../STYLE_GUIDE.md#13-time).
- `Branded<X>` shape — newtype helper pattern for the IDs in `libs/contracts/ids`.
- `assert_json_shape(blob, schema) -> ok|err` — used by `tests/contract/` to verify shape determinism.
- `parse_traceparent(raw) -> TraceParent | null` — W3C trace context parsing helper.

## Internal components
- Per-language implementations of the math helpers, kept paired in sibling files for reviewability.
- A small shared set of golden input/output harnesses used by `tests/contract/` to verify parity across languages.

## Responsibilities
- Centralize the canonical reference for the cross-language math/parse utilities they contain.
- Never introduce platform-, storage-, or runtime-specific code paths.
- Provide parity tests for every helper in both languages.

## Anti-patterns
- Adding framework-aware helpers (anything that imports Fastify, Prisma, CGo, or Node).
- Letting this package carry project-specific configuration.
- Using this package as a dumping ground for unused utilities.

## Forbidden responsibilities
- Importing `apps/*`.
- Importing `libs/*` siblings other than `libs/contracts` (and only for type alignment).
- Any side effects, any network, any I/O, any time-based-only behavior not tied to UTC.
- Hosting business logic — the helpers here are, by intent, infrastructure-grade math and parsing.

## Future plugins
- A small set of stable utility helpers for blob-store keys (shared by vision-and-API-onwards if BlobStore keys grow complicated).
- This package is intentionally **closed to behavioral plugins**; new helpers are additive, not extendable through registries.
