---
layout: page
title: LSM-KV Storage Engine (C++17)
description: Crash-safe LSM-Tree key-value store in C++17 with CRC32 WAL, SSTables, Bloom filters (99.3% disk I/O eliminated, 25.6× speedup), LRU cache, and compaction (2026).
img: assets/img/projects/lsm_kv.jpg
importance: 1
category: Systems
github: https://github.com/naitik-cs/Projects/tree/main/lsm-kv
mermaid:
  enabled: true
  zoomable: true
---

<div class="row justify-content-sm-center mb-4">
  <div class="col-sm-12">
    {% include figure.liquid loading="eager" path="assets/img/projects/lsm_kv.jpg" title="LSM-KV — Crash-Safe LSM-Tree Key-Value Storage Engine" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

**LSM-KV** (`2026`) is a crash-safe embedded **Log-Structured Merge-Tree (LSM-Tree)** key-value storage engine built from scratch in modern **C++17** with zero third-party runtime dependencies. It models the same storage architecture that powers RocksDB, LevelDB, and Cassandra — engineered and benchmarked end-to-end with real crash-recovery tests and disk I/O telemetry.

---

## Storage Engine Architecture

```mermaid
flowchart TD
    CLIENT["Client API: Put / Get / Delete / Scan"] --> WAL["Append-Only WAL (CRC32 Framed Crash Recovery)"]
    CLIENT --> MEM["Sorted In-Memory MemTable (std::map)"]
    CLIENT --> LRU["Thread-Safe O(1) LRU Read Cache"]
    MEM -->|"Flush at threshold"| SST1["Immutable SSTable + Sparse Index + Bloom Filter"]
    SST1 --> COMP["Tiered Compaction (Drops Overwrites & Tombstones)"]
    COMP --> SSTN["Compacted Disk SSTable"]
    LRU -.->|"Cache miss"| MEM
    MEM -.->|"Bloom filter check"| SST1
```

---

## Measured Benchmarks (`g++ -std=c++17 -O3`)

Benchmarked across 50,000 sequential 128-byte writes, 20,000 point lookups, and full multi-SSTable compaction (`benchmarks/bench_lsm.cpp`):

| Workload | Throughput | p50 Latency | p99 Latency | Engineering Result |
| :--- | ---: | ---: | ---: | :--- |
| **Sequential Writes (50k keys)** | **765,949 ops/s** | 0.79 µs | 3.04 µs | WAL append + MemTable + SSTable flush |
| **Warm LRU Cache Reads (20k ops)** | **4,099,551 ops/s** | 0.08 µs | 0.50 µs | 100% cache hit rate (`20,000 / 20,000`) |
| **Cold Random Point Reads (20k ops)** | **195,425 ops/s** | 5.25 µs | 8.58 µs | Binary-search sparse index (`stride = 16`) |
| **Missing Keys (Bloom Filter OFF)** | 197,447 ops/s | 4.92 µs | 9.00 µs | `19,995` SSTable disk reads |
| **Missing Keys (Bloom Filter ON)** | **5,049,708 ops/s** | **0.12 µs** | **0.29 µs** | **99.30% disk reads eliminated (`25.57×` faster)** |
| **Full Compaction (28 → 1 SSTable)** | **58.11 ms** | — | — | **14.27 MB → 7.13 MB (`50.01%` space reclaimed)** |

<div class="row justify-content-sm-center my-4">
  <div class="col-sm-12">
    {% include figure.liquid path="assets/img/projects/lsm_benchmark.png" title="LSM-KV Throughput & Bloom Filter Disk I/O Benchmark" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

---

## Key Internals & Verification

- **Crash-Safe WAL (`src/wal.cpp`):** Binary frame layout `[crc32:4][op:1][klen:4][vlen:4][key][value]` verified with IEEE 802.3 CRC32. Automated test `TestWalCrashRecoveryWithCorruptTail` simulates an abrupt crash with corrupted trailing bytes and verifies 100% recovery of all valid prior writes.
- **Kirsch–Mitzenmacher Bloom Filter (`include/lsm/bloom_filter.hpp`):** Uses FNV-1a + SplitMix64 double hashing at `10 bits/key` (`0.77%` empirical FPR, `0%` false negatives), serialized directly into each SSTable footer.
- **Immutable SSTables (`src/sstable.cpp`):** Stores sorted key-value entries, tombstone markers, min/max key bounds, sparse index table, and Bloom filter behind a validated 32-byte magic trailer (`LSMSST01`).
- **Thread-Safe $O(1)$ LRU Cache (`include/lsm/lru_cache.hpp`):** `std::list` + `std::unordered_map` protected by `std::mutex`, with hit/miss/eviction instrumentation.

---

## Technology Stack & Source Code

`C++17` · `LSM-Tree` · `CRC32 WAL` · `SSTables` · `Bloom Filters` · `LRU Cache` · `Compaction` · `CMake / Make` · `GitHub Actions CI`

- **Source Code & Benchmarks:** [github.com/naitik-cs/Projects/tree/main/lsm-kv](https://github.com/naitik-cs/Projects/tree/main/lsm-kv)
