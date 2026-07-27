# PACKAGE.md — apps/web

## Why it exists
The operator console is the human-facing surface of the platform. It exists to render live and historical retail events for store staff without polluting any server-side concern with browser concerns, and without ever sharing a build artifact with `apps/api` or `apps/vision`.

## Public interfaces
The web app exposes only one runtime interface — a published artifact served from a static host:
- A production bundle at `/assets/*` and `/index.html`.
- The bundle talks to `apps/api` strictly via REST (`/v1/*`) and WebSocket (`/v1/ws`); those APIs are the web app's only "public interface" with the rest of the system.

## Internal components
- `src/main.tsx` — bootstrap and router mount.
- `src/app/` — top-level shell: layout, providers, error boundary, telemetry providers.
- `src/pages/` — one route component per route.
- `src/features/` — cohesive feature modules a page composes.
- `src/components/` — presentational building blocks (no business decision logic).
- `src/hooks/` — typed hooks including the WebSocket stream (`useEventStream`).
- `src/services/` — typed REST and WS clients; **only** place that calls the network.
- `src/store/` — zustand stores; the only acceptable place for mutable module-level state.
- `src/theme/` — design-system tokens.
- `src/observability/` — client-side log capture and report-to-API channel (error boundary).

## Responsibilities
- Provide an operator-grade UI for the events surfaced by `apps/api`.
- Subscribe to WS streams with explicit reconnect, gap-detection, and "no silent disappearance of UI" affordances.
- Stay strictly typed using `libs/contracts` and abide by the privacy hard lines ([`ADR-0009`](../../DECISIONS.md#adr-0009--no-facial-recognition-no-cross-session-reidentification)) *on the client side too* — no frames saved, no local identity lexicons.
- Respect the user's authorized `store_id` set; never request unauthorized data.

## Anti-patterns
- Calling `fetch` or directly opening a WebSocket outside `src/services/`.
- Storing frame thumbnails beyond the duration of a session (or at all when retention is disabled).
- Mutating module-level state outside `src/store/`.
- Class components, mixed promise/callback async, raw `any` types.
- Class-based state management libraries introduced without an ADR.

## Forbidden responsibilities
- Reading a database, a camera stream, a file via Node, or anything that would require a backend runtime.
- Importing `apps/api` or `apps/vision` internal structures.
- Owning any authorization policy — the API is the policy owner; the client enforces only UX affordances.
- Caching credentials beyond the OAuth2 refresh-token lifecycle managed by the configured provider.

## Future plugins
- No plugin surfaces are defined inside the web app (the plugin story belongs to the API and vision cores). Additive behavior on the client is *feature-flagged code paths*, not registry-based plugins.
- Potential future split: `apps/mobile` as a sibling app reuse if a native build is required (separate package, possibly separate build tooling).
