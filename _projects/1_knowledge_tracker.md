---
layout: page
title: Knowledge Tracker + RAG Eval Bench
description: AI Socratic Study Coach, Ebbinghaus Knowledge Decay Predictor & Hybrid RAG Evaluation Harness (BM25, FAISS IndexFlatIP, RRF, Two-Stage Reranker — 0.947 MRR@10 across 60 passages / 35 queries) (2026).
img: assets/img/projects/knowledge_tracker.jpg
importance: 3
category: AI
github: https://github.com/naitik-cs/knowledge-tracker
mermaid:
  enabled: true
  zoomable: true
---

<div class="row justify-content-sm-center mb-4">
  <div class="col-sm-12">
    {% include figure.liquid loading="eager" path="assets/img/projects/knowledge_tracker.jpg" title="Knowledge Tracker — AI Study Coach & Hybrid RAG Evaluation Harness" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

**Knowledge Tracker** (`2026`) is a full-stack educational intelligence platform combining **Ebbinghaus memory-decay modeling**, a **Socratic AI Study Coach (Gemini AI)**, and a reproducible **Hybrid RAG Evaluation & Retrieval Benchmark Harness** comparing **TF-IDF**, **Okapi BM25**, **Dense FAISS (`IndexFlatIP`)**, **Reciprocal Rank Fusion (RRF)**, and **Two-Stage Reranking**.

---

## System Architecture

```mermaid
flowchart LR
    UI["React + Vite SPA (Study Dashboard & Chat)"] --> API["FastAPI REST Layer (/api/auth, /retention, /risk, /recommendations)"]
    API --> DB[("SQLite Database (Users, Study Profiles, History)")]
    API --> ENG["Analytics Engine (Ebbinghaus Decay + Risk + Ranking)"]
    API --> RAG["Hybrid RAG Pipeline (Okapi BM25 + FAISS IndexFlatIP -> RRF -> Reranker)"]
    RAG --> AI["Gemini AI (Socratic Study Coach)"]
    RAG --> EVAL["IR Eval Harness (Recall@k, MRR@10, NDCG@10, Chunk Ablation)"]
    AI --> UI
```

---

## Hybrid RAG Evaluation & Retrieval Benchmarks (`backend/rag_eval/`)

Benchmarked across **60 Computer Science & AI study passages** and **35 labeled queries** (exact terminology, zero-jargon paraphrases, and multi-concept synthesis) using real **FAISS `IndexFlatIP`** cosine indexing:

| Retriever Pipeline | Recall@1 | Recall@5 | Paraphrase R@5 | MRR@10 | NDCG@10 | MAP@10 | p95 Latency |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| TF-IDF Baseline | 0.7905 | 0.9286 | 0.8333 | 0.9286 | 0.9167 | 0.8974 | 0.33 ms |
| Okapi BM25 ($k_1=1.5, b=0.75$) | 0.8048 | 0.9429 | 0.8667 | 0.9255 | 0.9237 | 0.9054 | **0.05 ms** |
| Dense FAISS (`IndexFlatIP`) | 0.8048 | **0.9571** | **0.9000** | 0.9417 | **0.9497** | 0.9278 | 0.82 ms |
| Hybrid RRF (BM25 + FAISS) | 0.8048 | 0.9429 | 0.8667 | 0.9333 | 0.9385 | 0.9223 | 0.88 ms |
| **Hybrid RRF + Two-Stage Reranker** | **0.8333** | 0.9429 | 0.8667 | **0.9469** | 0.9483 | **0.9358** | 1.60 ms |

### Chunk-Size Ablation Study (Hybrid RRF)

| Chunk Size / Overlap | Total Chunks | Recall@5 | MRR@10 | NDCG@10 | Observation |
| :--- | ---: | ---: | ---: | ---: | :--- |
| `128 chars / 24` | 120 | 0.9429 | 0.9064 | 0.9221 | Over-fragmenting mid-concept lowers top-1 rank quality |
| **`256 chars / 48`** | 60 | **0.9429** | **0.9333** | **0.9385** | Best balance of semantic context preservation and rank quality |
| `512 chars / 64` | 60 | 0.9429 | 0.9333 | 0.9385 | Stable plateau for concise study notes |

<div class="row justify-content-sm-center my-4">
  <div class="col-sm-12">
    {% include figure.liquid path="assets/img/projects/rag_eval_benchmark.png" title="Knowledge Tracker Hybrid RAG Retrieval & Latency Benchmark" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

---

## Ebbinghaus Memory Decay & Risk Engine

Implemented in `backend/analytics/retention.py`, `risk_engine.py`, and `recommendation.py` — verified by **26 / 26 passing Pytest tests** (`test_api`, `test_auth`, `test_retention`, `test_risk`, `test_recommendation`, `test_rag_eval`):

$$
R = \operatorname{clamp}_{[10,100]}\!\left(\text{BaseScore} \times r_{\text{daily}}^{\Delta t}\right), \qquad \text{ForgetRisk} = 100 - R
$$

```python
def calculate_retention(quiz_score, confidence, revision_count, difficulty="Medium", days_since_last_study=0):
    base_score = min(100.0, max(10.0, float(quiz_score or 0) * 0.6 + float(confidence or 0) * 8))
    base_rate = {"Easy": 0.95, "Hard": 0.85}.get(str(difficulty).capitalize(), 0.90)
    rev_count = max(0, int(revision_count or 0))
    daily_retention_rate = base_rate + (1.0 - base_rate) * (1.0 - 1.0 / (1.0 + rev_count * 0.5))
    return min(100, max(10, round(base_score * (daily_retention_rate ** max(0, int(days_since_last_study or 0))))))
```

---

## Technology Stack & Repository

`Python` · `FastAPI` · `React` · `SQLite` · `Gemini AI` · `FAISS` · `Okapi BM25` · `Reciprocal Rank Fusion` · `scikit-learn` · `Pytest` · `GitHub Actions CI`

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-start align-items-center mt-3">
  {% include repository/repo.liquid repository="naitik-cs/knowledge-tracker" %}
</div>
