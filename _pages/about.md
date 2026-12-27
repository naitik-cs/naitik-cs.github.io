---
layout: about
title: about
permalink: /
subtitle: B.Tech Computer Science &amp; Engineering &middot; Institute of Engineering and Technology (IET), MLSU

profile:
  align: right
  image: naitik_profile.jpg
  image_circular: true
  more_info: >
    <p><strong>IET, MLSU</strong> (2024 &ndash; 2028)</p>
    <p><a href="mailto:naitiksharma6159@gmail.com">naitiksharma6159@gmail.com</a></p>
    <p>+91-7426880340</p>
    <p><a href="https://github.com/naitik-cs">github.com/naitik-cs</a></p>
    <p><a href="https://www.linkedin.com/in/naitik-sharma-659708355/">LinkedIn</a></p>

selected_papers: false
social: true

announcements:
  enabled: true
  scrollable: false
  limit: 5

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

I am a Computer Science and Engineering undergraduate at the **Institute of Engineering and Technology (IET), Mohanlal Sukhadia University (MLSU)** (Class of 2028) focused on **Systems Engineering (C++17)**, **Distributed Backends (FastAPI, Redis, Docker)**, **Data Structures & Algorithms**, and **Applied AI / Information Retrieval (FAISS, BM25, RAG)**.

I love building benchmark-driven, real-world software systems from first principles:

- [**LSM-KV**](/projects/7_lsm_kv/) — Crash-safe **C++17 LSM-Tree storage engine** (`765k writes/s`, CRC32 WAL crash recovery, Bloom filters eliminating **99.3% disk reads / 25.6× speedup**, LRU cache, and SSTable compaction).
- [**PulseQueue**](/projects/8_pulsequeue/) — Distributed **FastAPI + Redis Lua** rate limiter (**22.1k req/s**, **0 overshoot** across 32 concurrent threads) and fault-tolerant idempotent job queue with exponential backoff, DLQ replay, and Prometheus metrics.
- [**OSM Route Engine**](/projects/9_osm_route_engine/) — **C++17** road-network shortest-path engine (Dijkstra, Bidirectional Dijkstra, A\* Haversine) benchmarked on **real Udaipur OpenStreetMap roads** (`0.08 ms`, **3.63× fewer explored nodes**) and a **102K-node city graph**, complete with a [**live interactive map demo**](/assets/demos/osm-route-engine/).
- [**Knowledge Tracker + RAG Eval**](/projects/1_knowledge_tracker/) — AI Socratic study coach, Ebbinghaus decay predictor, and **Hybrid RAG Evaluation Harness** (BM25 + FAISS `IndexFlatIP` + RRF + Reranker achieving **0.947 MRR@10** across 60 CS passages / 35 queries).
- [**Blueprint Library**](/projects/5_blueprint_library/) — Production-ready **FastAPI + React 19** digital publishing platform (26 REST endpoints, 27/27 tests, JWT RBAC paywall, Admin CMS, Docker & CI).

Previously, I worked as a **Python Programming Intern at CodSoft** (2024). Explore all 9 projects on my [Projects](/projects/) page, inspect my [GitHub Repositories](/repositories/), or view and download my full [CV / Resume](/cv/).
