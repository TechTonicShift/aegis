# Troubleshooting Guide & Operational FAQ

This guide provides diagnostic procedures, failure recovery workflows, and answers to the most common architectural questions when operating Aegis in production.

---

## 1. Quick Diagnostic Flowchart

```mermaid
flowchart TD
    Issue["Inference Issue Detected"] --> CheckCode{"HTTP Status Code ?"}
    
    CheckCode -- "200 OK (Unexpected Result)" --> CheckHeader{"Header X-Aegis-Cache ?"}
    CheckHeader -- "MISS when expecting HIT" --> DiagMiss["Diagnostic A: Inspect Similarity Score"]
    CheckHeader -- "HIT with stale content" --> DiagFlush["Diagnostic B: Cache Invalidation / TTL"]
    
    CheckCode -- "429 Too Many Requests" --> Diag429["Diagnostic C: Circuit Breaker State & Fallbacks"]
    CheckCode -- "500 / 503 Server Error" --> Diag500["Diagnostic D: Upstream Connection & Keys"]
```

---

## 2. Frequently Asked Questions (FAQ)

### Q1: Why did my query result in a Cache MISS despite being similar to an existing prompt?
A query misses the cache if the computed cosine similarity score falls below `SIMILARITY_THRESHOLD` (default `0.85`, recommended `0.82`).

**How to verify:**
1. Check the response header `X-Aegis-Similarity: 0.794`.
2. If the score is `0.794` and your threshold is `0.82`, Aegis strictly enforced precision to avoid returning an incorrect response.
3. Lower the threshold in your environment if you want broader semantic clustering:
   ```bash
   export SIMILARITY_THRESHOLD="0.80"
   ```

---

### Q2: How does Aegis handle multi-turn conversations (message history)?
Aegis normalizes the entire conversation history:
```python
system: You are a helpful assistant.
user: What is Python?
assistant: Python is a high-level programming language.
user: How do I install it?
```
The entire conversational context is encoded into the vector embedding. This ensures that *"How do I install it?"* in a Python thread is never mistakenly matched with *"How do I install it?"* in a Docker thread.

---

### Q3: What happens if an upstream model updates its knowledge base or facts change?
If cached answers become stale:
1. **Time-To-Live (TTL):** By default, Aegis expires entries older than 24 hours (`CACHE_TTL_SECONDS=86400`).
2. **Instant Cache Flush:** Call `POST /cache/clear` or run `aegis flush` to immediately purge stale entries.
3. **Selective Invalidation:** In distributed Redis deployments, delete keys matching `aegis:vector:<hash>`.

---

### Q4: How does temperature affect caching?
In non-deterministic creative tasks ($\text{temperature} > 0.8$), users often expect different responses for the same prompt. In factual or deterministic tasks ($\text{temperature} \le 0.2$), users expect identical answers.

By default, Aegis includes the model identifier and parameter fingerprint in the canonical representation, isolating deterministic caching from random creative completions.

---

### Q5: Why did the circuit breaker trip to `OPEN`?
A circuit breaker trips to `OPEN` when consecutive upstream calls fail with HTTP 429 (Rate Limit Breached), HTTP 500/502/503 (Upstream Outage), or TCP timeouts reaching `CIRCUIT_BREAKER_FAILURES` (default: 3).

**Recovery Procedure:**
1. Check `/dashboard` or `/metrics` to identify which provider tripped.
2. Verify API key balances and rate limit tiers on the provider portal.
3. Aegis will automatically transition to `HALF_OPEN` after `CIRCUIT_BREAKER_RECOVERY` (default: 30s) and dispatch a single probe request to verify recovery.

---

### Q6: Can I run Aegis completely air-gapped / offline?
**Yes.** Set `EMBEDDER_TYPE=fast_local` and configure a local inference engine (like Ollama or vLLM). In this mode, vectorization uses local subword n-gram hashing and all inference executes on your local hardware with zero external internet traffic.

---

### Q7: Why is the very first query to Aegis slower than subsequent queries?
The first query experiences **cold start initialization**:
* Loading NumPy vector matrices into memory.
* Initializing the TLS connection pool to Google Gemini and OpenAI endpoints.
* Warming up the JIT compiler in the ASGI event loop.
Subsequent queries execute in steady-state ($< 1\text{ ms}$ for cache hits).

---

### Q8: How do I enable debug logging?
Launch Uvicorn with log-level debug:
```bash
python -m uvicorn aegis.main:app --host 0.0.0.0 --port 8000 --log-level debug
```
This logs exact vector dot-product scores, canonical prompt strings, and circuit breaker state changes to `stdout`.
