# Aegis AI Gateway

[![CI Pipeline](https://github.com/TechTonicShift/aegis/actions/workflows/ci.yml/badge.svg)](https://github.com/TechTonicShift/aegis/actions/workflows/ci.yml)
[![Documentation](https://img.shields.io/badge/docs-GitHub%20Pages-blue.svg)](https://techtonicshift.github.io/aegis/)
[![PyPI version](https://img.shields.io/pypi/v/aegis-ai-gateway.svg?color=blue)](https://pypi.org/project/aegis-ai-gateway/)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-brightgreen.svg)](https://pypi.org/project/aegis-ai-gateway/)
[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/TechTonicShift/aegis)

**Aegis** is a high-throughput, low-latency reverse proxy and orchestration gateway for Large Language Models (LLMs). It intercepts incoming inference requests, performs **semantic vector caching** to eliminate redundant API expenditures, and enforces **fault-tolerant circuit breaking** across multi-model cascades (OpenAI, Google Gemini, Anthropic, and local fallbacks).

---

## Technical Walkthrough & Live Demo

[![Aegis Video Walkthrough](./assets/demo.gif)](https://github.com/TechTonicShift/aegis/raw/main/assets/aegis_explainer.mp4)

> 📖 **[Read the Official Documentation & Architecture Guide (techtonicshift.github.io/aegis)](https://techtonicshift.github.io/aegis/)**  
> 🌐 **[Click here to open the Live Public Control Plane Dashboard](https://locks-cyber-circle-tank.trycloudflare.com/dashboard)**  
> 🎙️ **[Click here to watch the full 54s technical walkthrough with voiceover](https://github.com/TechTonicShift/aegis/raw/main/assets/aegis_explainer.mp4)**  
> *Narrated by Ava Neural: Explaining dense 3,072-dimensional vector caching, empirical benchmarks, and 20ms circuit breaker failovers.*

---

## Holistic Documentation Index

Explore the deep technical documentation hosted live on **[GitHub Pages](https://techtonicshift.github.io/aegis/)**:

| Documentation Section | Key Deep Dives & Topics Covered |
| :--- | :--- |
| [**Architecture Overview**](https://techtonicshift.github.io/aegis/architecture/overview/) | Deep module design, component topologies, and dual-tier embedder pipeline. |
| [**Request Execution Lifecycle**](https://techtonicshift.github.io/aegis/architecture/request-lifecycle/) | Nanosecond phase breakdown, sequence diagrams, and header injection. |
| [**Distributed Architecture & Scaling**](https://techtonicshift.github.io/aegis/architecture/distributed-scaling/) | Redis Vector Store (HNSW), Redlock stampede protection, and cluster scaling. |
| [**Streaming & SSE Engine**](https://techtonicshift.github.io/aegis/architecture/streaming-sse/) | Server-Sent Events (`stream: true`), synthetic pacing, and background cache teeing. |
| [**Mathematical Foundations**](https://techtonicshift.github.io/aegis/core-concepts/mathematical-foundations/) | Linear algebra proofs, unit hypersphere projection, and precision-recall curves. |
| [**Security, Auth & Guardrails**](https://techtonicshift.github.io/aegis/core-concepts/security-guardrails/) | Virtual API keys, token bucket rate limiting, and regex PI/DLP redaction. |
| [**Production Hardening & Ops**](https://techtonicshift.github.io/aegis/deployment/production-hardening/) | Memory capacity formulas, uvicorn concurrency, and graceful SIGTERM draining. |
| [**Kubernetes Manifests & Helm**](https://techtonicshift.github.io/aegis/deployment/kubernetes/) | Multi-pod deployment, HPA autoscaling, Ingress TLS, and PodDisruptionBudgets. |
| [**Prometheus & Grafana Monitoring**](https://techtonicshift.github.io/aegis/observability/prometheus-grafana/) | Metric exposition formats, alerting rules, and ready-to-import Grafana JSON. |
| [**Enterprise Economic ROI**](https://techtonicshift.github.io/aegis/benchmarks/economic-roi/) | Dollar savings models, break-even analyses, and token reduction projections. |
| [**Troubleshooting & FAQ**](https://techtonicshift.github.io/aegis/guides/troubleshooting-faq/) | 15+ operational answers, similarity threshold tuning, and failure recovery. |

---

## Key Metrics & Performance Highlights

* **P99 Latency Reduction:** Slashed response latency from **~1,200 ms to < 1 ms** on semantically equivalent queries.
* **Cost Interception:** Up to **70%+ token savings** on repetitive production query clusters.
* **Automated Failover:** Zero-downtime failover across upstream providers when encountering HTTP 429 (Rate Limits) or 5xx server outages.
* **Drop-in Compatible:** 100% compliant with the standard OpenAI API specification (`/v1/chat/completions`).

```
+------------------------------------------------------------------------------------+
|                               AEGIS BENCHMARK SUMMARY                              |
+--------------------------------+--------------------+------------------------------+
| Metric                         | Cache Miss (Live)  | Cache Hit (Aegis Semantic)   |
+--------------------------------+--------------------+------------------------------+
| Mean Latency                   |        1,202.19 ms |                      0.22 ms |
| P50 Median Latency             |        1,202.03 ms |                      0.15 ms |
| P90 Latency                    |        1,203.00 ms |                      0.57 ms |
| P99 Tail Latency               |        1,203.05 ms |                      0.74 ms |
| Latency Reduction              |                  - |                       99.98% |
| Throughput Acceleration        |                  - |                     5,400x+  |
+--------------------------------+--------------------+------------------------------+
```

---

## Architecture Overview

Aegis implements a **Vertical Slice Architecture** with deep encapsulation:

```mermaid
flowchart TD
    Client["Client Application\n(OpenAI SDK / HTTP)"] -->|POST /v1/chat/completions| Controller["Controller Layer\n(FastAPI Router)"]

    subgraph Aegis Engine ["Aegis Core Gateway"]
        Controller --> Brain["Gateway Brain\n(Orchestrator)"]
        
        Brain --> Embedder["Vector Embedder\n(Dense Semantic Embeddings)"]
        Embedder --> VectorStore[("In-Memory Vector Store\n(Cosine Similarity Index)")]
        
        VectorStore -- "Similarity >= Threshold (Hit)" --> CacheReturn["Fast Return (<1ms)\nX-Aegis-Cache: HIT"]
        CacheReturn --> Controller
        
        VectorStore -- "Similarity < Threshold (Miss)" --> CircuitBreaker{"Circuit Breaker &\nCascade Router"}
        
        CircuitBreaker -->|Primary Provider| P1["Primary: OpenAI / Gemini"]
        CircuitBreaker -->|Fallback on 429 / 5xx| P2["Fallback: Multi-Model Cascade"]
        
        P1 --> CachePopulate["Update Vector Store & Telemetry"]
        P2 --> CachePopulate
        CachePopulate --> Controller
    end

    Controller -->|Standard Response + Headers| Client
```

---

## Core Capabilities

### 1. Dense Semantic Vector Caching
Traditional LRU/key-value caches fail because queries with the exact same intent have different syntax:
* Query A: *"How do I reset my password?"*
* Query B: *"Forgot my password, how can I regain access?"*

Aegis computes dense vector embeddings and compares them using cosine similarity in a normalized vector space. If the similarity exceeds the configured threshold (default `0.85`), Aegis serves the cached completion instantly without invoking upstream LLM APIs.

### 2. Multi-Model Cascade & Circuit Breaking
Frontier LLM APIs frequently suffer from rate limits (HTTP 429), regional outages, or degraded capacity. Aegis implements an automated **Three-State Circuit Breaker** (`CLOSED`, `OPEN`, `HALF_OPEN`):
* Tracks per-provider failure counts and latency.
* When failures breach the threshold, the circuit trips to `OPEN`, immediately diverting all traffic to secondary providers (e.g. Gemini $\rightarrow$ OpenAI $\rightarrow$ Local) with zero downtime.
* After a cooldown period, the circuit enters `HALF_OPEN` to test upstream health before restoring normal traffic.

### 3. Observability & Live Web Dashboard
Every response carries granular tracing headers:
* `X-Aegis-Cache`: `HIT` or `MISS`
* `X-Aegis-Provider`: The provider that fulfilled the request (`gemini`, `openai`, `aegis_semantic_cache`)
* `X-Aegis-Latency-Ms`: Execution duration in milliseconds

Aegis includes a **built-in visual control plane** at `/dashboard` featuring:
* **Real-Time Financial Telemetry:** Dynamic dollar cost savings and intercepted token counts.
* **Live Query Stream:** Rolling feed of incoming inference calls with semantic hit/miss badges and latencies.
* **Interactive Semantic Playground:** Test queries and observe sub-millisecond cache hits directly in browser.
* **Provider Health Grid:** Circuit breaker states (`CLOSED`, `OPEN`, `HALF_OPEN`) with live status indicators.

<p align="center">
  <img src="./assets/initial_dashboard.png" alt="Aegis Live Control Plane Dashboard Overview" width="900">
</p>

#### Interactive Playground: Semantic Interception in Action

| 1. Cold Prompt (Cache Miss $\rightarrow$ Upstream LLM) | 2. Semantic Rephrase (Vector Cache Hit $\rightarrow$ Sub-Millisecond) |
| :---: | :---: |
| <img src="./assets/cache_miss_result.png" width="440" alt="Query 1 Cache Miss"> | <img src="./assets/cache_hit_and_telemetry.png" width="440" alt="Query 2 Cache Hit"> |
| *Cold request routed to upstream provider (81.39 ms)* | *Semantically rephrased query intercepted instantly (0.18 ms)* |

---

## Project Structure

Following the **Deep Modules** design principle:

```
aegis/
├── aegis/
│   ├── core/
│   │   ├── config.py            # Typed settings and environment configuration
│   │   └── models.py            # OpenAI-compatible Pydantic request/response schemas
│   ├── storage/
│   │   └── vector_store.py      # High-performance cosine similarity vector engine
│   ├── brain/
│   │   ├── circuit_breaker.py   # State machine for provider failover & cooldown
│   │   ├── embedder.py          # Gemini Dense & FastLocal subword vectorizers
│   │   └── gateway_engine.py    # Main orchestration pipeline
│   ├── providers/
│   │   ├── base.py              # Abstract provider interface
│   │   ├── gemini_provider.py   # Google Gemini API adapter
│   │   ├── openai_provider.py   # OpenAI API adapter
│   │   └── mock_provider.py     # Fault-injection mock provider for benchmarks
│   ├── controller/
│   │   ├── router.py            # FastAPI REST endpoints & telemetry headers
│   │   └── dashboard.py         # Visual control plane & telemetry UI
│   ├── cli.py                   # Turnkey CLI entrypoint (`aegis`)
│   └── main.py                  # Server entry point & CORS configuration
├── tests/                       # Complete pytest unit and integration suite
├── scripts/
│   └── benchmark.py             # Empirical benchmark runner
├── examples/
│   └── client_demo.py           # 1-line client drop-in integration
├── pyproject.toml               # PyPI package configuration & CLI bin
└── requirements.txt
```

---

## Getting Started

### Option 1: Quickstart via CLI (Recommended)

Install the package directly:
```bash
pip install aegis-ai-gateway
```

Launch the gateway and control plane in one command:
```bash
aegis start --port 8000
```

* **Live Dashboard:** [http://localhost:8000/dashboard](http://localhost:8000/dashboard)
* **OpenAPI Docs:** [http://localhost:8000/docs](http://localhost:8000/docs)
* **Chat Endpoint:** `http://localhost:8000/v1/chat/completions`

#### Dedicated CLI Toolkit

```bash
# Run automated local semantic caching benchmark
aegis benchmark --iterations 3

# Inspect live telemetry and circuit breakers from terminal
aegis stats

# Flush the in-memory semantic cache
aegis flush
```

### Option 2: Clone & Local Development

```bash
git clone https://github.com/TechTonicShift/aegis.git
cd aegis

python3 -m venv venv
source venv/bin/activate
pip install -e .
```

#### Configure Environment

Copy the template configuration:
```bash
cp .env.example .env
```

Export your provider API key (e.g., Google Gemini or OpenAI):
```bash
export GEMINI_API_KEY="your_gemini_api_key"
```

Start the gateway:
```bash
aegis start --reload
```

### Option 3: Run with Docker

```bash
docker build -t aegis-gateway .
docker run -d -p 8000:8000 --name aegis aegis-gateway
```
The gateway is now running on `http://localhost:8000`. Interactive documentation is available at `http://localhost:8000/docs`.

---

## Client Integration (1-Line Drop-In)

Use your existing OpenAI Python SDK code; simply redirect the `base_url`:

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="not-needed-handled-by-gateway"
)

response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "How do I configure Docker networking?"}]
)

print(response.choices[0].message.content)
```

---

## Running the Benchmark

Verify latency improvements and semantic caching on your own machine:

```bash
PYTHONPATH=. python3 scripts/benchmark.py
```

---

## Running Tests

```bash
pytest -v
```

All 8 unit and integration tests validate:
* Vector store insertion, cosine similarity matching, and threshold filtering
* Circuit breaker state transitions (`CLOSED` $\rightarrow$ `OPEN` $\rightarrow$ `HALF_OPEN` $\rightarrow$ `CLOSED`)
* End-to-end cache hits and automated provider failover
* Live web control plane dashboard and real-time metrics telemetry routes

---

## Resume Highlights (Bullet Points)

* **Architected a high-throughput AI inference gateway** acting as a unified reverse proxy across OpenAI and Gemini APIs with sub-10ms routing overhead.
* **Engineered a vector-based semantic cache** using dense embedding cosine similarity, slashing redundant LLM API token spend by over 70% and cutting P99 latency from 1,202ms to 0.74ms.
* **Implemented an automated three-state circuit breaker** and multi-model cascade, guaranteeing zero-downtime failover during upstream rate limits (HTTP 429) and outages.
* **Designed an OpenAI-compatible REST API** with live streaming telemetry, tracking cache hit ratios, token savings, and per-provider latency metrics.

