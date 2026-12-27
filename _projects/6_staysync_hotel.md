---
layout: page
title: StaySync — Hotel Management System
description: Modular full-stack hotel operations platform for real-time room occupancy, reservations, check-in/out workflows, automated billing, and role-based access control (2026).
img: assets/img/projects/staysync.jpg
importance: 4
category: Full-Stack
github: https://github.com/naitik-cs/Hotel-Management-System
mermaid:
  enabled: true
  zoomable: true
---

<div class="row justify-content-sm-center mb-4">
  <div class="col-sm-12">
    {% include figure.liquid loading="eager" path="assets/img/projects/staysync.jpg" title="StaySync — Smart Hotel Management System" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

**StaySync** (`2026`) is a full-stack smart hotel management system built to digitize hospitality operations — unifying **real-time room occupancy tracking**, **reservation management**, **guest check-in/check-out workflows**, **automated invoicing**, and **operational analytics** behind a role-based FastAPI + React architecture.

---

## Workflow & System Architecture

```mermaid
flowchart LR
    subgraph Roles ["Role-Based Clients (React + Vite)"]
        ADMIN["Administrator (Rooms, Staff, Reports, Settings)"]
        RECEP["Receptionist (Bookings, Check-In/Out, Invoices)"]
    end

    subgraph Backend ["FastAPI Modular Backend"]
        AUTH["JWT Auth (python-jose + bcrypt)"]
        OPS["Booking, Occupancy & Billing Services"]
        ORM["SQLAlchemy 2.0 + Alembic Migrations"]
        AUTH --> OPS --> ORM
    end

    DB[("SQLite / PostgreSQL (psycopg2)")]

    ADMIN --> AUTH
    RECEP --> AUTH
    ORM --> DB
```

---

## Core Functional Modules

### Role-Based Access Control (RBAC) Matrix

| Capability | Administrator | Receptionist |
| :--- | :---: | :---: |
| Manage Rooms & Availability | Full CRUD | View Availability |
| Manage Customers & Reservations | Full Access | Create & Manage |
| Guest Check-In / Check-Out | Full Access | Full Access |
| Automated Billing & Invoices | Full Access | Generate Invoices |
| Staff Management & Hotel Settings | Full Access | — |
| Operational Reports & Analytics | Full Access | — |

### Architecture & Persistence Highlights
- **Typed API & Validation:** Built with **FastAPI**, **Uvicorn**, and **Pydantic v2** (`pydantic[email]`) for strict request/response schema validation across guest, room, booking, and billing entities.
- **Relational Schema & Migrations:** Uses **SQLAlchemy 2.0** ORM with **Alembic** migrations and dedicated database seed scripts (`seed.py`, `seed_rooms.py`), supporting both SQLite and PostgreSQL (`psycopg2-binary`).
- **Secure Authentication:** Implements token-based authentication via `python-jose[cryptography]` and `bcrypt` password hashing.
- **Automated Testing & Modularity:** Structured with separate `backend/app`, `backend/tests`, `frontend/src`, and design specs (`spec1.md`, `phase2_planning.md`) for multi-branch extensibility.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python, FastAPI, Uvicorn, SQLAlchemy 2.0, Alembic, Pydantic v2 |
| **Security** | JWT (`python-jose[cryptography]`), `bcrypt`, RBAC |
| **Database** | SQLite, PostgreSQL (`psycopg2-binary`) |
| **Frontend** | React, Vite, PostCSS, Modern JavaScript |

---

## Repository

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-start align-items-center mt-3">
  {% include repository/repo.liquid repository="naitik-cs/Hotel-Management-System" %}
</div>
