# scripts/

> **Purpose.** Command-line utilities for developers and operators that shortcut repetitive tasks. Scripts here are **tooling**, never business logic. Each script is documented, idempotent where possible, and **fails loudly** rather than swallowing errors.

---

## Responsibilities

- `dev/` — bootstrap scripts: bring up the dev stack, generate code, run typecheck/lint/test, simulate a Camera stream producer, seed example data.
- `ops/` — operator actions: build images, push images, run smoke tests against a deployment, capture diagnostic bundles (logs + metrics at a moment in time).
- `db/` — helpers around the Prisma migration flow that the project mandates (forward-only — [`STYLE_GUIDE.md` §5](../STYLE_GUIDE.md#5-database-conventions)); never silently invoke reverse migrations.

## Allowed dependencies

- Shell (POSIX-compatible) or Node — pick a language per subfolder and stay consistent within it.
- May invoke `docker`, `kubectl`, `pnpm`, `go`, `buf`, etc. — anything that's documented in `configs/` or `docker/`.

## Forbidden dependencies

- Anything that bypasses the contract surfaces to mutate data directly (e.g., a script that inserts into the events table bypassing the gRPC ingress).
- Scripts that hold secrets in their source. Secrets are env-resolved at invocation.
- Scripts that ship in the runtime containers; they live outside `docker/*/Dockerfile` definitions.

## Coding conventions

- Each script file has a header signature line: usage, flags, exit codes, side effects.
- Scripts use `set -euo pipefail` (bash) or explicit async error handling (Node).
- Long scripts get split into one entry script and reusable lib units under a `lib/` neighbor folder.

## Future extensions

- A `scripts/ci/` directory that runs in CI pipelines may be added; currently CI invokes `dev/` scripts directly.

## Examples

- `scripts/dev/up.sh --seed` boots the dev stack with seed data after image builds.
- `scripts/ops/release.sh <version>` builds, tags, and pushes images with verified tags.

## Architecture notes

This folder is the convenience layer. It can be replaced wholesale without affecting the rest of the system — every capability must also be expressible as raw commands documented in `docs/deployment/`.
