# Deployment Documentation

> **Purpose.** Codify the deployment discipline: topologies, configuration philosophy, secret handling, image building, and the day-2 operational loops grounded in the manifest layers under `deploy/`.

## Responsibilities

- Document the two supported topologies as restated from [`ARCHITECTURE.md` §14](../../ARCHITECTURE.md#14-deployment-topologies): single-node docker-compose (`deploy/env/dev/`) and multi-node Kubernetes (`deploy/env/prod/`).
- Document the **configuration philosophy** ([`ADR-0014`](../../DECISIONS.md#adr-0014--configuration-is-immutable-after-startup)):
  - Each process loads configuration from a hierarchy: defaults → env → file → CLI flags, **once**, at boot.
  - The process **refuses to start** if configuration is invalid (validated by a zod/Go schema). No silent defaults for required values in production.
  - The principles named in [`configs/`](../../configs/README.md) are binding here — what's in `configs/` is the reviewable shape.
- Document the **secrets model** (ADRs to follow):
  - Secrets live in processes via environment variables resolved from a secrets manager.
  - Compose: bind-mounted `.env.secrets` (gitignored, template at `configs/secrets/.env.secrets.example`).
  - Kubernetes: `Secret` objects referenced by `envFrom`; never inline values in manifests.
  - gRPC mTLS between vision and api: cert+key mounted from the secrets store; rotation handled by ops.
- Document the **image build strategy** referenced from [`docker/`](../../docker/README.md): multi-stage, version-tagged, base-image pinned.
- Document the **release process**:
  1. Cut a release tag.
  2. Build images via `scripts/ops/release.sh <version>` (planned in M10).
  3. Push to the configured registry.
  4. Update the manifest overlay in `deploy/env/prod/` to the new image tag.
  5. Apply via `kubectl apply` (or GitOps if added by future ADR).
  6. Wait for `readyz` to go green on all processes.
  7. Verify pipeline produces `Heartbeat` envelopes and at least one retail event.

## Interactions

- `docker/` builds; `deploy/` orchestrates; `docs/monitoring/` observes; `scripts/ops/` automates.
- `docs/deployment/topologies.md` (planned in M10) will hold the human-readable topology description that mirrors `deploy/env/*/topology.md`.
- `docs/deployment/configuration.md` and `docs/deployment/secrets.md` are placeholders listed in the deployment/ subtree index; they exist to enforce that this subtree never reduces its specificity later.

## Future evolution

- GitOps overlay (Argo CD / Flux) — additive.
- Multi-region deployments — future ADR when fleet grows.
- Edge inference topology — explicitly out of v1 scope, would require a new ADR.

## Anti-patterns

- Hardcoded image tags (`latest`) anywhere in manifests.
- Inline secrets in `deploy/` or `configs/`.
- Auto-running Prisma migrations on container boot in production — explicit one-shot job only.
- Treating the dev stack as production: dev enables synthetic data sources and relaxed rate limits that must not leak into prod configs.
