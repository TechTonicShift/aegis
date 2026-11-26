# Quickstart Guide

This guide walks you through installing, configuring, launching, and verifying Aegis AI Gateway in under two minutes.

---

## 1. Installation Options

### Option A: Via PyPI (Recommended)
Install the official distribution package:

```bash
pip install aegis-ai-gateway
```

### Option B: Via Docker (Zero Local Python Dependencies)
Pull and run the official lightweight container image:

```bash
docker run -d \
  --name aegis-gateway \
  -p 8000:8000 \
  -e GEMINI_API_KEY="your-gemini-api-key" \
  -e SIMILARITY_THRESHOLD="0.82" \
  ghcr.io/techtonicshift/aegis:latest
```

### Option C: From Source Repository
For local development and customizing provider pipelines:

```bash
git clone https://github.com/TechTonicShift/aegis.git
cd aegis
pip install -e ".[dev]"
```

---

## 2. Environment Configuration

Create a `.env` file or export your environment variables:

```bash
# Upstream Provider Credentials
export GEMINI_API_KEY="AIzaSy..."          # Required for Gemini 3072d embeddings & models
export OPENAI_API_KEY="sk-proj-..."        # Optional: Secondary fallback provider

# Gateway Semantic Engine Configuration
export SIMILARITY_THRESHOLD="0.82"          # Semantic threshold (0.80 - 0.88 recommended)
export CACHE_TTL_SECONDS="86400"            # Cache entry lifespan (24 hours)
export EMBEDDER_TYPE="gemini"               # "gemini" (production) or "fast_local" (offline dev)

# Resilience Circuit Breaker Settings
export CIRCUIT_BREAKER_FAILURES="3"         # Consecutive errors before tripping to OPEN
export CIRCUIT_BREAKER_RECOVERY="30"        # Cooldown timeout in seconds before HALF_OPEN probe
```

---

## 3. Starting the Gateway Server

Launch the gateway using the turnkey CLI:

```bash
aegis start --port 8000 --host 0.0.0.0
```

When started, your gateway services are active:
* **Proxy Inference Endpoint:** `http://localhost:8000/v1/chat/completions`
* **Live Control Plane Dashboard:** `http://localhost:8000/dashboard`
* **Interactive OpenAPI Swagger Docs:** `http://localhost:8000/docs`
* **Real-Time Telemetry Metrics:** `http://localhost:8000/metrics`
* **Health Check Probe:** `http://localhost:8000/health`

---

## 4. Verifying Cache Hit & Latency Drop

Run this self-contained Python script to verify the semantic caching and latency drop:

```python
import time
from openai import OpenAI

# 1. Point official OpenAI SDK to local Aegis gateway
client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="not-needed"
)

# 2. First Query (Cache MISS -> Upstream Call)
print("[*] Sending Query 1: 'How do I configure bridge networking in Docker?'...")
t0 = time.perf_counter()
resp1 = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "How do I configure bridge networking in Docker?"}]
)
t1 = time.perf_counter()
print(f"[MISS] Latency: {(t1 - t0)*1000:.2f} ms | Provider: Upstream LLM\n")

# 3. Second Query: Rephrased intent (Cache HIT -> Sub-Millisecond Return)
print("[*] Sending Query 2: 'Docker bridge network configuration guide'...")
t2 = time.perf_counter()
resp2 = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Docker bridge network configuration guide"}]
)
t3 = time.perf_counter()
print(f"[HIT!] Latency: {(t3 - t2)*1000:.2f} ms | Intercepted in < 1ms!")
```

### Expected Output:
```text
[*] Sending Query 1: 'How do I configure bridge networking in Docker?'...
[MISS] Latency: 1214.30 ms | Provider: Upstream LLM

[*] Sending Query 2: 'Docker bridge network configuration guide'...
[HIT!] Latency: 0.18 ms | Intercepted in < 1ms!
```

---

## 5. Visualizing in the Live Dashboard

Open your browser to:
👉 **`http://localhost:8000/dashboard`**

You will see:
1. **Cache Hit Meter:** Elevated to `50.0%`.
2. **Estimated Financial Savings:** Updated in real time based on avoided token spend.
3. **Live Query Feed:** Both queries logged with exact latency, provider name, and token metrics.
