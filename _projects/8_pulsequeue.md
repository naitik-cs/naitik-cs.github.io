---
layout: page
title: PulseQueue — Distributed Rate Limiter & Job Queue
description: FastAPI + Redis 7 Lua microservice achieving 25.7k req/s direct Redis Lua (0 overshoot / 32 threads), 568 req/s end-to-end FastAPI HTTP, atomic idempotent job enqueue (10.5k jobs/s), visibility-timeout leases, and Prometheus metrics.
img: assets/img/projects/pulsequeue.jpg
importance: 2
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

**PulseQueue** is a distributed rate-limiting and fault-tolerant background job-processing service built with **FastAPI**, **Redis 7 Lua scripts (`EVALSHA`)**, **Prometheus**, and **Docker Compose**. Every state transition — token refill, sliding-window pruning, idempotent enqueue, visibility-leased dequeue, and delayed retry promotion — executes atomically inside Redis Lua to eliminate multi-replica race conditions and clock-skew drift.

---

## Distributed System Architecture

```mermaid
flowchart LR
    CLIENTS["API Clients (Idempotency-Key + Traffic)"] --> API["FastAPI Service (/ratelimit/check, /jobs, /metrics)"]
    API -->|"Atomic EVALSHA + Redis TIME"| LUA["Redis 7 Lua Limiters (Token Bucket & Sliding Window)"]
    API -->|"enqueue_job.lua (SET NX + SET + RPUSH)"| READY["Ready Queue (pq:jobs:ready)"]
    READY -->|"dequeue_job.lua (Lease Deadline)"| PROC["Active Processing ZSET (Visibility Timeout)"]
    PROC --> WORKER["Worker Loop (app/worker.py) + Stale Lease Reaper"]
    WORKER -->|"Failure < max_retries"| DELAY["Delayed Retry ZSET (Backoff + Jitter)"]
    DELAY -->|"promote_retries.lua"| READY
    WORKER -->|"Retries exhausted"| DLQ["Dead-Letter Queue (pq:jobs:dlq) + /dlq/replay"]
    API --> PROM["Prometheus (/metrics Counters & Histograms)"]
```

---

## Measured Benchmarks (Live Redis 7)

Direct Redis Lua client benchmarks are reported separately from full FastAPI HTTP endpoint throughput so application-layer serialization overhead is completely transparent (`benchmarks/load_bench.py`):

<div class="table-wrap" markdown="1">

| Benchmark Layer | Throughput | p50 Latency | p99 Latency | Scope & Verification |
| :--- | ---: | ---: | ---: | :--- |
| **Direct Redis Lua — Token Bucket (16 threads)** | **25,685 req/s** | 0.479 ms | 2.242 ms | `23,047 req/s` (`0.538 ms` p99) at 4 threads; **0 overshoot** (`250 / 250`, 32 threads) |
| **Direct Redis Lua — Sliding Window (16 threads)** | **23,091 req/s** | 0.514 ms | 2.467 ms | `17,939 req/s` (`0.719 ms` p99) at 4 threads; **0 overshoot** (`250 / 250`, 32 threads) |
| **Full FastAPI HTTP (`POST /api/v1/ratelimit/check`)** | **568 req/s** | 1.651 ms | 3.284 ms | Single-client in-process ASGI `TestClient` + Pydantic + Redis Lua + Prometheus |
| **Atomic Lua Idempotent Enqueue (3,000 jobs)** | **10,535 jobs/s** | 0.089 ms | 0.179 ms | Single-round-trip `enqueue_job.lua` (`SET NX` + `SET` + `RPUSH`) |
| **Worker Job Processing (3,000 jobs, 1 worker)** | **1,807 jobs/s** | 0.543 ms | 0.898 ms | Single-threaded loop, no-op handler, `dequeue_job.lua` + `ack` |

</div>

<div class="row justify-content-sm-center my-4">
  <div class="col-sm-12">
    {% include figure.liquid path="assets/img/projects/pulsequeue_benchmark.png" title="PulseQueue Direct Redis Lua Scaling & Full FastAPI HTTP Latency" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

---

## Reliability Guarantees & Concurrency Fixes

1. **Server-Time Atomic Throttling (`lua/token_bucket.lua`, `lua/sliding_window.lua`):** Both scripts default to Redis `TIME` with monotonic timestamp guards so NTP clock skew across stateless API replicas cannot grant free tokens or corrupt rolling windows (`test_zero_overshoot_under_concurrency`).
2. **Single-RTT Atomic Idempotent Enqueue (`lua/enqueue_job.lua`):** Combines `SET ... NX EX`, job JSON payload `SET`, and `RPUSH` into one Lua call — eliminating both the concurrent check-then-enqueue race (`test_concurrent_idempotency_and_visibility_timeout_reaper`) and two extra Redis network round trips (raising enqueue throughput from 4.05k to **10.5k jobs/s**).
3. **Crash-Resilient Visibility Leases (`lua/dequeue_job.lua`, `lua/promote_retries.lua`):** Dequeuing atomically leases a job into `pq:jobs:processing` with an expiration score; if a worker dies before `ack()`, `reclaim_stale_processing()` returns expired leases to `ready` while `promote_retries.lua` promotes due retries atomically without double-delivery.
4. **Prometheus Observability (`app/metrics.py`):** Exposes `/metrics` counters and latency histograms (`pulsequeue_rate_limit_decisions_total`, `pulsequeue_rate_limit_latency_seconds`, `pulsequeue_jobs_enqueued_total`, `pulsequeue_dlq_replayed_total`).

## Known Limitations & Production Trade-Offs

- **Client-Side GIL & Single-Process Scaling:** Notice the minor throughput dip at 8 Python client threads (`20.7k` vs `23.0k` at 4 threads) before recovering at 16 threads — driven by CPython GIL scheduling contention across threads sharing one process; horizontal scaling uses multiple Uvicorn worker processes (`--workers N`).
- **Lease Fencing & Poison-Pill Reclaim:** `reclaim_stale_processing()` currently re-enqueues expired leases without checking `attempts >= max_retries` (so a poison-pill job that crashes the worker process can loop indefinitely), and `ack()` does not validate a monotonic lease fencing token against a stalled worker waking up late — both are straightforward next hardening steps in Lua.
- **Redis Persistence vs. Durability:** Default in-memory Redis relies on AOF (`appendfsync everysec`) for crash survival; strictly durable financial queues would pair Redis hot-path dispatch with transactional Postgres outbox storage.

---

## Technology Stack & Source Code

`Python` · `FastAPI` · `Redis 7` · `Lua (EVALSHA)` · `Prometheus` · `Docker Compose` · `Pytest` · `GitHub Actions CI`

- **Source Code & Docker Stack:** [github.com/naitik-cs/Projects/tree/main/pulsequeue](https://github.com/naitik-cs/Projects/tree/main/pulsequeue)
