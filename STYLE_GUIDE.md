# STYLE_GUIDE.md — Coding Conventions

> **Purpose.** This file states binding conventions for **all** source code and configuration in Cashier-AI. They apply equally to Go and TypeScript. Linters enforce a subset; reviewers enforce the rest. When a convention here conflicts with a folder-local README, **this file wins** unless `ARCHITECTURE.md` says otherwise.

The goal is always the same: code that another engineer can read three years from now with the same tooling and the same expectations.

---

## 1. Universal Conventions

### 1.1 Naming

- **Files:** `kebab-case` for source files of any language where the language allows it; otherwise `snake_case` (Go tests) / `camelCase` (TS modules). One cohesive concept per file.
- **Types/Interfaces:** PascalCase. Names describe **what** something is, not **where** it lives (`IngestService`, not `ApiIngestService`).
- **Functions/Methods:** `lowerCamelCase` in both languages (`createCamera`, `decodeFrame`).
- **Constants:** `SCREAMING_SNAKE_CASE` for true constants immutable for the life of the process; `lowerCamelCase` for "configured constants" (values that came from config but are still fixed after boot per ADR-0014).
- **Enums:** `PascalCase` type, single-word values where possible (`EventKind.Entry`).
- **IDs:** Always typed newtypes — never raw strings or numbers. See [`libs/contracts/ids`](libs/contracts/ids).

### 1.2 Comments

- Comments clarify **why**, not **what**. If a comment describes *what* the code does, the code is the documentation; rewrite the code.
- All exported symbols have a doc comment (Go: starting with the symbol name; TS: JSDoc).
- Never check out commented-out code. Remove it; rely on version control.

### 1.3 Time

