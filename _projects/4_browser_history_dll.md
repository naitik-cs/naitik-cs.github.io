---
layout: page
title: Browser History Management System
description: Pointer-based browser navigation simulator implementing O(1) visit, back, and forward session transitions using linked lists in Python (2025).
img: assets/img/projects/browser_history.jpg
importance: 6
category: DSA
github: https://github.com/naitik-cs/Projects
mermaid:
  enabled: true
  zoomable: true
---

<div class="row justify-content-sm-center mb-4">
  <div class="col-sm-12">
    {% include figure.liquid loading="eager" path="assets/img/projects/browser_history.jpg" title="Browser History Management System — Linked List Navigation Simulator" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

**Browser History Management System** (`2025`) is a clean Data Structures & Algorithms implementation in Python modeling how real web browsers track active pages, backward history, and forward navigation using linked nodes and pointer manipulation — without relying on built-in dynamic arrays.

---

## State-Transition Model

```mermaid
flowchart LR
    PREV["Back History Chain (previous)"] -->|"go_back() pops top"| CURR["Active Page (current)"]
    CURR -->|"go_back() pushes old current"| FWD["Forward History Chain (forward)"]
    FWD -->|"go_forward() pops top"| CURR
    CURR -->|"visit(new_url) archives current & resets forward"| NEW["New Active Node"]
```

---

## Algorithmic Design & Complexity Analysis

By separating session state into `previous`, `current`, and `forward` linked-node pointers, every core navigation action executes in constant time with zero element shifting:

| Operation | Behavior | Time Complexity | Space Complexity |
| :--- | :--- | :---: | :---: |
| `visit(url)` | Archives `current` onto `previous`, allocates new `node(url)` as `current`, invalidates stale forward path | $O(1)$ | $O(1)$ per visit |
| `go_back()` | Pushes `current` onto `forward` and advances `current` to the head of `previous` (guards empty history) | $O(1)$ | $O(1)$ |
| `go_forward()` | Pushes `current` onto `previous` and advances `current` to the head of `forward` (guards empty forward stack) | $O(1)$ | $O(1)$ |
| Total Session Memory | Linear in number of visited URLs $k$ | — | $O(k)$ |

---

## Code Spotlight: Core Navigation Operations

Excerpt from `browser using linked list.py`:

```python
class node:
    def __init__(self, url):
        self.url = url
        self.next = None

class browserhistory:
    def __init__(self):
        self.forward = None
        self.current = None
        self.previous = None

    def go_back(self):
        if not self.previous:
            print("No previous page")
            return
        temp = node(self.current.url)
        temp.next = self.forward
        self.forward = temp
        self.current = self.previous
        self.previous = self.previous.next

    def go_forward(self):
        if not self.forward:
            print("No forward page")
            return
        temp = node(self.current.url)
        temp.next = self.previous
        self.previous = temp
        self.current = self.forward
        self.forward = self.forward.next
```

---

## Concepts & Tools

`Python` · `Linked Lists` · `Doubly Linked / Dual-Stack Navigation` · `Pointer Manipulation` · `CLI`

---

## Repository

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-start align-items-center mt-3">
  {% include repository/repo.liquid repository="naitik-cs/Projects" %}
</div>
