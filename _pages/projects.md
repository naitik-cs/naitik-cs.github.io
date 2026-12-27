---
layout: page
title: projects
permalink: /projects/
description: Engineering deep dives across Systems & Distributed Backend, Applied AI & RAG, Full-Stack Web Platforms, and Algorithms & DSA — complete with real measured benchmarks, Mermaid architecture diagrams, live demos, and source code.
nav: true
nav_order: 1
display_categories: [Systems, AI, Full-Stack, DSA]
horizontal: false
---

<p class="mb-4">
  Jump to section:
  {% for category in page.display_categories %}
    <a href="#{{ category }}" class="badge rounded-pill font-weight-normal mr-2 px-3 py-2" style="background-color: var(--global-theme-color); color: #fff; text-decoration: none;">{{ category }}</a>
  {% endfor %}
</p>

<!-- pages/projects.md -->
<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{{ category }}</h2>
  </a>
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal %}
  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}

{% else %}

<!-- Display projects without categories -->

{% assign sorted_projects = site.projects | sort: "importance" %}

  <!-- Generate cards for each project -->

{% if page.horizontal %}

  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>
