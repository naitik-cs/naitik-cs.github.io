---
layout: page
title: Knowledge Tracker + IR Eval Harness
description: Full-stack Ebbinghaus memory-decay study platform (React, FastAPI, SQLite, Gemini AI, 26/26 CI tests) paired with a standalone offline IR benchmark (TF-IDF, Okapi BM25, LSA+FAISS, Hybrid RRF — 0.971 MRR@10, real chunk-size ablations).
img: assets/img/projects/knowledge_tracker.jpg
importance: 4
github: https://github.com/naitik-cs/knowledge-tracker
mermaid:
  enabled: true
  zoomable: true
---

<div class="row justify-content-sm-center mb-4">
  <div class="col-sm-12">
    {% include figure.liquid loading="eager" path="assets/img/projects/knowledge_tracker.jpg" title="Knowledge Tracker — AI Study Coach & Offline IR Evaluation Harness" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

**Knowledge Tracker** consists of two clearly decoupled modules in one CI-tested repository: (1) a full-stack **learning analytics web application** combining Ebbinghaus memory-decay modeling with a Gemini AI Socratic study coach, and (2) a standalone **offline Information Retrieval (IR) evaluation harness** (`backend/rag_eval/`) benchmarking five lexical, dense LSA-FAISS, and hybrid retrieval pipelines with chunk-size ablations.

---

## Decoupled System Architecture

```mermaid
flowchart LR
    subgraph WebApp ["1. Learning Analytics Web App (Runtime)"]
        UI["React + Vite SPA"] --> API["FastAPI REST API (/api/auth, /retention, /risk, /recommendations)"]
        API --> DB[("SQLite DB (Users & Study History)")]
        API --> ENG["Ebbinghaus Decay & Risk Engine"]
        API --> AI["Gemini AI (Socratic Study Coach)"]
    end

    subgraph EvalSuite ["2. Standalone Offline IR Eval Harness (backend/rag_eval/)"]
        CORP["60 Multi-Sentence CS Passages + 35 Queries"] --> SPARSE["Okapi BM25 / TF-IDF"]
        CORP --> DENSE["LSA (TruncatedSVD) + FAISS IndexFlatIP"]
        SPARSE --> RRF["Hybrid RRF & Linear Reranker"]
        DENSE --> RRF
        RRF --> MET["Recall@k, MRR@10, NDCG@10, Chunk Ablation"]
    end
```

---

## Offline IR Evaluation Benchmarks (`backend/rag_eval/`)

Benchmarked across **60 multi-sentence CS study passages** (`avg 517 chars`) and **35 labeled queries** (exact terminology, conceptual paraphrases, and multi-concept synthesis) using **zero hand-crafted synonym expansion**. The dense baseline uses deterministic **LSA (`TruncatedSVD(48)` over word + character TF-IDF)** indexed with real **FAISS `IndexFlatIP`** so CI runs offline with zero external model weights; the encoder interface is designed to swap directly for neural sentence-transformers in production.

<div class="table-wrap" markdown="1">

| Retriever Pipeline | Recall@1 | Recall@5 | MRR@10 | NDCG@10 | MAP@10 | p95 Latency |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| TF-IDF Baseline | 0.7762 | 0.9714 | 0.9143 | 0.9232 | 0.9013 | 0.33 ms |
| Okapi BM25 ($k_1=1.5, b=0.75$) | 0.7762 | 0.9905 | 0.9262 | 0.9393 | 0.9135 | **0.05 ms** |
| LSA + FAISS (`IndexFlatIP`) | **0.8333** | **1.0000** | **0.9714** | **0.9738** | **0.9597** | 0.79 ms |
| **Hybrid RRF (BM25 + LSA-FAISS)** | **0.8333** | **1.0000** | **0.9714** | **0.9738** | **0.9597** | 0.82 ms |
| Hybrid RRF + Linear Reranker | 0.8048 | 1.0000 | 0.9524 | 0.9598 | 0.9406 | 1.14 ms |

</div>

### Chunk-Size Ablation Study (Hybrid RRF)

<div class="table-wrap" markdown="1">

| Chunk Size / Overlap | Total Chunks | Recall@5 | MRR@10 | NDCG@10 | Empirical Observation |
| :--- | ---: | ---: | ---: | ---: | :--- |
| `128 chars / 24` | 311 | 0.9571 | **0.9460** | 0.9414 | Aggressive splitting fragments multi-sentence context, reducing Recall@5 |
| `256 chars / 48` | 176 | **0.9905** | 0.9262 | 0.9395 | Restores high Recall@5 while cutting index size by 43% |
| **`512 chars / 64`** | 95 | **0.9905** | 0.9357 | **0.9446** | Strongest NDCG@10 and smallest index footprint for 1-paragraph notes |

</div>

<div class="row justify-content-sm-center my-4">
  <div class="col-sm-12">
    {% include figure.liquid path="assets/img/projects/rag_eval_benchmark.png" title="Knowledge Tracker Offline IR Retrieval Quality & Chunk-Size Ablation" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

### Honest Empirical Takeaways
- **LSA + FAISS & Hybrid RRF gains without leakage:** On this 60-passage corpus, **LSA + FAISS** alone reaches `0.9714` MRR@10 (`0.79 ms` p95) — lifting MRR@10 by **+0.057 (+5.7 pp)** over TF-IDF (`0.914`) and **+0.045 (+4.5 pp)** over Okapi BM25 (`0.926`). **Hybrid RRF** (`0.82 ms` p95) ties LSA + FAISS while preserving BM25's exact-identifier recall on out-of-vocabulary queries.
- **Why unlearned reranking regressed slightly (`0.952` vs `0.971`):** Reusing Stage-1 BM25 and FAISS scores inside a hand-weighted linear reranker over-weighted lexical term coverage relative to latent similarity, showing why production two-stage retrieval requires a **learned cross-encoder** trained on query-passage pairs.
- **Scale caveat:** 60 passages validates pipeline invariants and ablation mechanics deterministically in CI; production generalization requires larger benchmarks (e.g., BEIR / SciFact) with pretrained neural bi-encoders.

---

## Ebbinghaus Memory Decay & Risk Engine

Implemented in `backend/analytics/retention.py`, `risk_engine.py`, and `recommendation.py` — verified by **26 / 26 passing Pytest tests** in GitHub Actions CI:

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

`Python` · `FastAPI` · `React` · `SQLite` · `Gemini AI` · `FAISS` · `Okapi BM25` · `scikit-learn` · `Pytest` · `GitHub Actions CI`

- **Source Code & Evaluation Suite:** [github.com/naitik-cs/knowledge-tracker](https://github.com/naitik-cs/knowledge-tracker)
