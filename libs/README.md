# libs/

> **Purpose.** Shared libraries that any app may use subject to the dependency rule in [`ARCHITECTURE.md` §4](../ARCHITECTURE.md#4-package-dependency-rule). Each library has a narrow purpose, an explicit interface, and zero reverse dependencies on `apps/*`. `libs/contracts` is the root of the entire dependency graph.

---

## Responsibilities

- Provide reusable, testable building blocks for `apps/*`.
- **`libs/contracts`** — types, schemas, IDs, and protobuf definitions shared across Go and TypeScript. The only cross-language coincidence.
- **`libs/vision-libs`** — Go helpers and CGo wrappers for inference, decoding, tracking — usable only by `apps/vision`.
- **`libs/api-libs`** — TypeScript helpers (repository/cache/pubsub interfaces, EventBus, middlewares) for the API core.
- **`libs/shared`** — utilities that compile cleanly in **both** Go and TypeScript in their respective source (no Node nor CGo, ideally pure data formats), shared between platforms for labeled IDs, error codes, JSON shape checkers.
- **`libs/db`** — Prisma client and typed schema access for the API core.

No library may import an `apps/*` package. The dependency-cruiser rules enforce this.

## Allowed dependencies

- Within `libs/`, the direction is **toward `contracts`**: `vision-libs → contracts (+ shared)`, `api-libs → contracts (+ shared + db)`, `shared → contracts` (or no dependencies).
- Third-party deps: only those listed in [`STYLE_GUIDE.md` §2-3](../STYLE_GUIDE.md).

## Forbidden dependencies

- Importing any `apps/*`.
- Importing another `libs/` library that violates the direction above (e.g., `contracts → api-libs`).
- Any backend-specific binding in `libs/contracts` or `libs/shared` (no Node, no CGo).
- Any logic that depends on configuration storage (`process.env`, runtime config files) — libs cannot be runtime-parts-only because the config is frozen at app boot.

## Coding conventions

- Every package has a `PACKAGE.md` next to its `README.md` following the schema in [`docs/architecture/package-docs-schema.md`](../docs/architecture/package-docs-schema.md).
- Public APIs only export types and functions documented in `PACKAGE.md`.
- Pure-by-default: when a function in a library has side effects, it is named/labeled as such (`WithState`, `Sink`, `Effectful`).
- No workarounds for "shared" Node or Go specifics: shared code lives in serializer-style JSON shape definitions; language-specific sugar lives in `vision-libs` or `api-libs`.

## Future extensions

- `libs/identity` (when auth providers need a shared layer beyond the API) — another sibling library.
- `libs/edge` (only if ADR allows edge inference — currently out of scope).
- `libs/bench` for cross-language benchmarks only (unused in prod).

## Examples

- Adding a new contract: open the appropriate `libs/contracts/<sub>/` folder, define the type, regenerate bindings for both languages, and add a contract test in `tests/contract/`.
- Adding a tracker-side helper: goes in `libs/vision-libs/bytetrack-ext`, never in `apps/vision/internal/` if it has no pipeline glue.

## Architecture notes

- `libs/` is the substrate on which two cores communicate. Stability of `libs/contracts` (additive-only) is the single most important property of this subtree — see [`CONTRIBUTING.md` §3](../CONTRIBUTING.md#3-pr-rules).
