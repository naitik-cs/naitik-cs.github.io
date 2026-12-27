---
layout: page
title: Projects
permalink: /projects/
description: Six engineering projects across C++17 systems, Redis Lua distributed backends, graph routing, offline IR evaluation, full-stack publishing, and local-first voice AI — each with architecture diagrams and source code.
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
