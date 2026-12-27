---
layout: page
title: Projects
permalink: /projects/
description: Five CI-verified engineering projects across C++17 systems, Redis Lua distributed backends, graph routing, offline IR evaluation, and full-stack publishing — each with architecture diagrams, reproducible benchmarks, and source code.
nav: true
nav_order: 1
horizontal: false
---

<!-- pages/projects.md -->
<div class="projects">
  {% assign sorted_projects = site.projects | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
