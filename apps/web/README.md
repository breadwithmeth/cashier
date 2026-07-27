# apps/web/ — Operator Console SPA (React / TypeScript / Vite)

> **Purpose.** The browser-facing operator console. It is a stateless SPA: it never reads databases, cameras, or files; it only talks to `apps/api` via REST and WebSocket, and renders rich dashboards for retail staff. The web app's *own* build never touches Node-only APIs.

---

## Responsibilities

- Provide an authentication flow against the configured OAuth2 IdP (only via the API as a token-exchange gatekeeper — never holds IdP secrets beyond the user's own token).
- Render live event feeds, camera selectors, store occupancy, queue status, shelf interaction counts, and operator audit trails.
- Subscribe to the API's WebSocket channels with auto-reconnect and gap detection.
- Respect multi-tenancy: a logged-in user can only view data for their authorized `store_id`s.

## Folder layout (intent)

```
apps/web/
├── src/
│   ├── main.tsx               # bootstrap, router mount
│   ├── app/                   # top-level app shell, providers, layout
│   ├── pages/                 # route components (Dashboard, Cameras, Audit)
│   ├── features/              # cohesive feature modules (events-stream, heatmap)
│   ├── components/            # presentational building blocks
│   ├── hooks/                 # typed hooks (useEventStream, useStores)
│   ├── services/              # thin API client modules (typed fetch + WS)
│   ├── store/                 # zustand stores; no global mutable state elsewhere
│   ├── theme/                 # tokens, design system entry
│   └── observability/         # client-side metrics, error boundaries, log capture
├── public/
├── README.md
└── PACKAGE.md
```

## Allowed dependencies

- `libs/contracts` (browser-safe types only — the build must fail if a contract file imports a Node built-in).
- `libs/shared` (browser-safe).
- React, Vite, zustand, and any browser-only charting/table lib explicitly added in a PR with justification.
- OAuth2 PKCE libraries (e.g., `oauth4webapi`).

## Forbidden dependencies

- **`apps/api`, `apps/vision`** and any backend-internal type.
- **`libs/api-libs`, `libs/db`, `libs/vision-libs`** (these are Node/CGo; importing them breaks the browser build).
- Node built-ins (`fs`, `path`, etc.) imported from anywhere in `/src`.
- Any direct Postgres, Redis, FFmpeg, ONNX, or gRPC client.
- Class components (function + hooks only).
- Mutable module-level state outside `src/store/` (except one-time React Query/Provider instances).

## Coding conventions

- Strict TS, `noUncheckedIndexedAccess`, ESM, pnpm.
- Function components only; `Suspense` for async UI; effects minimized per [`STYLE_GUIDE.md` §2.1](../../STYLE_GUIDE.md#21-react-apps-web-only).
- All API access through the typed service module (`src/services/`); pages never call `fetch` directly.
- WebSocket clients are owned by `hooks/`, with explicit reconnect/backpressure handling.
- Failures render with bounded optimism: show stale data with a "last update N s ago" affordance, never just disappear the UI.
- Accessibility: semantic HTML, ARIA on compositional widgets, keyboard nav for tables and dashboards.

## Future extensions

- Mobile-first Store App variant (still part of `apps/web`, behind a route group) once RBAC roles exist in M11.
- Offline-first event stream via IndexedDB tail (additive; only if operators need it — see M12+).
- Storybook for component test fixtures.

## Examples

- Adding a "Live Queue" page: a route in `pages/`, a feature module in `features/queue/`, services extended with `getQueue` and WS channel `queue-events`. No backend-only types ever appear in the page.
- Adding a new client-side visual: a feature module that consumes an existing WS hook; no new API endpoint needed unless backend support is required.

## Architecture notes

- The web client is the **only** place pixel-level data ever appears, and only as a (config-gated) thumbnail streamed from the API — never from vision directly. Privacy hard lines ([`ADR-0009`](../../DECISIONS.md#adr-0009--no-facial-recognition-no-cross-session-reidentification)) apply even here: frame thumbnails must not be saved by the client.
- The web client treats its WebSocket subscription as the source of truth for live data, with REST only for snapshots/historical queries.
- The web client is built into a static artifact and served from any CDN; building it requires no runtime secrets.
