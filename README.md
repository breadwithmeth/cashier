# Cashier-AI — Retail Computer Vision Platform

> **Status:** Architecture & documentation phase. This repository currently contains **design documentation only**. No implementation code is present. This file is the single source of truth that will guide incremental implementation in future sessions.

---

## 1. What This Project Is

Cashier-AI is a **production-grade, modular retail computer vision platform**. It ingests one or more live camera feeds from a retail store, detects and tracks objects (customers, staff, carts, baskets, products, handheld items) in real time, derives retail events (entry, exit, queue formation, shelf interaction, checkout assist), and exposes those events through a typed API for downstream business systems.

The platform is designed to be **maintained for 10+ years**. Every concern is isolated behind a contract so that any single component — the detection model, the tracker, the storage engine, the API framework — can be replaced without rewriting the rest of the system.

### 1.1 One-Sentence Summary

A pluggable vision pipeline (Go + ONNX Runtime + ByteTrack) feeds retail events through a typed event bus into a Fastify + Prisma + PostgreSQL API that is consumed by React clients, with Redis for streaming and caching.

---

## 2. Design Principles

These eight principles govern every line that will eventually be written. When a future decision is ambiguous, default to the principle with the lower number.

| # | Principle | What it forces |
|---|-----------|----------------|
| P1 | **Business logic never depends on YOLO.** | Detection is a plugin behind a `Detector` interface. |
| P2 | **Tracking is replaceable.** | Tracking is a plugin behind a `Tracker` interface. |
| P3 | **Storage is replaceable.** | Persistence is a plugin behind repository/`BlobStore` interfaces. |
| P4 | **The API is independent.** | `apps/api` depends only on `libs/contracts`, never on vision internals. |
| P5 | **The Vision Engine is independent.** | `apps/vision` depends only on `libs/contracts`, never on the API. |
| P6 | **Everything is modular.** | Every folder is a deployable, documentable, replaceable unit. |
| P7 | **Everything is documented.** | Every folder has a README; every package has a PACKAGE.md. |
| P8 | **Everything must explain what must NEVER belong there.** | Every README has a "Forbidden" section. |

---

## 3. High-Level System Map

```
                       ┌─────────────────────────────────────────────────┐
                       │                   CLIENTS                        │
                       │  React Dashboard · Operator Console · Store App  │
                       └──────────────────────────┬─────────────────────┘
                                  REST / WebSocket (typed)
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│                            apps/api (TypeScript)                     │
│  Fastify · Prisma · PostgreSQL · Redis pub/sub · Event ingestion    │
│  Depends ONLY on libs/contracts                                     │
└──────────────────────────────┬───────────────────────────────────────┘
                  gRPC (typed events)  ▲
                                       │
┌──────────────────────────────────────┴───────────────────────────────┐
│                          apps/vision (Go)                           │
│  Ingest → Decode(FFmpeg) → Detect(ONNX/YOLO plugin) →                 │
│  Track(ByteTrack plugin) → Event-derive → Emit(gRPC)                │
│  Depends ONLY on libs/contracts                                       │
└────────────────────────────────────────────────────────────────────┘
```

A full Mermaid rendering lives in `docs/architecture/system-diagram.md`.

---

## 4. Technology Stack

| Concern | Technology | Where it lives |
|---------|-----------|----------------|
| UI / operator console | React, TypeScript | `apps/web` |
| API server | Node.js, TypeScript, Fastify | `apps/api` |
| Data access | Prisma ORM | `apps/api` (schema), `libs/db` (client) |
| Relational store | PostgreSQL | external container |
| Cache / pub-sub | Redis | external container |
| Vision pipeline | Go | `apps/vision` |
| Video decode | FFmpeg (libav) | `apps/vision`, via CGo or subprocess |
| Inference runtime | ONNX Runtime | `apps/vision`, via CGo bindings |
| Multi-object tracking | ByteTrack | `apps/vision`, as a plugin |
| Inter-service RPC | gRPC | between `apps/vision` and `apps/api` |
| Containerization | Docker, Docker Compose | `docker/`, `deploy/` |

