# Request Execution Lifecycle

This document provides a deep, step-by-step walkthrough of what happens inside Aegis when an inference request hits the `/v1/chat/completions` endpoint, detailing every phase from HTTP frame ingestion to header emission.

---

## Complete Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client App (OpenAI SDK / cURL)
    participant Ingress as FastAPI Router (/v1/chat/completions)
    participant Engine as GatewayEngine Orchestrator
    participant Normalizer as Prompt Canonicalizer
    participant Embed as Vector Embedder (Gemini / FastLocal)
    participant Store as InMemoryVectorStore (Cosine Index)
    participant Breaker as CircuitBreakerManager (FSM)
    participant Upstream as Upstream LLM (Gemini / OpenAI)

    Client->>Ingress: POST /v1/chat/completions {model, messages, temperature}
    Note over Ingress: Schema validation & start high-res timer (t0)
    
    Ingress->>Engine: execute(request)
    Engine->>Normalizer: get_prompt_text(messages)
    Normalizer-->>Engine: Canonical prompt string
    
    alt Semantic Cache Disabled (CACHE_ENABLED=False)
        Engine->>Breaker: dispatch directly to upstream cascade
    else Semantic Cache Enabled (CACHE_ENABLED=True)
        Engine->>Embed: embed_text(canonical_prompt)
        Note over Embed: Generate 3,072d vector & unit normalize
        Embed-->>Engine: Normalized Vector q (||q|| = 1.0)
        
        Engine->>Store: search_nearest(q, min_threshold=0.82)
        Note over Store: Compute inner product against all indexed vectors
        
        alt Cache HIT (Best Similarity >= 0.82)
            Store-->>Engine: Cached VectorEntry (similarity=0.941, response)
            Engine->>Store: record_query_log(cached=True, tokens_saved=48)
            Engine-->>Ingress: ChatCompletionResponse (cached=True)
            Ingress-->>Client: 200 OK [X-Aegis-Cache: HIT, Latency: 0.18ms]
        else Cache MISS (Best Similarity < 0.82)
            Store-->>Engine: None (Cache Miss)
            
            loop Provider Cascade (Gemini -> OpenAI -> Mock)
                Engine->>Breaker: can_call(provider)
                alt Circuit is CLOSED (Healthy)
                    Engine->>Upstream: generate_chat_completion(request)
                    alt Upstream Success (200 OK)
                        Upstream-->>Engine: ChatCompletionResponse {choices, usage}
                        Engine->>Breaker: record_success(provider)
                        Engine->>Store: insert(canonical_prompt, q, response)
                        Engine->>Store: record_query_log(cached=False)
                    else Upstream Error (429 Rate Limit / 5xx)
                        Upstream-->>Engine: Exception (HTTP 429)
                        Engine->>Breaker: record_failure(provider, error)
                        Note over Breaker: If consecutive_failures >= 3, trip to OPEN
                        Note over Engine: Cascade to next provider in chain
                    end
                else Circuit is OPEN (Tripped)
                    Note over Engine: Skip provider immediately (0ms overhead)
                end
            end
            
            Engine-->>Ingress: ChatCompletionResponse (cached=False)
            Ingress-->>Client: 200 OK [X-Aegis-Cache: MISS, X-Aegis-Provider: gemini]
        end
    end
