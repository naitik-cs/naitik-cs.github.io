---
layout: page
title: Blueprint Library
description: Production-ready full-stack digital publishing & ebook platform — 26 FastAPI endpoints, React 19 + Tailwind CSS 4 SPA, JWT RBAC paywall, Admin CMS, 27/27 tests, Docker & GitHub Actions CI (2026).
img: assets/img/projects/blueprint_library.jpg
importance: 3
category: Full-Stack
github: https://github.com/naitik-cs/Blueprint-Library
mermaid:
  enabled: true
  zoomable: true
---

<div class="row justify-content-sm-center mb-4">
  <div class="col-sm-12">
    {% include figure.liquid loading="eager" path="assets/img/projects/blueprint_library.jpg" title="Blueprint Library — Full-Stack Ebook Publishing Platform" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

**Blueprint Library** (`2026`) is a production-grade digital publishing and ebook reading platform engineered end-to-end with **FastAPI**, **SQLAlchemy 2.0**, **React 19**, **Tailwind CSS 4**, **Docker**, and **GitHub Actions CI**. It delivers a distraction-free reading experience backed by granular role-based access control, cross-device progress sync, and an Admin CMS.

---

## Engineering At a Glance

| Metric / Subsystem | Verified Implementation |
| :--- | :--- |
| **Backend API Surface** | **26 RESTful endpoints** (FastAPI + Pydantic v2 + OpenAPI) across 6 domain routers |
| **Automated Verification** | **27 / 27** backend unit & integration tests passing (`100%`) |
| **Frontend Build** | **14 React 19 pages** with `React.lazy()` code splitting — **2,360 modules** bundled in **1.91s** |
| **Security Model** | **JWT (`PyJWT`, `HS256`)** + 72-byte salted **`bcrypt`** hashing + `READER`/`ADMIN` RBAC |
| **Container & CI/CD** | Multi-stage Docker builds (`python:3.11-slim`, `node:20-alpine` → `nginx:alpine`), Docker Compose, GitHub Actions CI, Render + Vercel deployment configs |

---

## System Architecture

```mermaid
flowchart TD
    subgraph Client ["Client Layer (React 19 + Vite SPA)"]
        SPA["React Router v6 + Lazy Pages"]
        CTX["Context API (Auth, Theme, Toast)"]
        AX["Axios Client + JWT Interceptors"]
        SPA --> CTX --> AX
    end

    subgraph Server ["Application Server (FastAPI + Uvicorn)"]
        MW["CORS + JWT Bearer Auth + RBAC Middleware"]
        R1["/auth & /books & /chapters"]
        R2["/progress & /bookmarks & /admin"]
        MW --> R1
        MW --> R2
    end

    subgraph Data ["Data & Infrastructure Layer"]
        ORM["SQLAlchemy 2.0 ORM + Alembic Migrations"]
        DB[("SQLite Dev / PostgreSQL 16 Prod")]
        ORM --> DB
    end

    AX --> MW
    R1 --> ORM
    R2 --> ORM
```

---

## Deep-Dive Features

### 1. Distraction-Free Interactive Reader & Progress Sync
- **Typography Engine:** Instant switching across `Sans-Serif`, `Serif`, and `Monospace` fonts, dynamic font scaling (`14px`–`28px`), and reading column width presets (`Narrow`, `Standard`, `Wide`).
- **Tri-Theme Support:** Live switching between **Dark**, **Light**, and **Warm Sepia** reading modes with a sticky real-time completion progress bar.
- **Debounced Auto-Sync:** Background `1.5s` debounced scroll-position synchronization saves exact percentage progress to the backend without flooding API requests, powering a one-click **Continue Reading** dashboard.
- **Personal Bookmarks & Notes:** Idempotent bookmark creation, listing, and deletion with chapter highlight metadata.

### 2. Granular Access Control & Paywall Engine
- **Guest Sampling:** Unauthenticated visitors browse the entire catalog and read introductory free chapters seamlessly.
- **Premium Paywall Enforcement:** Non-free chapters enforce backend + frontend JWT paywall locks (`401`/`403` protection).
- **Admin CMS Panel:** Dedicated `ADMIN`-only dashboard (`403 Forbidden` for standard `READER` roles) with real-time catalog metrics, Category CRUD, book publishing & featured toggles, and a Markdown/rich chapter editor.

### 3. Multi-Stage Docker & Dual-Job CI Pipeline
- **Backend Container:** `python:3.11-slim` with non-root execution, Uvicorn/Gunicorn runtime, and `/health` check probes.
- **Frontend Container:** Multi-stage `node:20-alpine` build copied into `nginx:alpine` with Gzip compression and SPA fallback rewrites.
- **GitHub Actions (`.github/workflows/ci.yml`):** Parallel `backend-ci` (DB seed + full API test suite) and `frontend-ci` (`npm ci` + `npm run build`), alongside Render (`render.yaml`) and Vercel (`vercel.json`) production blueprints.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.11, FastAPI, SQLAlchemy 2.0, Alembic, Pydantic v2, PyJWT, bcrypt, Uvicorn/Gunicorn |
| **Frontend** | React 19, Vite, Tailwind CSS 4.0, Framer Motion, React Hook Form, Zod, Axios |
| **Database** | SQLite (Local Dev), PostgreSQL 16 (Docker & Production) |
| **DevOps & Deployment** | Docker, Docker Compose, Nginx, GitHub Actions CI, Render, Vercel |

---

## Repository

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-start align-items-center mt-3">
  {% include repository/repo.liquid repository="naitik-cs/Blueprint-Library" %}
</div>
