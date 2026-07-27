# libs/shared/ — Cross-Language, Pure Utilities

> **Purpose.** Utilities usable from both TypeScript and Go sides with no language-, runtime-, or storage-specific dependencies. Strict condition: anything in this package **compiles** in both languages' idioms and contains no Node, no CGo, no DOM, and no runtime side effects.

---

## Responsibilities

- Provide labeled ID types as opaque, branded strings (`CameraId`, `StoreId`, `SessionId`, `EventId`, `TrackId`) used pervasively across the system; these also live in `libs/contracts/ids` for **type** declaration, but `libs/shared` may provide generation/validation utilities alongside them where convenient.
- Sequence and clock helpers (UTC formatting, monotonic-aware timestamps as documented in [`STYLE_GUIDE.md` §1.3](../../STYLE_GUIDE.md#13-time)).
- Math helpers for bounding boxes (IoU, NMS) used by both the vision side (provider plugin) and possibly the API side (geospatial retention queries) — but kept language-neutral by being pure.
- Cross-language JSON probe utilities that assert structure (used by `tests/contract/`).

## Allowed dependencies

- Standard library only (TS types, Go stdlib). No third-party runtime deps.
- May import `libs/contracts` for type definitions but not the reverse.

## Forbidden dependencies

- Any third-party module outside stdlib.
- Any Node/CGo/DOM binding.
- Any side-effecting code.
- `apps/*` and other `libs/*` siblings (except `libs/contracts` for cross-referenced types).

## Coding conventions

- Every utility has a unit test in both languages that produces the **same** answer.
- Functions are headed by a doc comment documenting the **math/contract** it implements, so reviewers can verify behavior regardless of language.
- No casts to `any` (TS) and no `interface{}` shoving-aside (Go) outside a narrow helper that documents why.

## Future extensions

- Cross-language fuzz fixtures comparing TS and Go implementations on the same inputs as regression checksums.
- Reusable naming/slug utilities for object-storage keys.

## Examples

- Bbox IoU computation defined once as the spec here, then implemented in each language with matching tests — the source of truth is the comment.

## Architecture notes

This library exists because shared math and shared ID handling belong in one consistent place, but they must remain deployable in either language without dragging in heavier framework code.
