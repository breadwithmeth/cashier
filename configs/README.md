# configs/

> **Purpose.** Holds environment templates, shared configuration schemas, and linter/formatter rules that are referenced by both `apps/*` and `libs/*` build pipelines. No secrets live here. This is the version-controlled, reviewable source of config **convention**, not runtime values.

---

## Responsibilities

- Provide `.env.example` and `.env.*.example` templates describing every supported env var, its type, and its default ([`tests/`](../tests/) and `scripts/dev/` consume these).
- Define the **zod**/Go config schemas in shared form so `apps/api` and `apps/vision` validate identically (single source of truth).
- Place shared ESLint, Prettier, TSConfig baseline files, `dependency-cruiser` rules, and `staticcheck` configuration.
- Place Prometheus alerting rule templates and Grafana panel JSON to be referenced by `deploy/observability/`.

## Allowed dependencies

- Build/lint tooling installed as devDependencies across the workspace.
- Cross-references to `docs/` for the human-readable configuration narrative.

## Forbidden dependencies

- **Secrets** of any kind — keys, tokens, certs, DSN passwords. Configs reference secret locations, never the values.
- Application runtime code — no `src/`, no `apps/*` imports.
- Anything that runs as part of the production process beyond being read at startup.

## Coding conventions

- Templates ship **defaults that are safe for development**; production-grade defaults ship explicit `# prod:` annotations.
- Every env var entry references the ADR that introduced it (or "default") for full traceability.
- Baseline configs are **extended, not overridden silently** — workspace `tsconfig.json` extends `configs/tsconfig.base.json`.

## Future extensions

- A schema-generated `.env.landscape.md` that human-reads all vars from the schema (additive).
- Per-profile configs (`prod-cloud`, `prod-edge`) once topologies diverge further — handled by `deploy/`, not duplicate `configs/`.

## Examples

- A new env var `VISION_DETECTOR_MODEL_PATH`: add it to the relevant zod schema, add it to `.env.example` with a comment referencing ADR-0004, validate CI template tests still pass.

## Architecture notes

Configuration immutability is enforced at the app boot layer ([ADR-0014](../DECISIONS.md#adr-0014--configuration-is-immutable-after-startup)); this folder makes the **shape** of that config reviewable across PRs.
