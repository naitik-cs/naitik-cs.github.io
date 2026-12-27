---
layout: page
title: LSM-KV Storage Engine (C++17)
description: Crash-safe LSM-Tree key-value store in C++17 with POSIX fsync WAL (CRC32), SSTables, Bloom filters (99.3% disk reads eliminated, 25.5× speedup), LRU cache, and major compaction.
img: assets/img/projects/lsm_kv.jpg
importance: 1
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

**LSM-KV** is an embedded **Log-Structured Merge-Tree (LSM-Tree)** key-value storage engine built from scratch in **C++17** with zero third-party runtime dependencies. It implements the core write-ahead durability, sorted-run indexing, Bloom-filter read rejection, and compaction mechanics underlying RocksDB and LevelDB, verified with automated crash-recovery tests and POSIX `fsync` benchmarks.

---

## Write Path vs. Read Path Architecture

```mermaid
flowchart LR
    subgraph WritePath ["Write Path (Put / Delete)"]
        W_IN["Client Put / Delete"] --> WAL["POSIX WAL Append (CRC32 Frame + Optional fsync)"]
        WAL --> MEM["Sorted MemTable (std::map)"]
        MEM -->|"Flush at threshold"| SST["Immutable SSTable + Sparse Index + Bloom Filter"]
        SST -->|"Full Major Compaction"| COMP["Merged SSTable (Shadowed Keys & Tombstones Reclaimed)"]
    end

    subgraph ReadPath ["Read Path (Get / Range Scan)"]
        R_IN["Client Get(key)"] --> LRU["O(1) Thread-Safe LRU Cache"]
        LRU -->|"Miss"| RMEM["Check MemTable"]
        RMEM -->|"Miss"| BLOOM["Newest-to-Oldest SSTable Bloom Filter"]
        BLOOM -->|"Bit Test Negative (99.3%)"| NOTF["Immediate Not-Found (0 Disk Reads)"]
        BLOOM -->|"Bit Test Positive"| IDX["Sparse Index Binary Search -> Disk Block Read"]
    end
```

---

## Measured Benchmarks (`g++ -std=c++17 -O3`, Linux Container)

Reproduced via `benchmarks/bench_lsm.cpp` across 50,000 sequential 128-byte writes, 500 `fsync`-enforced writes, 20,000 point lookups, and a full overwrite compaction pass:

<div class="table-wrap" markdown="1">

| Workload | Throughput | p50 Latency | p99 Latency | Measurement Context |
| :--- | ---: | ---: | ---: | :--- |
| **Sequential Writes (50k, buffered WAL)** | **512,132 ops/s** | 1.33 µs | 2.71 µs | POSIX `::write()` per op + MemTable + SSTable flush |
| **Durable Writes (500, POSIX `fsync=on`)** | **4,469 ops/s** | 204.17 µs | 468.83 µs | Real `::fsync()` storage barrier per write |
| **Warm LRU Cache Reads (20k ops)** | **4,180,274 ops/s** | 0.08 µs | 0.54 µs | 100% application LRU cache hit rate (`20,000 / 20,000`) |
| **Uncached Point Reads (20k ops)** | **195,284 ops/s** | 5.17 µs | 9.17 µs | App LRU cleared, OS page cache warm; sparse index (`stride=16`) |
| **Missing Keys (Bloom Filter OFF)** | 193,050 ops/s | 4.96 µs | 9.21 µs | `19,995` SSTable disk reads |
| **Missing Keys (Bloom Filter ON)** | **4,923,128 ops/s** | **0.12 µs** | **0.25 µs** | **99.30% disk reads eliminated (25.50× speedup)**; `139` false positives (`0.70%` FPR) |
| **Full Major Compaction (28 → 1 SSTable)** | **58.01 ms** | — | — | **14.27 MB → 7.13 MB (50.01% reclaimed)** after 100% overwrite pass |

</div>

<div class="row justify-content-sm-center my-4">
  <div class="col-sm-12">
    {% include figure.liquid path="assets/img/projects/lsm_benchmark.png" title="LSM-KV Buffered vs. POSIX fsync Throughput & Bloom Filter Disk I/O Benchmark" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

---

## Core Internals & Verification

- **POSIX WAL & Crash Recovery (`src/wal.cpp`):** Binary frame layout `[crc32:4][op:1][klen:4][vlen:4][key][value]` written via POSIX `::open`/`::write`/`::fsync` and checksummed with IEEE 802.3 CRC32. `TestWalCrashRecoveryWithCorruptTail` simulates an abrupt mid-write crash with corrupted trailing bytes and verifies 100% replay of all prior committed writes.
- **Kirsch–Mitzenmacher Bloom Filter (`include/lsm/bloom_filter.hpp`):** FNV-1a + SplitMix64 double hashing at `10 bits/key` (`0.77%` empirical FPR in unit tests, `0.70%` on 20k benchmark misses, `0%` false negatives), serialized inside each SSTable trailer.
- **Immutable SSTables (`src/sstable.cpp`):** Sorted key-value entries, tombstone markers, min/max key bounds, sparse index (`stride=16`), and Bloom filter behind a validated 32-byte magic trailer (`LSMSST01`).
- **Thread-Safe $O(1)$ LRU Cache (`include/lsm/lru_cache.hpp`):** `std::list` + `std::unordered_map` protected by `std::mutex`, instrumented with hit/miss/eviction counters.

## Known Limitations & Production Trade-Offs

- **Lock Granularity:** A single `std::mutex` guards `Put`, `Get`, and `Compact`; scaling concurrent writers in production requires a lock-free skip-list MemTable, WAL group-commit batching, and background compaction threads.
- **Compaction Crash Window:** Full major compaction writes the merged SSTable and unlinks obsolete files sequentially rather than committing via an `fsync`'d atomic `MANIFEST` descriptor swap (which could leave duplicate or resurrected keys if power fails mid-delete).
- **In-Memory Major Merge:** Compaction currently merges SSTable entries in memory (`std::map`); datasets exceeding RAM require streaming external $k$-way merge iterators and leveled compaction.

---

## Technology Stack & Source Code

`C++17` · `POSIX I/O (fsync)` · `CRC32` · `SSTables` · `Bloom Filters` · `LRU Cache` · `Make` · `GitHub Actions CI`

- **Source Code & Benchmarks:** [github.com/naitik-cs/Projects/tree/main/lsm-kv](https://github.com/naitik-cs/Projects/tree/main/lsm-kv)
