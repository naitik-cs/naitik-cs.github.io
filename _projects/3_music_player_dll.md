---
layout: page
title: Music Player (Doubly Linked List)
description: Custom O(1) Doubly Linked List playlist engine in Python extended into a Flask + SQLite REST backend with media upload & audio streaming (2025–2026).
img: assets/img/projects/music_player.jpg
importance: 5
category: DSA
github: https://github.com/naitik-cs/Music-Player-using-DLL-doubly-linked-list-DSA-
mermaid:
  enabled: true
  zoomable: true
---

<div class="row justify-content-sm-center mb-4">
  <div class="col-sm-12">
    {% include figure.liquid loading="eager" path="assets/img/projects/music_player.jpg" title="Music Player — Doubly Linked List Engine & Flask Web App" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

**Music Player (Doubly Linked List)** (`2025–2026`) demonstrates how a classic pointer-based data structure powers a real interactive web application. Starting from a custom **Doubly Linked List** playlist engine written from scratch in Python (`player_logic.py`), the project wraps the data structure inside a **Flask + SQLite** REST backend (`app.py`) supporting uploads, persistent playlists, and online audio streaming.

---

## Data Structure & Backend Flow

```mermaid
flowchart LR
    FE["Web Client / REST Calls"] --> API["Flask REST Server (app.py + CORS)"]
    API --> DLL["MusicPlayer Doubly Linked List (head, current)"]
    API --> DB[("SQLite (songs, playlists, playlist_songs)")]
    API --> STREAM["Audio Delivery (/uploads & yt-dlp /api/stream)"]

    subgraph Nodes ["Doubly Linked List State"]
        N1["Song 1 (prev: None)"] <--> N2["Song 2 (current)"] <--> N3["Song 3 (next: None)"]
    end
    DLL --> Nodes
```

---

## Core DSA Design & Complexity Analysis

Each track is modeled as a `Song` node storing bidirectional `previous` and `next` pointers, while `MusicPlayer` tracks `head` and the active `current` cursor:

| Operation | Time Complexity | Space Complexity | Notes |
| :--- | :---: | :---: | :--- |
| `play_next()` / `play_previous()` | $O(1)$ | $O(1)$ | Direct pointer hop via `current.next` / `current.previous` |
| `current` track lookup | $O(1)$ | $O(1)$ | Instant access to active node |
| `add_song(name)` | $O(n)$ | $O(1)$ | Appends a new `Song` node and links bidirectional pointers |
| `search_song(name)` | $O(n)$ | $O(1)$ | Linear traversal updating `current` on match |
| Edge Cases Handled | — | — | Empty playlist (`head is None`), single-node playlist, boundary ends |

---

## Flask REST API Endpoints

| Method & Route | Description |
| :--- | :--- |
| `GET /current` | Returns active `player.current` track and resolved `/uploads/<filename>` URL from SQLite |
| `POST /next` & `POST /previous` | Advances or rewinds the doubly linked list cursor in $O(1)$ and returns track metadata |
| `POST /add_song` & `POST /search` | Appends a song to the DLL or seeks directly to a matching track |
| `DELETE /api/playlists/<id>` | Deletes a playlist and cascades cleanup across `playlist_songs` in SQLite |
| `GET /api/stream/<video_id>` & `/api/play` | Resolves playable audio streams via `yt_dlp` without local downloads |

---

## Code Spotlight: Bidirectional Node Engine

Excerpt from `player_logic.py`:

```python
class Song:
    def __init__(self, name):
        self.name = name
        self.previous = None
        self.next = None

class MusicPlayer:
    def __init__(self):
        self.head = None
        self.current = None

    def play_next(self):
        if self.current and self.current.next:
            self.current = self.current.next
            self.play()

    def play_previous(self):
        if self.current and self.current.previous:
            self.current = self.current.previous
            self.play()
```

---

## Technology Stack

`Python` · `Doubly Linked List` · `Flask` · `Flask-CORS` · `SQLite` · `yt-dlp` · `REST API`

---

## Repository

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-start align-items-center mt-3">
  {% include repository/repo.liquid repository="naitik-cs/Music-Player-using-DLL-doubly-linked-list-DSA-" %}
</div>
