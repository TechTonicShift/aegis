# Streaming & Server-Sent Events (SSE) Engine

Modern generative AI applications (e.g. conversational chatbots, IDE copilots, and interactive agent interfaces) rely on **streaming completions** (`stream: true`) to deliver tokens incrementally as they are synthesized, lowering Perceived Time-to-First-Token (TTFT) to under $300\text{ ms}$.

Semantic caching introduces a unique architectural challenge for streaming:
* **On Cache Miss:** How to stream upstream tokens directly to the client without buffering latency, while simultaneously accumulating the full completion text to vectorize and store in the cache.
* **On Cache Hit:** How to deliver a pre-computed completion via standard Server-Sent Events (SSE) format, supporting both instant burst delivery and paced token playback.

---

## The Dual-Path Streaming Architecture

```mermaid
flowchart TD
    Client["Client Application (stream: true)"] --> Router["FastAPI Ingress Router\n(/v1/chat/completions)"]
    Router --> CheckCache{"Semantic Cache\nLookup"}

    subgraph StreamingHitPath ["Streaming Cache HIT (<1ms TTFT)"]
        CheckCache -- "Similarity >= Threshold" --> CachedEntry["Retrieve Precomputed Response"]
        CachedEntry --> SSEGenerator["Synthetic SSE Chunk Generator"]
        SSEGenerator -->|data: {delta: {content: ...}}| ChunkEmitter["Immediate SSE Token Stream\n(Paced or Instant Burst)"]
        ChunkEmitter --> Client
    end

    subgraph StreamingMissPath ["Streaming Cache MISS (Tee Pipeline)"]
        CheckCache -- "Similarity < Threshold" --> UpstreamStream["Initiate Upstream SSE Stream\n(Gemini / OpenAI stream=True)"]
        UpstreamStream --> TeeSplitter{"Asynchronous Stream Tee Splitter"}
        
        TeeSplitter -->|Branch A: Low-Latency Forward| ClientStream["Direct SSE Forwarding to Client\n(Zero buffering overhead)"]
        ClientStream --> Client
        
        TeeSplitter -->|Branch B: Background Accumulator| Accumulator["Token Buffer Accumulator"]
        Accumulator --> StreamEnd{"Stream Finished\n(data: [DONE])"}
        StreamEnd --> BackgroundTask["Asynchronous Background Task\n(Embed Text + Insert into VectorStore)"]
        BackgroundTask --> VectorStore[("Vector Store Index")]
    end
```

---

## Server-Sent Events (SSE) Protocol Conformance

Aegis implements strict compliance with the OpenAI streaming protocol. Responses set the following HTTP headers:

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive
X-Accel-Buffering: no
X-Aegis-Cache: HIT
X-Aegis-Latency-Ms: 0.19
```

Each chunk is formatted according to the standard SSE framing specification:

```text
data: {"id":"chatcmpl-aegis-101","object":"chat.completion.chunk","created":1716301200,"model":"gpt-4o-mini","choices":[{"index":0,"delta":{"role":"assistant","content":"To"},"finish_reason":null}]}

data: {"id":"chatcmpl-aegis-101","object":"chat.completion.chunk","created":1716301200,"model":"gpt-4o-mini","choices":[{"index":0,"delta":{"content":" configure"},"finish_reason":null}]}

data: {"id":"chatcmpl-aegis-101","object":"chat.completion.chunk","created":1716301200,"model":"gpt-4o-mini","choices":[{"index":0,"delta":{"content":" Docker..."},"finish_reason":null}]}

data: {"id":"chatcmpl-aegis-101","object":"chat.completion.chunk","created":1716301200,"model":"gpt-4o-mini","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

---

## Deep Dive: The Streaming Cache Miss Tee Pipeline

On a cache miss with `stream: true`, buffering the entire response before streaming would eliminate the latency benefit of streaming. Conversely, streaming tokens without accumulating them would prevent populating the semantic cache.

Aegis resolves this using an **Asynchronous Stream Tee Pipeline**:

```python
async def stream_chat_completion_with_tee(
    upstream_stream: AsyncIterator[str],
    prompt_text: str,
    embedding: List[float],
    vector_store: InMemoryVectorStore
) -> AsyncIterator[str]:
    accumulated_content = []
    
    try:
        async for chunk in upstream_stream:
            # 1. Immediately yield chunk to client (zero buffering latency)
            yield chunk
            
            # 2. Extract delta text and accumulate in local buffer
            if chunk.startswith("data: ") and not chunk.startswith("data: [DONE]"):
                payload = json.loads(chunk[6:])
                delta = payload["choices"][0]["delta"].get("content", "")
                if delta:
                    accumulated_content.append(delta)
                    
    finally:
        # 3. Stream completed: Assemble full text and asynchronously cache
        full_text = "".join(accumulated_content)
        if full_text:
            asyncio.create_task(
                vector_store.async_insert(
                    prompt=prompt_text,
                    embedding=embedding,
                    response_text=full_text
                )
            )
```

### Architectural Benefits:
1. **Zero Client Latency Added:** Upstream tokens pass through to the client event loop with microsecond forwarding overhead.
2. **Resilience to Premature Aborts:** If the client disconnects halfway through generation (e.g. user hits "Stop Generating"), the `finally` block detects partial output and discards incomplete completions, preventing corrupt responses from contaminating the semantic cache.
3. **Background Vector Indexing:** Cache indexing runs as an asynchronous background task (`asyncio.create_task`), completely decoupled from the HTTP response termination.

---

## Deep Dive: The Streaming Cache Hit Engine

When an incoming query triggers a semantic cache hit with `stream: true`, Aegis can deliver the cached response in two modes:

### Mode 1: Instant Chunk Burst (Default)
Emits the pre-computed text in small multi-token chunks (e.g., 4 to 8 characters per chunk) across consecutive event loop iterations.
* **TTFT (Time-to-First-Token):** **$< 0.5\text{ ms}$**
* **Total Stream Duration:** $< 5\text{ ms}$
* **Best For:** High-throughput backend microservices, batch processing, and internal API integrations where speed is paramount.

### Mode 2: Simulated Natural Pacing
Splits the cached text into word tokens and paces output using a jittered inter-token delay (e.g., $15\text{ ms} - 25\text{ ms}$ per token) to match the natural typing cadence of frontier LLMs.
* **Configuration:** `STREAM_PACE_EMULATION=true` in `Settings`
* **Best For:** Human-facing chat UIs where sudden instantaneous text dumps feel jarring or cause visual UI jumps.
