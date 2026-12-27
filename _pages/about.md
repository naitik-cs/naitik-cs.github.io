---
layout: about
title: About
permalink: /
subtitle: B.Tech Computer Science &amp; Engineering (Class of 2028) &middot; Seeking Summer 2027 SWE Internships

profile:
  align: right
  image: naitik_profile.jpg
  image_circular: true
  more_info: >
    <p><strong>IET, MLSU</strong> &middot; Expected May 2028</p>
    <p>Udaipur, India &middot; Open to Relocation</p>
    <p><a href="mailto:naitiksharma6159@gmail.com">naitiksharma6159@gmail.com</a></p>
    <p><a href="https://github.com/naitik-cs">GitHub</a> &middot; <a href="https://www.linkedin.com/in/naitik-sharma-659708355/">LinkedIn</a></p>

selected_papers: false
social: true

announcements:
  enabled: false
  scrollable: false
  limit: 5

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

I am a Computer Science and Engineering undergraduate at the **Institute of Engineering and Technology (IET), Mohanlal Sukhadia University (MLSU)** (Aug 2024 – May 2028) focused on **Systems Engineering (C++17)**, **Distributed Backends (FastAPI, Redis Lua, Docker)**, **Graph Algorithms**, and **Information Retrieval (FAISS, BM25)**.

I build software from first principles and verify claims with reproducible benchmarks and automated CI — spanning a POSIX *fsync*-tested LSM-Tree storage engine, a race-free Redis Lua rate limiter and visibility-leased job queue, an offline FAISS/BM25 IR evaluation harness, and a real-scale OpenStreetMap road-network router.

<div class="cta-row">
  <a href="/projects/" class="cta-btn cta-btn-primary"><i class="fa-solid fa-layer-group"></i> Explore 6 Projects</a>
  <a href="/assets/pdf/Naitik_Sharma_Resume.pdf" target="_blank" rel="noopener noreferrer" class="cta-btn cta-btn-secondary"><i class="fa-solid fa-file-pdf"></i> Resume (PDF)</a>
  <a href="/assets/demos/osm-route-engine/" target="_blank" rel="noopener noreferrer" class="cta-btn cta-btn-secondary"><i class="fa-solid fa-map-location-dot"></i> Live Udaipur Map Demo</a>
</div>

<div style="clear: both;"></div>

## Selected Engineering Projects

<div class="table-wrap" markdown="1">

| Project | Domain & Stack | Measured Benchmark / Verification |
| :--- | :--- | :--- |
| [**LSM-KV**](/projects/7_lsm_kv/) | Systems &middot; C++17, POSIX WAL, Bloom Filters | **512k buffered / 4.5k fsync writes/s**, **99.3% disk reads eliminated** (25.5× speedup), **50% space reclaimed** |
| [**PulseQueue**](/projects/8_pulsequeue/) | Distributed Backend &middot; FastAPI, Redis 7 Lua, Prometheus | **25.7k req/s** Redis Lua (**0 overshoot** / 32 threads), **568 req/s** FastAPI HTTP, **10.5k jobs/s** atomic enqueue |
| [**OSM Route Engine**](/projects/9_osm_route_engine/) | Graph Algorithms &middot; C++17, Dijkstra, A\*, Leaflet | **0.06 ms** avg & **3.76× fewer nodes** (1.99× faster) on real Udaipur OSM; **6.11 ms** on 102K synthetic grid |
| [**Knowledge Tracker + IR Eval**](/projects/1_knowledge_tracker/) | Applied AI / IR &middot; FastAPI, React, FAISS, BM25, Gemini | **0.971 MRR@10** & **0.833 Recall@1** (Hybrid RRF, 0.82 ms p95) on 60 CS notes / 35 queries; **26/26** tests in CI |
| [**Blueprint Library**](/projects/5_blueprint_library/) | Full-Stack &middot; FastAPI, React 19, SQLAlchemy 2.0, Docker | **26 REST endpoints**, **27/27** passing tests, JWT/bcrypt RBAC paywall, Admin CMS & dual-job CI |
| [**JARVIS AI**](/projects/10_jarvis_ai/) | Applied AI / Voice &middot; Python, Ollama (Llama 3.2), Whisper, aiohttp | Local-first Windows voice assistant, **12 allowlisted tools** (0 `shell=True`), loopback WS HUD, **111 tests** |

</div>
