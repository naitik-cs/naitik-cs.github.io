---
layout: page
title: Knowledge Tracker
description: AI Socratic Study Coach & Ebbinghaus Knowledge Decay Predictor built with React, FastAPI, SQLite, Gemini AI, FAISS RAG, and Pytest (2026).
img: assets/img/projects/knowledge_tracker.jpg
importance: 1
category: AI
github: https://github.com/naitik-cs/knowledge-tracker
mermaid:
  enabled: true
  zoomable: true
---

<div class="row justify-content-sm-center mb-4">
  <div class="col-sm-12">
    {% include figure.liquid loading="eager" path="assets/img/projects/knowledge_tracker.jpg" title="Knowledge Tracker — AI Study Coach & Knowledge Decay Predictor" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

**Knowledge Tracker** (`2026`) is a full-stack educational intelligence platform that combines **memory-decay modeling**, **hybrid Retrieval-Augmented Generation (RAG)**, and a **Socratic AI Study Coach** to help students retain complex material long-term instead of cramming passively.

> **Core Idea:** Students rarely fail because they never understood a topic — they fail because they revise at the wrong time and get handed answers instead of reasoning through them. Knowledge Tracker quantifies forgetting risk per topic and guides active recall through targeted questioning.

---

## System Architecture

```mermaid
flowchart LR
    UI["React + Vite SPA (Study Dashboard & Chat)"] --> API["FastAPI REST Layer (/api/auth, /retention, /risk, /recommendations)"]
    API --> DB[("SQLite Database (Users, Study Profiles, History)")]
    API --> ENG["Analytics Engine (Ebbinghaus Decay + Risk + Ranking)"]
    API --> RAG["Hybrid Retrieval Layer (FAISS PDFs + TF-IDF Notes)"]
    RAG --> AI["Gemini AI (Socratic Study Coach)"]
    AI --> UI
```

---

## Key Engineering Highlights

### 1. Ebbinghaus Memory Decay & Risk Engine
Implemented an analytical retention model (`backend/analytics/retention.py`, `risk_engine.py`, `recommendation.py`) that simulates exponential memory decay over elapsed days and ranks topics by urgency:

$$
R = \operatorname{clamp}_{[10,100]}\!\left(\text{BaseScore} \times r_{\text{daily}}^{\Delta t}\right), \qquad \text{ForgetRisk} = 100 - R
$$

- **Weighted Base Score:** Combines quiz performance ($60\%$ weight) with self-reported confidence ($40\%$ weight).
- **Spaced-Repetition Damping:** Difficulty-adjusted base retention rates (`Easy: 0.95`, `Medium: 0.90`, `Hard: 0.85`) improve asymptotically with each completed revision via $r_{\text{daily}} = r_{\text{base}} + (1 - r_{\text{base}})\!\left(1 - \frac{1}{1 + 0.5 n}\right)$.
- **Risk Classification & Priority Ranking:** Automatically flags topics as **High** ($\ge 60$), **Medium** ($\ge 30$), or **Low** risk and sorts revision queues in descending priority order.

### 2. Socratic AI Study Coach & Hybrid RAG
- **Socratic Guidance:** Prompted **Gemini AI** to scaffold understanding through follow-up questions rather than immediately revealing final solutions.
- **Hybrid Retrieval:** Combined **FAISS** dense vector semantic search across uploaded study PDFs with **TF-IDF** lexical retrieval over personal study notes for fast, grounded context injection.
- **Personalized Continuity:** Persists user authentication, study profiles, and multi-turn conversation history in **SQLite**.

### 3. Modular FastAPI Backend & Automated Pytest Suite
Organized cleanly into `backend/api/routes/`, `backend/analytics/`, `backend/database/`, `backend/services/`, and `backend/tests/`:

| API Endpoint Group | Responsibility |
| :--- | :--- |
| `/api/auth` | User registration, login, and authenticated study profile context (`auth_service.py`) |
| `/api/retention` | Ebbinghaus retention percentage estimation from quiz score, confidence, difficulty, and revisions |
| `/api/risk` | Forget-risk scoring (`0–100`) and threshold classification (`Low` / `Medium` / `High`) |
| `/api/recommendations` | Multi-topic priority sorting for daily revision schedules |
| `/api/health` | Service readiness and diagnostics check |

Automated **Pytest** coverage spans 5 dedicated test modules: `test_api.py`, `test_auth.py`, `test_retention.py`, `test_recommendation.py`, and `test_risk.py`.

---

## Code Spotlight: Spaced-Repetition Decay Model

Excerpt from `backend/analytics/retention.py`:

```python
def calculate_retention(
    quiz_score: float,
    confidence: int,
    revision_count: int,
    difficulty: str = "Medium",
    days_since_last_study: int = 0,
) -> int:
    base_score = min(100.0, max(10.0, float(quiz_score or 0) * 0.6 + float(confidence or 0) * 8))
    base_rate = {"Easy": 0.95, "Hard": 0.85}.get(str(difficulty).capitalize(), 0.90)

    rev_count = max(0, int(revision_count or 0))
    revision_factor = 1.0 - (1.0 / (1.0 + rev_count * 0.5))
    daily_retention_rate = base_rate + (1.0 - base_rate) * revision_factor

    retention = base_score * (daily_retention_rate ** max(0, int(days_since_last_study or 0)))
    return min(100, max(10, round(retention)))
```

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, Vite, React Router, Custom CSS, Context & Hooks |
| **Backend API** | Python, FastAPI, Uvicorn, Pydantic v2, HTTPX |
| **AI & Retrieval** | Gemini AI, FAISS (Vector Search), TF-IDF, RAG |
| **Persistence & Testing** | SQLite, Pytest (`test_api`, `test_auth`, `test_retention`, `test_risk`, `test_recommendation`) |

---

## Repository

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-start align-items-center mt-3">
  {% include repository/repo.liquid repository="naitik-cs/knowledge-tracker" %}
</div>