- All timestamps are **UTC** and **milliseconds precision or finer**.
- Monotonic clocks are used inside a single process for ordering; wall clock is never trusted across processes. See [`ARCHITECTURE.md` §11](ARCHITECTURE.md#11-cross-cutting-concerns).
- All persisted times are RFC3339 with offset (`+00:00`) in JSON.

### 1.4 Errors

- Errors are first-class values. No stringly-typed error detection (`if err.Error() == "..."`).
- Go: wrap with `fmt.Errorf("...: %w", err)` and **always check** with `errors.Is/As`.
- TS: throw typed `Error` subclasses from `libs/contracts/errors`; never throw plain `string` or `Error` without subclassing.
- **No silent swallowing of errors.** `_ = someFunc()` in Go is only acceptable where the callee documents that the error is safe to drop, and a comment explains why. TS `catch` empty blocks are forbidden.

### 1.5 Null & Optionality

- Go: prefer `T, bool` returns or pointer-with-explicit-nil-checks; use a typed `Option[T]` from `libs/shared` when absence is part of the domain.
- TS: enable `strict` mode globally. Use `T | null` from DB hydration; convert to a typed `Option`-like wrapper inside service code; **never** propagate raw `undefined` across an exported function boundary.

### 1.6 Configuration

- Config is read once at startup per [ADR-0014](DECISIONS.md#adr-0014--configuration-is-immutable-after-startup). Reading `process.env` outside the config loader is forbidden.
- Config has a **schema**, validated at boot with a typed parser (`zod` for TS, `go-playground/validator` or custom for Go).
- Config has at most **one** shape per process. Singleton import.

### 1.7 Imports

- Group imports: stdlib → third-party → first-party (`libs/contracts`, `libs/...`). One blank line between groups.
- No circular imports across packages. Within a package, minimize cycles.
- Wildcard imports are forbidden except in test setup files.

### 1.8 Side effects

- Top-level side effects in modules are forbidden. Packages do their main work inside explicitly invoked functions or in `main`/`Register` paths.
- Single `init()` functions are acceptable **only** for plugin registration per [ADR-0015](DECISIONS.md#adr-0015--plugin-registry-keyed-by-string-identifier), and must be commented as such.

### 1.9 Files

- One primary concept per file. A "service" file holds one service; a "plugin" file holds one plugin registration and its implementation.
- No files exceeding **500 lines** of source beyond imports and tests. Linter warns at 400.
- `package.json`/`go.mod` are source of truth. Workspace manifests (`pnpm-workspace.yaml`, `go.work`) must be minimal.

---

## 2. TypeScript Conventions

- **Strict mode** in every `tsconfig.json`. `noUncheckedIndexedAccess` enabled project-wide.
- **Module system:** ESM. `"type": "module"` in `package.json`.
- **Package manager:** pnpm (workspaces). Lockfile committed.
- **Framework:** Fastify. Handlers are thin; type-only imports from `libs/contracts`.
- **ORM:** Prisma. No Prisma-generated types leak across `libs/api-libs` boundaries; repository interfaces use hand-written DTOs from `libs/contracts`.
- **Async:** always-async function signatures do not oscillate. A function is either always async (returns `Promise<T>`) or never. Mixed per overload is forbidden.
- **Tests:** Vitest. Avoid mocking across module boundaries; prefer fake/stub implementations of contract interfaces.
- **Lint:** `eslint` with the rules in [`configs/eslint/`](configs). `prettier` for formatting, set to enforce (not warn) in CI.

### 2.1 React (apps/web only)

- Function components only. Class components are forbidden.
- State management: React's built-in or `zustand`; introduce nothing heavier without an ADR.
- Effects are a last resort; prefer derived state or extractor hooks.
- One component per file; storybook stories optional but encouraged for reusable widgets.

---

## 3. Go Conventions

- **Format:** `gofmt` + `goimports` with the first-party group set to `cashier.ai/`.
- **Error handling:** return `error` as the **last** return value. No panic-recover plumbing except in plugin registration in top-level `main`.
- **Logging:** only `log/slog`. **No** `log`, **no** `fmt.Println` outside examples in READMEs.
- **Channels:** always unbuffered **unless** the bounded-buffer pipeline of [ADR-0012](DECISIONS.md#adr-0012--bounded-buffer-pull-pipeline-with-explicit-drop-counters) requires otherwise. Buffer sizes are config, not magic numbers.
- **Context:** every function that does I/O takes a `ctx context.Context` as its first argument. No exceptions.
- **Testing:** table-driven with `t.Run`. Test files live alongside source, `_test.go`.
- **Generics:** allowed; avoid "to be clever" generics — prefer simpler concrete designs until a real duplication has appeared twice.
- **No YOLO** raw model libraries imported outside the YOLO plugin folder.

### 3.1 CGo

- All CGo (FFmpeg, ONNX Runtime) is contained in `libs/vision-libs/<cgo-package>` subpackages. Public types from those packages are pure Go types from `libs/contracts`; never expose CGo handles across a package boundary.
- CGo allocations are paired with explicit free — wrapped in `runtime.SetFinalizer` only as a last resort (document each instance).

---

## 4. Protobuf & gRPC Conventions

- Protobuf field numbers are reserved permanently; never reuse.
- New fields are **additive**; renaming/removing a field is an ADR.
- Every message has a `schema_version` where the message is persisted. Fields added to an existing oneof require a version bump.
- Comments on each message document the JSON representation that must match on both Go and TS sides.

---

## 5. Database Conventions

- Prisma schema is the source of truth for the API core. The events table is **append-only** per [ADR-0010](DECISIONS.md#adr-0010--append-only-events-with-corrections-as-new-records).
- Every table has: `id`, `created_at`, `updated_at` (except `events_appendonly`, which has `id`, `created_at` only).
- All timestamps are `TIMESTAMPTZ`. Never use `TIMESTAMP` without zone.
- All entity tables scoped to retail multi-tenancy include `store_id` and an index respecting it.
- **No `SELECT *`** in production queries. Repository methods project explicit columns.
- **Migrations** are forward-only, reviewed in PRs, and never run automatically on app start in production.

---

## 6. Logging & Telemetry Conventions

- Logs are JSON, level chosen by config; default `info`.
- Structured field names are stable project-wide: `trace_id`, `span_id`, `store_id`, `camera_id`, `session_id`, `event_id`, `kind`, `module`. These names are enforced by a shared sanity test.
- No PII. Especially: no track-to-identity maps, no faces, no raw frames logged.
- Metrics names follow Prometheus conventions with a `cashier_` prefix.

---

## 7. Git Conventions

- Conventional Commits. Example: `feat(api): add camera inventory endpoint`.
- PR titles follow the same rule.
- Commit bodies are optional but used when the "why" carries weight; the body is the only place beside the code comments for design reasoning.
- Never squash history that already lives on `main` to "clean up" a squashed-merge commit. Trust the artifact.

---

## 8. What is *Forbidden* in Source

- **`any` in TypeScript**, except in tight generic algorithm internals and with a comment. Lint errors otherwise.
- **`panic` in Go** outside plugin registration and startup.
- **`fmt.Println`/`console.log`** in shipped code, except in CLI utilities explicitly documented as stdout-emitting.
- **Direct SQL string concatenation**, anywhere, for any reason.
- **Untyped error detection** (string comparison on errors).
- **Mutable shared global state** (no module-level `.something =` outside test fixtures).
- **Server-side React or DOM APIs** in code destined for the browser (you'd be amazed).
- **Hard-coded model labels or YOLO class names** outside the YOLO plugin folder.
- **Stories-as-tests**: a Vitest test must not depend on Storybook state.

---

## 9. Summary Table

| Concern | TS | Go |
|---------|----|----|
| Format/lint | Prettier + ESLint | gofmt + goimports + staticcheck |
| Tests | Vitest | `go test` |
| Async idiom | `async/await`, never raw promise callbacks | context + channels |
| Errors | Typed Error subclasses | wrapped `error` |
| Logging | `pino` | `log/slog` |
| HTTP framework | Fastify | net/http or own gRPC server |
| ORM | Prisma | None (no SQL in Go core; only contracts) |

---

**This file is alive.** New conventions should be added as decisions are made and recorded via PR. Style changes are not architectural, and so do **not** require an ADR — but they do require a docs PR.
