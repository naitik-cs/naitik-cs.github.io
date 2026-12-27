---
layout: page
title: VanDrishti
description: AI-powered forest intelligence platform combining RGB computer-vision tree enumeration, Dijkstra field path planning, and NASA FIRMS satellite fire & degradation monitoring (2026).
img: assets/img/projects/vandrishti.jpg
importance: 2
category: AI
mermaid:
  enabled: true
  zoomable: true
---

<div class="row justify-content-sm-center mb-4">
  <div class="col-sm-12">
    {% include figure.liquid loading="eager" path="assets/img/projects/vandrishti.jpg" title="VanDrishti — AI-Powered Forest Intelligence Platform" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

**VanDrishti** (`2026`) is an AI-powered environmental monitoring and forest site-assessment platform designed to bridge **aerial RGB computer vision**, **graph-based route optimization**, and **satellite wildfire/degradation telemetry** into a single decision-support workflow.

> **Problem Statement:** Manual forest surveys are slow, expensive, and hazardous across dense or fire-prone terrain. VanDrishti automates canopy enumeration, plots low-cost traversal paths for field teams, and flags active fire hotspots and canopy degradation risk using satellite imagery.

---

## Intelligence Pipeline Architecture

```mermaid
flowchart TD
    RGB["Aerial / Site RGB Imagery"] --> CV["Computer Vision Engine (Tree Detection & Enumeration)"]
    SAT["Satellite Imagery + NASA FIRMS Feed"] --> FIRE["Fire Hotspot Detection & Degradation-Risk Analyzer"]
    CV --> GRAPH["Spatial Terrain & Node Graph Builder"]
    FIRE --> GRAPH
    GRAPH --> DIJK["Shortest-Path Optimizer (Dijkstra's Algorithm)"]
    CV --> DASH["Forest Site Assessment Report & Monitoring Dashboard"]
    FIRE --> DASH
    DIJK --> DASH
```

---

## Core Technical Capabilities

### 1. Computer-Vision Tree Detection & Enumeration
- Processes RGB site imagery to identify individual tree canopies and generate automated tree counts across target forest plots.
- Replaces error-prone manual sampling with repeatable spatial canopy assessment metrics.

### 2. Graph-Based Optimal Field Path Planning
- Models forest checkpoints, survey zones, and terrain traversal costs as a weighted graph $G = (V, E, w)$.
- Applies **Dijkstra's shortest-path algorithm** ($O((V + E) \log V)$ with a priority queue) to compute optimal minimum-cost routes for forestry field teams navigating between inspection sites while avoiding high-risk zones.

### 3. Wildfire & Degradation-Risk Monitoring (NASA FIRMS)
- Integrates **NASA FIRMS** (Fire Information for Resource Management System) active thermal anomaly data for timely forest fire detection.
- Pairs active fire proximity with satellite-imagery analysis to evaluate environmental degradation risk and prioritize conservation intervention.

---

## System Breakdown

| Module | Approach & Inputs | Output |
| :--- | :--- | :--- |
| **Tree Enumeration** | Computer vision detection over RGB imagery | Detected canopy locations & total tree count |
| **Field Path Planning** | Weighted terrain graph + Dijkstra's shortest-path algorithm | Minimum-cost optimal survey routes |
| **Fire Monitoring** | NASA FIRMS thermal/fire-hotspot feeds | Real-time active fire alerts & proximity signals |
| **Degradation Analysis** | Multi-signal satellite imagery assessment | Site-level forest degradation-risk indicators |

---

## Technology Stack

`Python` · `Computer Vision` · `Graph Algorithms (Dijkstra's)` · `NASA FIRMS API / Data` · `Satellite Imagery Analysis` · `Environmental Intelligence`
