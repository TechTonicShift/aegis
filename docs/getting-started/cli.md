# CLI Toolkit Reference

The `aegis` command-line utility provides administrative controls for managing the gateway lifecycle, executing empirical performance benchmarks, querying live telemetry statistics, and flushing cache stores.

---

## Command Hierarchy

```text
aegis [--version] [--help] <command> [options]

Commands:
  start (serve)        Launch the reverse proxy server and control plane dashboard
  benchmark            Run the automated empirical benchmark suite across 5 prompt clusters
  stats                Fetch real-time metrics, hit ratios, and financial savings
  flush (clear-cache)  Flush the in-memory or distributed vector cache
```

---

## 1. `aegis start` (or `aegis serve`)

Starts the high-performance ASGI server powered by Uvicorn.

```bash
aegis start [OPTIONS]
```

### Command Flags & Arguments

| Flag | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `--host` | `STRING` | `0.0.0.0` | Network interface to bind. Use `127.0.0.1` for local-only binding. |
| `-p, --port` | `INTEGER` | `8000` | Port on which the gateway listens. |
| `--threshold` | `FLOAT` | `0.85` | Cosine similarity threshold $\tau \in [0.0, 1.0]$ for cache hits. |
| `--embedder` | `CHOICE` | `gemini` | Embedder backend: `gemini` (dense 3072d) or `fast_local` (hash vectorizer). |
| `--reload` | `FLAG` | `False` | Enables auto-reloading upon Python code modifications (development only). |
| `--workers` | `INTEGER` | `1` | Number of worker processes (recommended: $2 \times \text{CPU cores} + 1$ for multi-core scaling). |

### Example Usage:
```bash
# Production launch with customized similarity threshold
aegis start --port 8080 --threshold 0.82 --embedder gemini
```

---

## 2. `aegis benchmark`

Executes the automated empirical benchmark harness. Tests 14 real-world queries partitioned across 5 semantic equivalence clusters over multiple iterations to measure exact latency distributions, hit ratios, and throughput acceleration.

```bash
aegis benchmark [OPTIONS]
```

### Options:
* `-n, --iterations INTEGER`: Number of test sweeps across all 14 prompts (default: `3`).
* `--threshold FLOAT`: Override similarity threshold during benchmark (default: `0.82`).

### Example Run:
```bash
aegis benchmark --iterations 5
```

```text
====================================================================================
  AEGIS AI GATEWAY: EMPIRICAL LATENCY & CACHE HIT BENCHMARK
====================================================================================

[*] Embedder: Google Gemini Dense Vectors (3,072d) / FastLocal Vectors
[*] Upstream Provider: Frontier LLM (~1,200ms simulated latency)
[*] Similarity Threshold: 0.82

------------------------------------------------------------------------------------
Metric                           | Cache Miss (Live)  | Cache Hit (Aegis Semantic) 
------------------------------------------------------------------------------------
Mean Latency                     |        1,202.19 ms |                    0.22 ms
P50 Median Latency               |        1,202.03 ms |                    0.15 ms
P90 Latency                      |        1,203.00 ms |                    0.57 ms
P99 Tail Latency                 |        1,203.05 ms |                    0.74 ms
------------------------------------------------------------------------------------
[*] Overall Latency Reduction: 99.98%
[*] Throughput Acceleration:   5,400x faster
[*] Cache Hit Ratio:          64.3% (9 / 14 prompts per cluster)
====================================================================================
```

---

## 3. `aegis stats`

Queries a live, running gateway instance via its REST management endpoint and displays formatted metrics directly in your terminal.

```bash
aegis stats [OPTIONS]
```

### Options:
* `--url TEXT`: Target gateway base URL (default: `http://localhost:8000`).
* `--json`: Output raw machine-readable JSON (useful for shell scripting and monitoring daemons).

### Terminal Output:
```text
=========================================================
  AEGIS AI GATEWAY: LIVE TELEMETRY REPORT
=========================================================
  Gateway Target URL:        http://localhost:8000
  Total Inbound Queries:     1,420
  Semantic Cache Hits:       986
  Global Hit Ratio:          69.44%
  Active Vector Entries:     434
  Total Tokens Saved:        62,400
  Estimated Cost Avoidance:  $0.1248 USD
  Circuit Breaker (gemini):  CLOSED (Healthy)
  Circuit Breaker (openai):  CLOSED (Healthy)
=========================================================
```

---

## 4. `aegis flush`

Issues a cache eviction command to the target gateway, clearing all active indexed vectors and resetting query telemetry without requiring a process restart.

```bash
aegis flush [OPTIONS]
```

### Options:
* `--url TEXT`: Target gateway base URL (default: `http://localhost:8000`).

### Example:
```bash
$ aegis flush --url http://localhost:8000
[OK] Successfully flushed 434 vector entries from Aegis cache on http://localhost:8000.
```
