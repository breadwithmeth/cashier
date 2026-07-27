# CONTRIBUTING.md — Contribution Rules

> **Purpose.** Describes how to contribute to Cashier-AI without breaking architectural invariants. Where this file and a folder README seem to conflict, this file is canonical. Where this file and `ARCHITECTURE.md` conflict, `ARCHITECTURE.md` is canonical.

---

## 1. License & CLA (placeholder)

Before contributing, ensure your contributions are licensable under the chosen permissive license (see `README.md` §9). A CLA may be required for external contributors; the final text will be added here once the license is resolved.

## 2. Branching and History

- Default branch is `main`. Never commit directly; open a PR.
- Branch naming: `feat/<scope>-<short>` for features, `fix/<scope>-<short>` for fixes, `docs/<scope>-<short>` for docs-only, `adr/<number>-<slug>` for ADR drafts.
- Squash-merge into `main`. PR titles use Conventional Commits (`feat(vision): …`, `fix(api): …`, `docs: …`, `adr: …`).

## 3. PR Rules

Every PR must satisfy:

- **Builds green** on CI (`make verify`). The CI gate is the source of truth; a green local build does not override a red CI.
- **Tests written alongside implementation.** A PR with new behavior and no test is rejected unless the implementer explicitly documents why a test is not possible (rare).
- **No new dependencies introduced silently.** Adding a dependency adds one line in `docs/` describing why and what version constraint. Adding a dependency that crosses cores (e.g., using a vision lib in the api) is forbidden regardless of justification.
- **Adherence to the dependency direction** stated in [`ARCHITECTURE.md` §4](ARCHITECTURE.md#4-package-dependency-rule). The dependency-cruiser rules enforce this; bypassing or loosening them in a PR is forbidden without an ADR.
- **No secrets, no env files committed.** See [`docs/deployment/secrets.md`](docs/deployment/secrets.md).
- **Doc-or-code parity.** If the PR changes behavior visible in `ARCHITECTURE.md` or any `README.md`/`PACKAGE.md`, it must update the affected doc in the same PR.

## 4. Documentation-Only Contributions

For changes affecting only `.md` files:

- They follow the same PR process.
- They must not change behavioral guarantees indirectly (e.g., by watering down an ADR).
- Softening or removing architecture statements requires an ADR.

## 5. New Folders & Packages

A new folder must ship with a `README.md` matching the schema described in the root README (`Purpose`, `Responsibilities`, `Allowed dependencies`, `Forbidden dependencies`, `Coding conventions`, `Future extensions`, `Examples`, `Architecture notes`).

A new **package** (anything inside `apps/*` or `libs/*` that is intended to be reusable or independently testable) must additionally ship a `PACKAGE.md` with the fields described in `docs/architecture/package-docs-schema.md` (`Why`, `Public interfaces`, `Internal components`, `Responsibilities`, `Anti-patterns`, `Forbidden responsibilities`, `Future plugins`).

## 6. Code Review Checklist

Reviewers ask, in order:

1. Does it respect the dependency rule and the seven plugin surfaces?
2. Are tests added or updated appropriately?
3. Does it touch any contract surface in `libs/contracts`? If yes, is the change **additive** or accompanied by an ADR?
4. Does it introduce silent data loss or unbounded buffering? (See ADR-0012.)
5. Are structured log fields conformant? (See `docs/monitoring/logging.md`.)
6. Is configuration read once and frozen afterward? (See ADR-0014.)
7. Does the change keep the privacy hard lines intact? (See ADR-0009.)

## 7. ADR Process

- Additions or behavioral changes to architecture require an ADR (`DECISIONS.md`).
- The ADR is part of the PR that implements the change. Reviewers review the ADR as part of the diff.
- The ADR's lifecycle states are: `Proposed` → `Accepted` (after merge) → optional `Deprecated` / `Superseded by ADR-MMMM`.
- Numbering: a new ADR takes the next number in the index; do not reuse retired numbers.

## 8. Coding Style

See [`STYLE_GUIDE.md`](STYLE_GUIDE.md). It is binding for both Go and TypeScript. Linters enforce most of it; the rest is reviewer discretion.

## 9. Communication & Conduct

- Discussion happens in issues and PRs; offline agreements must be summarized back into a comment on the relevant issue.
- Be excellent to one another. Disagree on the architecture, not the architect.

## 10. Worked Example: Adding a "people counter" derived metric

A model PR for the above would contain:

1. Code change: a rule in the `EventDeriver` that increments a per-store live counter, persisted via the existing `Repository` interface.
2. Contract change: a new `EventKind` (`PeopleCountTick`) added to `libs/contracts`. **Additive**; no new ADR required unless field shape changes.
3. Tests: a unit test on the deriver rule; an integration test that the metric appears in PostgreSQL.
4. Doc update: bullet added to `docs/events/` and the relevant `PACKAGE.md`.
5. PR description: explicit "No new dependencies" or list added ones.

This is the expected baseline of care. Anything less requires justification.
