# Package Documentation Schema

> **Purpose.** Fixes the mandatory shape of every `PACKAGE.md` in the repository. Any `apps/*` or `libs/*` package that is independently reusable or testable must ship a `PACKAGE.md` next to its `README.md`, and that file must contain the seven headings below in this order.

A `README.md` describes the **folder** (where, who-can-import, what lives here). A `PACKAGE.md` describes the **reusable package** itself (its APIs and contracts). They overlap by intent but serve different reviewers.

## Required sections

1. **Why it exists** — what gap it fills; what alternatives were considered and why rejected.
2. **Public interfaces** — every type and function external callers should depend on. List them by name with a one-line signature sketch (intent, not implementation).
3. **Internal components** — sub-modules and their responsibilities; not for importing by outsiders but visible to maintainers.
4. **Responsibilities** — what the package owns and guarantees to callers.
5. **Anti-patterns** — ways to use the package that look fine but break invariants.
6. **Forbidden responsibilities** — what this package must never do, even if a tempting request comes in.
7. **Future plugins** — explicit slots for future additive behavior, each tied to a plugin surface from [`plugin-surfaces.md`](plugin-surfaces.md) if applicable.

## Style rules

- The sketch lines for interfaces/signatures are **language-agnostic** (`Update([]RawDetection, Frame) -> []Track`) so the file remains useful if either language's syntactic sugar changes.
- Every package's `PACKAGE.md` lists its **allowed consumers** (which `apps/*` or `libs/*` may import it). Defaults to "every AppModule permitted by [`package-dependency-graph.md`](package-dependency-graph.md)".
- Always reference parent rules and any ADRs that constrain this package by link; when an ADR is introduced that constrains a package, the affected `PACKAGE.md` must add a link in the same PR.
