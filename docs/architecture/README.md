# docs/architecture/

> **Purpose.** Codifies architectural diagrams and the cross-cutting rules that bind folders to one another. Diagrams are written as Mermaid so they render in any Markdown viewer and version-control cleanly.

## Responsibilities

- Provide the system diagram (`system-diagram.md`) summarizing the full platform.
- Provide the Vision Engine diagram (`vision-engine-diagram.md`) decomposing `apps/vision` end to end.
- Provide the Pipeline diagram (`pipeline-diagram.md`) describing the per-frame data path.
- Provide the Data flow diagram (`data-flow-diagram.md`) for the end-to-end event journey.
- Provide the Package dependency graph (`package-dependency-graph.md`) enforcing directional rules.
- Document the seven **plugin surfaces** (`plugin-surfaces.md`) named in [`ARCHITECTURE.md` §16](../../ARCHITECTURE.md#16-extensibility-points-plugin-surfaces).
- Document tenancy and multi-store rules (`tenancy.md`).
- Define the schema every `PACKAGE.md` must follow (`package-docs-schema.md`).

## Interactions

- These diagrams reference folders by name; folders reference diagrams by relative path.
- `ARCHITECTURE.md` is the **narrative**, this directory is the **visual restatement**.

## Future evolution

- When an architectural ADR (`DECISIONS.md`) introduces new components, the affected diagram(s) here are updated in the same PR.
