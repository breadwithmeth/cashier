# docker/

> **Purpose.** Holds the container build definitions (`Dockerfile`s) for each app and the canonical multi-stage image strategy. This is where the **build recipes** live, not the orchestration (that's `deploy/`) and not the dev single-node stack (compose is shared with `deploy/`).

---

## Responsibilities

- Define one Dockerfile per long-lived process:
  - `docker/api/Dockerfile` — Node runtime, Prisma client bundle, build-time Prisma generate.
  - `docker/vision/Dockerfile` — Go build, CGo-enabled stage with FFmpeg + ONNX runtime base images.
  - `docker/web/Dockerfile` — Vite/React build, served by a static server (nginx or a tiny Node static shell).
- Provide shared base images when useful (`docker/base/`) but only if reused across multiple builds.
- Define a `docker-compose.dev.yml` and `docker-compose.full.yml` referenced by `deploy/dev/` and `deploy/prod/` respectively (per [`ADR-0006`](../DECISIONS.md#adr-0006--docker-compose-for-dev-kubernetes-for-prod)).

## Allowed dependencies

- Images must derive from upstream security-pinned base images.
- Build-time: Go, Node, pnpm, FFmpeg development headers, ONNX runtime headers.
- Runtime: minimal pinned images (alpine-compatible to keep size sensible but distroless preferred where CGo allows).

## Forbidden dependencies

- Embedding secrets into any layer — secrets come in via runtime env / mounted secret stores.
- Shipping source trees that are not strictly needed by the build.
- Installing test/dev packages in the final runtime image.
- `latest` tags — every produced image must have an explicit version tag.

## Coding conventions

- Every Dockerfile declares `LABEL`s with `org.opencontainers.image.*` metadata, version, git SHA, and license name.
- Multi-stage builds are mandatory: builder stages install toolchains; final stage carries only runtime artifacts.
- Each Dockerfile is paired with a `.dockerignore` in the repo root (or near the Dockerfile) minimizing the build context.
- Healthchecks reference `/healthz` and `/readyz` endpoints per [`ARCHITECTURE.md` §13](../ARCHITECTURE.md#13-observability-model).

## Future extensions

- A `docker/tooling/Dockerfile` for a development container with all toolchains (used by the `scripts/dev/devshell`).
- Multi-arch builds (`linux/amd64`, `linux/arm64`) wired into CI.

## Examples

- A change to the ONNX runtime version upgrades the base image in `docker/vision/Dockerfile` and triggers a `scripts/ops/build-images.sh` invocation in CI.

## Architecture notes

- The container images are the unit of deployment for **every** topology (compose or k8s). Keeping one image per process reduces drift between dev and prod ([ADR-0006](../DECISIONS.md#adr-0006--docker-compose-for-dev-kubernetes-for-prod)).
