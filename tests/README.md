# tests/

> **Purpose.** Cross-cutting test harnesses and visible fixtures that exist outside the per-package test files. Failure of any test here is treated as a project-wide gate (i.e., `make verify` red). Tests that belong **with** a package's source stay alongside it (Go `_test.go`, TS `*.spec.ts`); this folder holds tests that span packages, languages, or topologies.

---

## Responsibilities

- **`tests/contract/`** — golden JSON shape tests verifying both Go and TS produce byte-identical output for every `libs/contracts` type (per [`ARCHITECTURE.md` §6.2](../ARCHITECTURE.md#62-cross-language-guarantee)).
- **`tests/integration/`** — exercises multiple cooperating packages without external cameras (synthetic producers, fake Redis/PG via testcontainers).
- **`tests/e2e/`** — boots the full dev compose stack and walks end-to-end scenarios (camera producer → vision → api → web). Slow.
- **`tests/inference/`** — golden-frame tests for detector/tracker behavior. Not contract tests; these validate **model behavior**.
- **`tests/security/`** — RBAC matrix, idempotency, audit, privacy hard-line invariants (per [`ADR-0009`](../DECISIONS.md#adr-0009--no-facial-recognition-no-cross-session-reidentification) and `ARCHITECTURE.md` §12.2).
- **`tests/fixtures/`** — shared sample videos, golden traces, JSON fixtures referenced by the above.

## Allowed dependencies

- The whole repository (uniquely, tests may violate the dependency direction assertion because they *verify* it).
- Testcontainers, Vitest (`tests/contract`, `tests/integration`), Playwright/vite + a browser harness for `tests/e2e` web flows, `go test` for any Go-side harness.
- Sample streams (synthetic RTSP producer) for `tests/inference/`.

## Forbidden dependencies

- **Production source code copied** in this folder rather than imported — tests must import from the workspace packages.
- Mutating production data without explicit teardown. Each integration test owns its store_id and cleans up.

## Coding conventions

- Test files are named `*.spec.ts` (TS) or `*_test.go` (Go). Outer harnesses use `*.test.ts` for orchestration harness scripts.
- Each test directory has a `README.md` defining what *"green"* means there (per `ARCHITECTURE.md` §17 invariants, if applicable).
- Tests are **hermetic** by default; `tests/e2e/` is the only place that may depend on an external system (and that system is the dev container stack under `docker/`).
- No `only`/`.only` left in committed test files (CI rejects them).

## Future extensions

- Performance regression suite in `tests/perf/` once M9 metric baselines exist.
- Long-running soak tests under `tests/soak/` for sustained-load pipeline behavior.

## Examples

- A new `TrackRef` field in `libs/contracts/tracks` triggers an update to a `tests/contract/tracks.spec.ts` fixture and a matching Go test payload.

## Architecture notes

This folder is the **executable specification** of the invariants in [`ARCHITECTURE.md` §17](../ARCHITECTURE.md#17-invariants-the-system-must-always-satisfy). When you read a doc claim, look here for the test that verifies it. If no test exists, the claim is *an aspiration*, not yet a guarantee.
