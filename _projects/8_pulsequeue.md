---
layout: page
title: PulseQueue — Distributed Rate Limiter & Job Queue
description: FastAPI + Redis Lua (EVALSHA) microservice hitting 22.1k req/s Token Bucket & 18.2k req/s Sliding Window with 0 concurrency overshoot, idempotent jobs, exponential backoff, DLQ replay & Prometheus metrics (2026).
img: assets/img/projects/pulsequeue.jpg
importance: 2
category: Systems
github: https://github.com/naitik-cs/Projects/tree/main/pulsequeue
mermaid:
  enabled: true
  zoomable: true
---

<div class="row justify-content-sm-center mb-4">
  <div class="col-sm-12">
    {% include figure.liquid loading="eager" path="assets/img/projects/pulsequeue.jpg" title="PulseQueue — Distributed Rate Limiter & Fault-Tolerant Job Queue" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

**PulseQueue** (`2026`) is a production-pattern distributed backend service built with **FastAPI**, **Redis 7 Lua scripts**, **Prometheus**, and **Docker Compose**. It solves two classic high-scale infrastructure challenges: **race-free distributed traffic throttling** across stateless API replicas and **fault-tolerant, idempotent background task execution**.

---

## Distributed System Architecture

```mermaid
flowchart LR
    CLIENTS["API Clients (Idempotency-Key + Traffic)"] --> API["FastAPI Replicas (/ratelimit/check, /jobs, /metrics)"]
    API -->|"Atomic EVALSHA"| LUA["Redis 7 Lua Scripts (Token Bucket & Sliding Window)"]
    API -->|"SET NX Dedup + RPUSH"| READY["Redis Ready Queue (pq:jobs:ready)"]
    READY --> WORKER["Worker Pool (app/worker.py)"]
    WORKER -->|"Failure < max_retries"| DELAY["Delayed Retry ZSET (Exponential Backoff + Jitter)"]
    DELAY -->|"Due jobs promoted"| READY
    WORKER -->|"Retries exhausted"| DLQ["Dead-Letter Queue (pq:jobs:dlq) + /dlq/replay"]
    API --> PROM["Prometheus (/metrics Counters & Histograms)"]
```

---

## Measured Benchmarks (Live Redis 7, Multi-Threaded Load Test)

Tested against a live `redis:7-alpine` instance via `benchmarks/load_bench.py` and verified under 32-thread race-condition stress tests:

| Benchmark | Peak Throughput | p50 Latency | p99 Latency | Reliability / Accuracy |
| :--- | ---: | ---: | ---: | :--- |
| **Atomic Token Bucket (4 workers)** | **22,130 req/s** | 0.150 ms | 0.561 ms | **0 overshoot** (`250 / 250` across 32 threads) |
| **Atomic Sliding Window Log (16 workers)** | **18,245 req/s** | 0.695 ms | 2.687 ms | **0 overshoot** (`250 / 250` across 32 threads) |
| **Idempotent Job Enqueue (3,000 jobs)** | **4,050 jobs/s** | 0.233 ms | 0.509 ms | 100% deduplicated via atomic `SET NX` |
| **End-to-End Job Processing (3,000 jobs)** | **2,016 jobs/s** | 0.470 ms | 0.893 ms | Exponential backoff + DLQ replay verified |

<div class="row justify-content-sm-center my-4">
  <div class="col-sm-12">
    {% include figure.liquid path="assets/img/projects/pulsequeue_benchmark.png" title="PulseQueue Concurrency Throughput & Latency Benchmarks" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

---

## Core Engineering Patterns

1. **Zero-Overshoot Atomic Lua Throttling (`lua/token_bucket.lua`, `lua/sliding_window.lua`):** Read-modify-write checks execute inside single-threaded Redis Lua via `EVALSHA`, eliminating TOCTOU race conditions when dozens of workers hit the same hot client key simultaneously (`test_zero_overshoot_under_concurrency`).
2. **Idempotent Job Ingestion (`app/queue.py`):** Honors client `Idempotency-Key` headers backed by atomic `SET ... NX EX` keys so network retries never enqueue duplicate work.
3. **Exponential Backoff with Jitter & DLQ Replay:** Failed tasks are scheduled into a Redis Sorted Set (`ZADD`) with $\text{base} \times 2^{\text{attempt}-1} + \text{jitter}$ delay; tasks exhausting `max_retries` move to `pq:jobs:dlq` and can be inspected and replayed via `POST /api/v1/dlq/replay`.
4. **Prometheus Observability (`app/metrics.py`):** Exposes `/metrics` with `pulsequeue_rate_limit_decisions_total`, `pulsequeue_rate_limit_latency_seconds`, `pulsequeue_jobs_enqueued_total`, and `pulsequeue_dlq_replayed_total`.

---

## Technology Stack & Source Code

`Python` · `FastAPI` · `Redis 7` · `Lua (EVALSHA)` · `Prometheus` · `Docker Compose` · `Pytest` · `GitHub Actions CI`

- **Source Code & Docker Stack:** [github.com/naitik-cs/Projects/tree/main/pulsequeue](https://github.com/naitik-cs/Projects/tree/main/pulsequeue)
