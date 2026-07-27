# apps/

> **Purpose.** Holds the three independently-deployable applications of the platform: `api`, `vision`, and `web`. Each subfolder is a deployable process; no application depends on another application directly. All shared logic lives in `libs/`.

---

## Responsibilities

- Enclose each runtime executable and its bootstrap (config loading, plugin wiring, HTTP/gRPC server start, signal handling).
- Own only what is named in [`ARCHITECTURE.md` §3](../ARCHITECTURE.md#3-the-two-independently-deployable-cores):
  - `apps/api` → API core (TypeScript/Fastify)
  - `apps/vision` → Vision core (Go)
  - `apps/web` → Operator console SPA (React/TypeScript)
- Translate `libs/contracts` into concrete runtime behavior.
- Each app is the place where `main` (Go) or the entrypoint module (TS) lives.

## Allowed dependencies

Each app may import:
- Its own submodules.
- `libs/contracts` (always — this is the only cross-core shared library).
- The `libs/*` library that matches its concern:
  - `apps/api` → `libs/api-libs`, `libs/db`, `libs/shared`
  - `apps/vision` → `libs/vision-libs`, `libs/shared`
  - `apps/web` → `libs/shared` (browser-safe parts only)
- Third-party runtime frameworks named in [`STYLE_GUIDE.md` §2-3](../STYLE_GUIDE.md).

## Forbidden dependencies

- An app importing another app (`apps/api` ↔ `apps/vision` ↔ `apps/web`). Communication is via gRPC, REST/WebSockets, or `libs/contracts`, never direct imports.
- `apps/api` importing `libs/vision-libs`.
- `apps/vision` importing `libs/api-libs`.
- `apps/web` importing any Node-only package or `apps/api`/`apps/vision` internals.
- Any app importing its own future-snapshot code that bypasses a contract.

## Coding conventions

- Per app, see the child folder README.
- A `main`/entrypoint module is **linear and short**: load config → build service container → register plugins → start servers → handle signals. No business logic in the entrypoint.
- The composition root (where DI happens) is the only place service providers may be referenced by interface and instantiated concretely.

## Future extensions

- `apps/cli` for operator CLI tools that talk to `apps/api`.
- `apps/aggregator` for a vision-aggregator service when scaling ingestors (currently in `docs/architecture/` as tentative).

## Examples

Adding an app `apps/foo`:
1. Create folder with a `README.md` following the same template as siblings.
2. Add an entry under this README's "Allowed dependencies" only if it requires a new `libs/*`.
3. Add a `docker/foo` directory.
4. Update dependency-cruiser rules to forbid forbidden imports.
5. Add an ADR if the new app changes the process architecture in `ARCHITECTURE.md` §2.

## Architecture notes

The hard invariants of this folder are stated once in `ARCHITECTURE.md` §3 and §4. This README's dependency list is the operational mirror of those sections; treat them as duplicated facts and keep them in sync.
