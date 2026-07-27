# docs/

> **Purpose.** The narrative documentation tree. Every document here explains the *what/why/how* of one topic so that any folder README can stay focused on its locality. Documents in `docs/` are the **durable** reference; READMEs near source are operational mirrors.

---

## Layout

```
docs/
├── architecture/   # System, vision engine, pipeline, data-flow, package-dep diagrams
├── pipeline/       # Frame-by-frame pipeline narrative
├── ai/            # Model lifecycle, inference, runtime selection
├── tracking/      # ByteTrack default, tracker interface, replaceability
├── events/        # Event kind lifecycle, payloads, idempotency
├── storage/       # Postgres/Redis/blobstorage, migrations, retention
├── deployment/    # Topologies, secrets, configuration
├── monitoring/    # Logging, metrics, tracing, health, runbooks
├── api/           # REST/WS surface, middleware, gRPC ingress, error model
```

## Conventions

Every document in this tree starts with these four labeled sections, in this order:

1. **Purpose** — why this document exists.
2. **Responsibilities** — what the author of this document must keep current.
3. **Interactions** — what other documents/folders this one mines or feeds.
4. **Future evolution** — the planned or placeholder evolution of the topic.

Diagrams live as Mermaid fenced blocks inside markdown for portability and reviewability.

## Anti-patterns

- Documents that grow stale (e.g., capture only "v1") without a `Status:` line at the top.
- Link rot to outside resources — prefer in-tree references.
- Duplicating architecture statements that live at the root; documents **reference** the canonical location and **elaborate**, not duplicate.