```

---

## Nanosecond Phase Breakdown

The execution path is divided into five deterministic phases:

### Phase 1: Ingestion & Canonical Prompt Extraction
1. **HTTP Frame Parsing:** Uvicorn passes the parsed HTTP request to the FastAPI application router.
2. **High-Resolution Clock Initialization:** A monotonically increasing clock (`time.perf_counter()`) records the precise request start timestamp $t_0$.
3. **Pydantic Validation:** The body is parsed into `ChatCompletionRequest`. If malformed (e.g. missing `messages` array), FastAPI returns an immediate HTTP 422 Unprocessable Entity.
4. **Canonical Prompt Normalization:** Multi-role messages are flattened into a deterministic string representation:
   ```text
   system: You are an expert cloud architect.
   user: How do I configure bridge networking in Docker?
   ```
   *Whitespace is trimmed, empty messages are skipped, and role prefixes ensure structural symmetry.*

### Phase 2: Vector Embedding Generation
1. Aegis queries the active embedder (`GeminiEmbedder` or `FastLocalEmbedder`).
2. **Embedding Call:**
   * In production mode, an asynchronous call is dispatched to Google Gemini (`gemini-embedding-001`).
   * In offline / testing mode, the subword hash vectorizer synthesizes the 3,072d vector in $< 15\,\mu\text{s}$.
3. **Unit Hypersphere Projection:**
   The raw vector $\mathbf{v}$ is normalized:
   $$\hat{\mathbf{v}} = \frac{\mathbf{v}}{\sqrt{\sum_{i=1}^{d} v_i^2}}$$
   This guarantees that Euclidean distance and cosine similarity are mathematically equivalent, allowing dot-product optimizations.

### Phase 3: In-Memory Cosine Similarity Scan
1. Aegis invokes `InMemoryVectorStore.search_nearest(query_vector, min_threshold)`.
2. **Vectorized Dot Product:**
   Using NumPy's C-accelerated BLAS routines, the query vector $\mathbf{\hat{q}}$ is evaluated against the matrix of cached unit vectors:
   $$\mathbf{s} = \mathbf{K} \cdot \mathbf{\hat{q}} = \begin{bmatrix} \mathbf{k}_1 \\ \mathbf{k}_2 \\ \vdots \\ \mathbf{k}_N \end{bmatrix} \cdot \mathbf{\hat{q}}$$
3. **TTL Eviction Filter:** Any candidate whose `created_at + ttl_seconds < now` is skipped and scheduled for garbage collection.
4. **Threshold Gating:**
   The maximum score $s_{\max} = \max(\mathbf{s})$ is compared against `SIMILARITY_THRESHOLD` (e.g. `0.82`):
   * If $s_{\max} \ge 0.82 \implies$ **Cache HIT**. Transition to Phase 4A.
   * If $s_{\max} < 0.82 \implies$ **Cache MISS**. Transition to Phase 4B.

### Phase 4A: Cache Hit Execution Path ($<1\text{ ms}$)
1. **Payload Reconstruction:** The cached completion text and original usage metrics are packaged into a fresh `ChatCompletionResponse` object with a unique response ID (`chatcmpl-aegis-...`).
2. **Telemetry Updates:**
   * Cache entry hit counter incremented: `entry.hit_count += 1`.
   * Global counters updated: `total_hits += 1`, `tokens_saved += entry.response.usage.total_tokens`.
   * Ring buffer updated: Query details appended to the rolling 50-entry telemetry feed.
3. **Header Injection:**
   ```http
   X-Aegis-Cache: HIT
   X-Aegis-Similarity: 0.9412
   X-Aegis-Latency-Ms: 0.18
   X-Aegis-Provider: aegis_semantic_cache
   X-Aegis-Tokens-Saved: 48
   ```
4. **Client Delivery:** Returned to the client application in **$0.15\text{ ms} - 0.74\text{ ms}$**.

### Phase 4B: Cache Miss & Upstream Cascade Path
1. **Cascade Traversal:** Aegis iterates through configured providers: `["gemini", "openai", "mock"]`.
2. **Circuit Breaker Evaluation:**
   * Evaluates `circuit_breaker.can_call(provider)`.
   * If `OPEN`, provider is bypassed immediately with $0.001\text{ ms}$ overhead.
3. **Upstream Inference Execution:**
   * The first healthy provider receives the inference request via `httpx.AsyncClient`.
4. **On Successful Completion:**
   * Circuit breaker records success (`record_success(provider)`), resetting failure counters.
   * **Vector Cache Population:** Prompt string, query vector, and response payload are written to the in-memory index.
   * Telemetry feed logs a `cached=False` entry with upstream latency.
   * Tracing headers injected:
     ```http
     X-Aegis-Cache: MISS
     X-Aegis-Provider: gemini
     X-Aegis-Latency-Ms: 1184.20
     ```
5. **On Upstream Failure (HTTP 429 / 5xx / Timeout):**
   * Circuit breaker registers failure (`record_failure(provider, error)`).
   * If consecutive failures reach `failure_threshold` (default 3), the circuit transitions to `OPEN`.
   * Aegis instantly advances to the next provider in the cascade. If all providers fail, a controlled fallback error is returned.
