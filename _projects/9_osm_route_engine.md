---
layout: page
title: OSM Route Engine (C++17 + Live Map)
description: High-speed C++17 shortest-path engine comparing Dijkstra, Bidirectional Dijkstra, and A* (Haversine) on real OpenStreetMap Udaipur roads (3.63× fewer nodes, 0.08 ms) and a 102K-node city graph, with a live Leaflet visualizer (2026).
img: assets/img/projects/osm_route_engine.jpg
importance: 7
category: DSA
github: https://github.com/naitik-cs/Projects/tree/main/osm-route-engine
mermaid:
  enabled: true
  zoomable: true
---

<div class="row justify-content-sm-center mb-3">
  <div class="col-sm-12">
    {% include figure.liquid loading="eager" path="assets/img/projects/osm_route_engine.jpg" title="OSM Route Engine — C++17 Shortest-Path Engine & Live Visualizer" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

<div class="mb-4">
  <a href="/assets/demos/osm-route-engine/" target="_blank" rel="noopener noreferrer" class="btn btn-sm font-weight-bold px-3 py-2" style="background-color: var(--global-theme-color); color: #fff; border-radius: 6px; text-decoration: none;">
    <i class="fa-solid fa-map-location-dot mr-1"></i> Launch Live Interactive Udaipur Map Demo
  </a>
</div>

**OSM Route Engine** (`2026`) scales graph shortest-path routing from textbook demos to **real OpenStreetMap urban road networks** (5,447 intersections / 12,222 directed edges extracted around Udaipur, Rajasthan) and **102,400-node / 426,822-edge city-scale benchmarks** in compiled **C++17 (`-O3`)**.

---

## Routing Engine Pipeline

```mermaid
flowchart LR
    OSM["Overpass OpenStreetMap Data (Udaipur Roads)"] --> CONV["Graph Converter (Largest Connected Component + Haversine Weights)"]
    CONV --> GRAPH["Forward & Reverse Adjacency Graph (C++17)"]
    GRAPH --> D["Standard Dijkstra (Min-Heap)"]
    GRAPH --> BD["Bidirectional Dijkstra (Exact Meeting Condition)"]
    GRAPH --> AS["A* Search (Admissible Haversine Heuristic)"]
    CONV --> WEB["Interactive Leaflet Web Visualizer (Live Demo)"]
```

---

## Measured Benchmarks (`g++ -std=c++17 -O3`)

All three algorithms are unit-tested (`tests/test_router.cpp`) to guarantee bit-for-bit identical shortest-path distances across 50 randomized origin-destination pairs:

| Road Network | Algorithm | Avg Nodes Explored | Avg Latency | p95 Latency | Search Reduction |
| :--- | :--- | ---: | ---: | ---: | ---: |
| **Real Udaipur OSM** (5,447 nodes / 12,222 edges) | Standard Dijkstra | 2,889 | 0.15 ms | 0.30 ms | 1.00× |
| **Real Udaipur OSM** (5,447 nodes / 12,222 edges) | Bidirectional Dijkstra | 2,022 | 0.12 ms | 0.21 ms | 1.43× fewer (1.31× faster) |
| **Real Udaipur OSM** (5,447 nodes / 12,222 edges) | **A\* (Haversine)** | **796** | **0.08 ms** | **0.22 ms** | **3.63× fewer (1.89× faster)** |
| **City Grid 102K** (102,400 nodes / 426,822 edges) | Standard Dijkstra | 75,174 | 7.51 ms | 10.74 ms | 1.00× |
| **City Grid 102K** (102,400 nodes / 426,822 edges) | Bidirectional Dijkstra | 63,456 | 7.91 ms | 11.35 ms | 1.18× fewer |
| **City Grid 102K** (102,400 nodes / 426,822 edges) | **A\* (Haversine)** | **35,152** | **6.21 ms** | **12.86 ms** | **2.14× fewer (1.21× faster)** |

<div class="row justify-content-sm-center my-4">
  <div class="col-sm-12">
    {% include figure.liquid path="assets/img/projects/routing_benchmark.png" title="OSM Route Engine Benchmark Results" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

### Key Algorithmic Observation
- **Why A\* achieves a larger pruning factor on real Udaipur roads (`3.63×`) than on a Manhattan grid (`2.14×`):** On an axis-aligned grid, true road length along diagonals is $\approx \sqrt{2}\times$ the straight-line Haversine lower bound, loosening the admissible heuristic; on real organic city streets with diagonal arterials, straight-line geodesic distance tightly approximates road distance and prunes search much more aggressively.

---

## Technology Stack, Live Demo & Source Code

`C++17` · `Dijkstra` · `Bidirectional Dijkstra` · `A* Search` · `Haversine Geodesic` · `OpenStreetMap` · `Leaflet.js` · `GitHub Actions CI`

- **Live Browser Demo:** [naitik-cs.github.io/assets/demos/osm-route-engine/](https://naitik-cs.github.io/assets/demos/osm-route-engine/)
- **Source Code & C++ Benchmarks:** [github.com/naitik-cs/Projects/tree/main/osm-route-engine](https://github.com/naitik-cs/Projects/tree/main/osm-route-engine)