Non-negotiable: **TypeScript for the API and web**, **Go for the vision pipeline**. Anything proposing to cross that language boundary must do so through a typed contract in `libs/contracts`.

---

## 5. Repository Layout (Top Level)

```
cashier-ai/
├── apps/           # Deployable applications (api, vision, web)
├── libs/           # Shared libraries and contracts
├── configs/        # Environment templates and shared configuration
├── docker/         # Dockerfiles and compose definitions
├── deploy/         # Infrastructure-as-code and deployment manifests
├── scripts/        # Operational and developer scripts
├── docs/           # All project documentation
├── tests/          # End-to-end and integration test harness
├── ARCHITECTURE.md
├── ROADMAP.md
├── DECISIONS.md
├── CONTRIBUTING.md
├── STYLE_GUIDE.md
└── README.md       # (this file)
```

Every directory above ships with its own `README.md` describing **purpose, responsibilities, allowed/forbidden dependencies, conventions, extensions, examples, and architecture notes**.

---

## 6. How to Read This Documentation

If you are… → start here:

| Role | Start with |
|------|-----------|
| **A new engineer** | `README.md` → `ARCHITECTURE.md` → `STYLE_GUIDE.md` → `CONTRIBUTING.md` |
| **An implementer of the vision pipeline** | `apps/vision/README.md` → `docs/pipeline/*` → `docs/ai/*` → `docs/tracking/*` |
| **An implementer of the API** | `apps/api/README.md` → `docs/api/*` → `docs/events/*` → `docs/storage/*` |
| **A DevOps engineer** | `docs/deployment/*` → `docs/monitoring/*` → `docker/README.md` → `deploy/README.md` |
| **A decision reviewer** | `DECISIONS.md` (ADRs) → `ROADMAP.md` |
| **Anyone touching a specific folder** | That folder's `README.md`, then its nearest `PACKAGE.md` |

---

## 7. Non-Goals (Explicitly Out of Scope)

To keep the architecture honest, the following are **non-goals** for this platform:

- **No on-device edge inference on cameras.** Cameras are dumb RTSP/RTMP sources. All inference happens in `apps/vision`.
- **No proprietary cloud ML APIs.** All inference is local ONNX. Cloud calls exist only for operator auth/notifications if explicitly configured.
- **No payment or POS integration in v1.** Events are emitted; downstream POS coupling is a future plugin described in `ROADMAP.md`.
- **No model training in this repo.** Training notebooks, datasets, and weights live elsewhere; this repo *consumes* trained ONNX artifacts.
- **No anonymous biometric identification.** Detection tracks objects (person-region, cart, product-class); it does **not** perform facial recognition or re-identification across sessions. See `DECISIONS.md` ADR-0009.

---

## 8. Versioning and Stability of This Document

- This README and `ARCHITECTURE.md` are the **canonical** description of intent.
- Where a folder README and a root-level document disagree, the **root-level document wins** and the folder README must be corrected.
- Where a `PACKAGE.md` and a folder README disagree, the **folder README wins** and the `PACKAGE.md` must be corrected.
- All architectural changes are recorded as ADRs in `DECISIONS.md`.

---

## 9. License & Ownership

(To be finalized — placeholder for a permissive license that allows commercial internal deployment and protects the contract surface. The implementation lead will set the final `LICENSE` file.)

---

## 10. Quick Links

| Document | Path |
|----------|------|
| Full architecture | `ARCHITECTURE.md` |
| Implementation roadmap | `ROADMAP.md` |
| Architectural Decision Records | `DECISIONS.md` |
| Contribution rules | `CONTRIBUTING.md` |
| Coding conventions | `STYLE_GUIDE.md` |
| System diagrams | `docs/architecture/` |
| Vision pipeline | `docs/pipeline/` |
| Inference & models | `docs/ai/` |
| Tracking | `docs/tracking/` |
| Event model | `docs/events/` |
| Storage | `docs/storage/` |
| Deployment | `docs/deployment/` |
| Monitoring | `docs/monitoring/` |
| API contracts | `docs/api/` |
