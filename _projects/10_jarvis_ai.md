---
layout: page
title: JARVIS AI — Local-First Voice Assistant
description: Privacy-conscious Windows voice assistant powered by local Ollama (Llama 3.2), openWakeWord, Silero VAD, faster-whisper (base.en), dual-engine TTS, 12 allowlisted tools with confirmation gates, SQLite memory, and a 127.0.0.1 WebSocket HUD.
img: assets/img/projects/jarvis_ai.png
importance: 6
github: https://github.com/naitik-cs/Jarvis-Aii
mermaid:
  enabled: true
  zoomable: true
---

<div class="row justify-content-sm-center mb-4">
  <div class="col-sm-12">
    {% include figure.liquid loading="eager" path="assets/img/projects/jarvis_ai.png" title="JARVIS AI — Local-First Voice Assistant Pipeline" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

**JARVIS AI** is a modular, privacy-conscious, local-first voice assistant for Windows built in Python with zero paid API dependencies. Core reasoning runs locally on **Ollama (`llama3.2:latest`, 3B)**, paired with hands-free wake-word detection, neural VAD, offline speech recognition, dual-engine speech synthesis, a strictly allowlisted tool layer, persistent SQLite memory, and a local loopback WebSocket HUD.

---

## Voice Pipeline & State Machine Architecture

```mermaid
flowchart LR
    subgraph Audio ["1. Local Audio & Wake Layer"]
        MIC["Microphone (sounddevice, RAM Buffer)"] --> WW["openWakeWord (ONNX CPU, 0.70+ gate)"]
        WW --> VAD["Silero VAD + RMS Fallback"]
        VAD --> STT["faster-whisper (base.en INT8, CPU)"]
    end

    subgraph Brain ["2. Orchestrator & Routing (Local)"]
        STT --> FP["Fast-Path Intent Router"]
        FP -->|"Unambiguous command"| TOOLS["Tool Registry (12 Allowlisted Tools)"]
        FP -->|"Open-ended / ambiguous"| LLM["Ollama REST API (llama3.2:latest)"]
        LLM --> BUF["Sentence Stream Bufferer"]
        LLM --> TOOLS
        MEM[("SQLite (data/jarvis.db)")] <--> LLM
        TOOLS --> SAFETY["Safety Gatekeeper (No shell=True, Confirmations)"]
    end

    subgraph Output ["3. Speech & Loopback HUD"]
        BUF --> TTS["Dual TTS: SAPI5 (Offline) / Edge Neural (Hybrid)"]
        TOOLS -->|"Direct tool speech"| TTS
        TTS --> BARRIER["Acoustic Echo Barrier (Mute + 400 ms Cooldown)"]
        ORCH["Event Bus"] --> HUD["aiohttp HUD (127.0.0.1:8765 /ws)"]
    end
```

---

## Dual Operational Profiles

<div class="table-wrap" markdown="1">

| Subsystem | Full Offline Profile (Default) | Hybrid Online Profile |
| :--- | :--- | :--- |
| **LLM Reasoning** | Local Ollama (`llama3.2:latest`) | Local Ollama (`llama3.2:latest`) |
| **Wake Word & VAD** | `openWakeWord` (ONNX CPU) + Silero VAD | `openWakeWord` (ONNX CPU) + Silero VAD |
| **Speech-to-Text** | `faster-whisper` (`base.en`, INT8 CPU) | `faster-whisper` (`base.en`, INT8 CPU) |
| **Text-to-Speech** | Windows SAPI5 (`pyttsx3`) — zero network | Microsoft Edge Neural TTS (HTTPS, SAPI5 fallback) |
| **Persistent Memory** | Local SQLite (`data/jarvis.db`) | Local SQLite (`data/jarvis.db`) |
| **Live Info & Search** | Disabled (`calculate` & local tools stay on) | Host-allowlisted HTTPS (DDG, Open-Meteo, RSS, Wikipedia) |
| **Visual HUD** | `aiohttp` loopback (`127.0.0.1:8765`) | `aiohttp` loopback (`127.0.0.1:8765`) |

</div>

---

## Key Engineering Highlights

- **Acoustic Echo Barrier & One-Breath Commands:** `AudioCapture` maintains a rolling RAM-only circular buffer (idle audio never touches disk), mutes capture while speaking, purges stale wake-word buffers, and waits a **400 ms post-speech cooldown** to prevent self-transcription loops. Leading wake phrases are stripped so users can speak commands in one breath.
- **Pluggable Audio & Speech Stack:** `BaseWakeWord`, `BaseSTT`, and `BaseTTS` decouple hardware/model engines — combining `openWakeWord` (with `0.70+` threshold and `2.0 s` refractory lockout), **Silero VAD** endpointing, `faster-whisper` (`base.en` with hotword biasing and hallucination rejection, `vosk` fallback), and pipelined sentence-level TTS synthesis (`pyttsx3` fallback if Edge TTS fails).
- **Deterministic Fast-Path Routing:** High-confidence commands (time, system metrics, approved app launch, volume, arithmetic, weather, world clock, headlines, quick facts) route directly through `jarvis/tools/intent.py` without waiting for an extra LLM round-trip, cutting latency for routine requests.
- **Application-Level Safety Guardrails (`jarvis/tools/safety.py`):** Zero arbitrary shell execution, no `shell=True`, and no `eval()`. All **12 registered tools** sit behind an explicit allowlist with shell-metacharacter rejection, an **8-host HTTPS outbound allowlist** for online tools, and mandatory confirmation for state-changing actions (`launch_approved_app`, `set_system_volume`).
- **Loopback WebSocket HUD (`jarvis/ui/`):** Background `aiohttp` server bound strictly to `127.0.0.1` serving a self-contained single-file HUD (`ui/index.html`) and real-time `/ws` stream with rate-limited audio envelope telemetry and non-blocking high-priority state events.
- **Automated Test Suite:** Organized across **10 test modules (111 test functions)** covering orchestrator state transitions, echo barrier timing, Silero VAD, hallucination filtering, allowlist/injection guards, confirmation gates, outbound HTTPS host enforcement, SQLite memory extraction, loopback WebSocket protocol, and live-info intent routing.

### 12 Allowlisted Tools (`jarvis/tools/`)
- **Local / Offline (7):** `get_system_time`, `get_system_metrics`, `launch_approved_app`, `set_system_volume`, `save_user_fact`, `get_user_fact`, `calculate` (safe parser, no `eval()`)
- **Optional Online, Host-Allowlisted HTTPS (5):** `web_search`, `get_weather`, `get_time_in`, `get_headlines`, `get_summary`

---

## Known Limitations & Next Steps

- **Windows-First Audio & Controls:** SAPI5 (`pyttsx3`), Core Audio volume control, and the single-instance launcher (`Start JARVIS.bat`) target Windows 10/11 desktop environments.
- **End-to-End CI & Benchmarks:** Unit/integration tests run locally; adding a headless GitHub Actions workflow (for mocked modules) and published latency percentile benchmarks across hardware profiles is planned next.
- **Single-User Local Memory:** SQLite persistence (`data/jarvis.db`) is designed for one local desktop profile rather than multi-tenant authentication or encrypted sync.

---

## Technology Stack & Source Code

`Python` · `Ollama (Llama 3.2)` · `faster-whisper` · `Silero VAD` · `openWakeWord` · `sounddevice` · `pyttsx3` · `Edge TTS` · `aiohttp` · `WebSockets` · `SQLite` · `DuckDuckGo`

- **Source Code:** [github.com/naitik-cs/Jarvis-Aii](https://github.com/naitik-cs/Jarvis-Aii)
