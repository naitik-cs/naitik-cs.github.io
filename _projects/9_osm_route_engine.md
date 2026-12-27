---
layout: page
title: OSM Route Engine (C++17 + Live Map)
description: C++17 shortest-path engine comparing Dijkstra, Bidirectional Dijkstra, and A* (cached Haversine) on real OpenStreetMap Udaipur roads (3.76× fewer nodes, 1.99× faster, 0.06 ms) and a 102K synthetic grid, with an interactive Leaflet demo.
img: assets/img/projects/osm_real_map.jpeg
importance: 3
github: https://github.com/naitik-cs/Projects/tree/main/osm-route-engine
mermaid:
  enabled: true
  zoomable: true
---

<div class="row justify-content-sm-center mb-3">
  <div class="col-sm-12">
    {% include figure.liquid loading="eager" path="assets/img/projects/osm_real_map.jpeg" title="OSM Route Engine — Live Interactive Udaipur Road-Network Visualizer" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

<div class="cta-row">
  <a href="/assets/demos/osm-route-engine/" target="_blank" rel="noopener noreferrer" class="cta-btn cta-btn-primary">
    <i class="fa-solid fa-map-location-dot"></i> Launch Live Interactive Udaipur Map Demo
  </a>
  <a href="https://github.com/naitik-cs/Projects/tree/main/osm-route-engine" target="_blank" rel="noopener noreferrer" class="cta-btn cta-btn-secondary">
    <i class="fa-brands fa-github"></i> View C++17 Source
  </a>
</div>

**OSM Route Engine** evaluates shortest-path routing algorithms on **real OpenStreetMap road geometry** (5,447 intersections / 12,222 edges extracted around Udaipur, Rajasthan) alongside a **synthetic 320×320 jittered urban grid (102,400 nodes / 426,822 edges)** in compiled **C++17 (`-O3`)**, paired with a browser-based Leaflet visualizer.

---

## Routing Engine Pipeline

```mermaid
flowchart LR
    OSM["Overpass OpenStreetMap Extract (Udaipur)"] --> CONV["Graph Builder (Largest Connected Component + Haversine Weights)"]
    CONV --> GRAPH["Forward & Reverse Adjacency Lists (C++17)"]
    GRAPH --> D["Standard Dijkstra (Binary Min-Heap)"]
    GRAPH --> BD["Bidirectional Dijkstra (Exact Stopping Condition)"]
    GRAPH --> AS["A* Search (Per-Query Cached Haversine Heuristic)"]
    CONV --> WEB["Interactive Leaflet Visualizer (Live Demo)"]
```

---

## Measured Benchmarks (`g++ -std=c++17 -O3`)

All three algorithms are unit-tested (`tests/test_router.cpp`) to verify **exact shortest-path equivalence (`< 1e-6 m` floating-point tolerance)** across 50 randomized origin-destination pairs plus self-route and disconnected-component edge cases:

<div class="table-wrap" markdown="1">

| Road Network | Algorithm | Avg Nodes Explored | Avg Latency | p95 Latency | Search Reduction / Speedup |
| :--- | :--- | ---: | ---: | ---: | :--- |
| **Real Udaipur OSM** (5,447 nodes / 12,222 edges, 100q) | Standard Dijkstra | 2,645 | 0.12 ms | 0.25 ms | 1.00× |
| **Real Udaipur OSM** (5,447 nodes / 12,222 edges, 100q) | Bidirectional Dijkstra | 1,696 | 0.09 ms | 0.19 ms | 1.56× fewer (**1.34× faster**) |
| **Real Udaipur OSM** (5,447 nodes / 12,222 edges, 100q) | **A\* (Cached Haversine)** | **704** | **0.06 ms** | **0.20 ms** | **3.76× fewer (1.99× faster)** |
| **Synthetic 102K Grid** (102,400 nodes / 426,822 edges, 60q) | Standard Dijkstra | 76,335 | 6.95 ms | 9.90 ms | 1.00× |
| **Synthetic 102K Grid** (102,400 nodes / 426,822 edges, 60q) | Bidirectional Dijkstra | 64,861 | 7.72 ms | 10.68 ms | 1.18× fewer (`0.90×`, dual-heap overhead) |
| **Synthetic 102K Grid** (102,400 nodes / 426,822 edges, 60q) | **A\* (Cached Haversine)** | **38,614** | **6.11 ms** | **11.23 ms** | **1.98× fewer (1.14× faster)** |

</div>

<div class="row justify-content-sm-center my-4">
  <div class="col-sm-12">
    {% include figure.liquid path="assets/img/projects/routing_benchmark.png" title="OSM Route Engine Benchmark Results on Udaipur OSM & 102K Synthetic Grid" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

### Key Algorithmic Findings & Modeling Scope

- **Why caching Haversine matters (and why 102K p95 still trails Dijkstra slightly):** Evaluating `sin`/`cos`/`atan2` on every relaxed neighbor adds significant CPU overhead; memoizing $h(v, t)$ per query vertex pushed A\* wall-clock speedup on Udaipur OSM to **1.99×** (`0.06 ms` avg). On worst-case diagonal 102K grid queries where A\* still visits over half the graph, paying first-visit trigonometric Haversine evaluations plus `h_cache` initialization leaves A\* p95 (`11.23 ms`) slightly above Dijkstra (`9.90 ms`) — an equirectangular flat-Earth projection would remove the trig cost.
- **Why real roads prune harder than grids (`3.76×` vs `1.98×`):** On an axis-aligned grid, true travel distance along diagonals is $\approx \sqrt{2}\times$ straight-line geodesic distance, weakening the admissible lower bound; real urban corridors and diagonal arterials align much more closely with straight-line Haversine distance. Conversely, Bidirectional Dijkstra's dual priority-queue bookkeeping outweighs its modest `1.18×` node reduction on the uniform 102K grid (`0.90×` wall-clock), whereas it wins (`1.34×`) on sparse real-world road graphs.
- **Graph Assumptions & Next Steps:** Road segments are currently modeled as an **undirected bidirectional graph** (OSM `oneway` tags and turn restrictions are not modeled). Scaling continental routing to sub-millisecond queries is the domain of **Contraction Hierarchies (CH)** or **ALT (A\* + Landmarks + Triangle Inequality)** preprocessing.

---

## Technology Stack, Live Demo & Source Code

`C++17` · `Dijkstra` · `Bidirectional Dijkstra` · `A* Search` · `Haversine Geodesic` · `OpenStreetMap` · `Leaflet.js` · `GitHub Actions CI`

- **Live Browser Demo:** [naitik-cs.github.io/assets/demos/osm-route-engine/](https://naitik-cs.github.io/assets/demos/osm-route-engine/)
- **Source Code & C++ Benchmarks:** [github.com/naitik-cs/Projects/tree/main/osm-route-engine](https://github.com/naitik-cs/Projects/tree/main/osm-route-engine)
