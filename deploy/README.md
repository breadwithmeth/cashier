# deploy/

> **Purpose.** Deployment manifests for the supported topologies ([`ADR-0006`](../DECISIONS.md#adr-0006--docker-compose-for-dev-kubernetes-for-prod)). Contains `dev/` (Docker Compose), `prod/` (Kubernetes manifests or Helm chart), and `observability/` (Grafana + Prometheus + tracing stack). Manifests here are the production-grade source of truth that `scripts/ops/` invokes.

---

## Responsibilities

- `env/dev/` — `docker-compose.yml` (or compose files split by service) booting the full single-node stack: postgres, redis, vision, api, web, plus optional prometheus/grafana.
- `env/prod/` — Kubernetes manifests (or Helm chart if chosen via future ADR) covering vision ingestor `Deployment`s, api `Deployment`, web `Deployment`/`Service`, ingress, `ConfigMap`s, `Secret` placeholders, `HorizontalPodAutoscaler`, `PodDisruptionBudget` for the API.
- `observability/` — Prometheus scrape configs, Grafana dashboards JSON, alerting rule files shared between dev and prod.
- Define what *one install unit* looks like for a single store vs a multi-store fleet.

## Allowed dependencies

- References the images built by [`docker/`](../docker/README.md) by explicit tag.
- Pulls shared config shapes from [`configs/`](../configs/README.md) for runtime `ConfigMap` materialization.
- May include JSON/sealed-secret placeholders that reference env secrets without containing values.

## Forbidden dependencies

- Real secret values — only references (Kubernetes `externalName`/`Secret` keys or compose env-var bindings to mounted secrets).
- Hard-coded image tags with `:latest` — every reference must use a versioned tag.
- Inline DSNs with passwords — only references to secret stores.

## Coding conventions

- Kubernetes manifests use namespace labels aligned with team/service ownership.
- Each manifest folder has a brief `topology.md` describing what is deployed and how it boots, mirroring [`docs/deployment/topologies.md`](../docs/deployment/topologies.md).
- Observability configs include the scrape target annotations that match the per-process Prometheus endpoints declared in [`docs/monitoring/metrics.md`](../docs/monitoring/metrics.md).
- Image tags are templated from a single variable source (chart values file, `.env`, or CI-injected value), never duplicated across manifests.

## Future extensions

- Helm chart adoption gated by an ADR (referenced in [`ADR-0006`](../DECISIONS.md#adr-0006--docker-compose-for-dev-kubernetes-for-prod) open questions).
- GitOps overlay (Argo CD / Flux) layer — additive, references the same manifests.

## Examples

- A new sidecar (e.g., OpenTelemetry Collector) is added in `dev/` first to confirm behavior, then promoted to `prod/` once an ADR freeze hop completes.

## Architecture notes

- Deployments express the **topology** envisioned in [`ARCHITECTURE.md` §14](../ARCHITECTURE.md#14-deployment-topologies). The dev stack mirrors prod enough that operators can reproduce field issues locally.
