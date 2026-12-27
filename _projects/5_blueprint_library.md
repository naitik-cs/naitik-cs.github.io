---
layout: page
title: Blueprint Library
description: Full-stack digital publishing & ebook platform — 26 FastAPI endpoints, React 19 SPA, JWT & bcrypt RBAC paywall, Admin CMS, 27/27 tests, multi-stage Docker & dual-job GitHub Actions CI.
img: assets/img/projects/blueprint_library.jpg
importance: 5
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

**Blueprint Library** is a full-stack digital publishing and ebook reading platform engineered with **FastAPI**, **SQLAlchemy 2.0**, **React 19**, **Tailwind CSS 4**, **Docker**, and **GitHub Actions CI**. It delivers a clean reading interface backed by role-based access control, debounced cross-device progress sync, and an Admin CMS.

---

## Engineering At a Glance

<div class="table-wrap" markdown="1">

| Metric / Subsystem | Verified Implementation |
| :--- | :--- |
| **Backend API Surface** | **26 RESTful endpoints** (FastAPI + Pydantic v2 + OpenAPI) across 6 domain routers |
| **Automated Verification** | **27 / 27** backend unit & integration tests passing in GitHub Actions CI |
| **Frontend Architecture** | **14 lazy-loaded React 19 pages** (`React.lazy()` code splitting, Zod + React Hook Form) |
| **Security Model** | **JWT (`PyJWT`, `HS256`)** + **`bcrypt` password hashing** (128-bit salt, 72-byte input guard) + `READER`/`ADMIN` RBAC |
| **Persistence & DevOps** | SQLAlchemy 2.0 + Alembic migrations (SQLite dev / PostgreSQL 16 prod), multi-stage Docker (`python:3.11-slim`, `node:20-alpine` → `nginx:alpine`), dual-job CI |

</div>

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

### 1. Distraction-Free Reader & Progress Sync
- **Reading Customization:** Instant switching across `Sans-Serif`, `Serif`, and `Monospace` fonts, dynamic font scaling (`14px`–`28px`), reading column presets (`Narrow`, `Standard`, `Wide`), and **Dark / Light / Warm Sepia** modes.
- **Debounced Auto-Sync:** Background `1.5s` debounced scroll-position synchronization persists exact reading percentage without flooding API requests, driving a **Continue Reading** dashboard.
- **Personal Bookmarks & Notes:** Idempotent bookmark creation, listing, and deletion with chapter highlight metadata.

### 2. Access Control & Admin CMS
- **Guest Sampling & Paywall:** Unauthenticated visitors browse the catalog and sample introductory free chapters; paid chapters enforce backend + frontend JWT paywall locks (`401`/`403`).
- **Admin CMS Panel:** `ADMIN`-only dashboard (`403 Forbidden` for standard `READER` roles) with catalog metrics, Category CRUD, publishing & featured toggles, and a Markdown chapter editor.

### 3. Multi-Stage Docker & Dual-Job CI
- **Backend Container:** `python:3.11-slim` running as a non-root user with Uvicorn/Gunicorn and `/health` probes.
- **Frontend Container:** Multi-stage `node:20-alpine` build copied into `nginx:alpine` with Gzip compression and SPA fallback routing.
- **GitHub Actions (`.github/workflows/ci.yml`):** Parallel `backend-ci` (DB seed + 27-test API suite) and `frontend-ci` (`npm ci` + `npm run build`).

---

## Technology Stack & Source Code

`Python 3.11` · `FastAPI` · `SQLAlchemy 2.0` · `Alembic` · `PostgreSQL 16` · `SQLite` · `React 19` · `Vite` · `Tailwind CSS 4` · `Docker` · `Nginx` · `GitHub Actions CI`

- **Source Code:** [github.com/naitik-cs/Blueprint-Library](https://github.com/naitik-cs/Blueprint-Library)
