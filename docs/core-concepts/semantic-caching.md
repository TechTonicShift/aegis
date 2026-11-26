# Dense Semantic Vector Caching

Traditional caching systems (e.g. Redis key-value stores, Memcached, or HTTP reverse proxies) evaluate cache keys using exact string equality or MD5/SHA256 hashes. In conversational AI and natural language interfaces, this paradigm fails completely because users express identical intent using radically different phrasing, vocabulary, and syntax.

---

## The Natural Language Caching Dilemma

Consider five real-world inbound prompts received by an enterprise cloud infrastructure chatbot:

1. *"How do I configure bridge networking in Docker?"*
2. *"Docker bridge network configuration guide"*
3. *"Setting up bridge network for Docker containers"*
4. *"Can you show me how to create a bridge network in docker daemon?"*
5. *"Steps to establish container bridge networking in Docker"*

To an exact string cache, these represent **five separate cache misses**, requiring five separate upstream LLM inference calls, burning **~1,200 ms and token costs per request**.

To a **semantic cache**, all five queries map to virtually identical regions of high-dimensional semantic space:

```mermaid
flowchart TD
    subgraph NaturalLanguage ["Inbound Natural Language Variations"]
        Q1["How do I configure bridge networking in Docker?"]
        Q2["Docker bridge network configuration guide"]
        Q3["Setting up bridge network for Docker containers"]
        Q4["Can you show me how to create a bridge network in docker?"]
    end

    Q1 & Q2 & Q3 & Q4 --> Normalizer["Prompt Canonicalizer & Sanitizer"]
    Normalizer --> Embedder["Gemini 3072d Dense Vector Embedder"]
    
    subgraph Hypersphere ["Unit Hypersphere S^(3071)"]
        Embedder --> V1["Vector v1"]
        Embedder --> V2["Vector v2"]
        Embedder --> V3["Vector v3"]
        Embedder --> V4["Vector v4"]
        
        V1 ---|Sim = 0.941| V2
        V2 ---|Sim = 0.928| V3
        V3 ---|Sim = 0.952| V4
    end

    Hypersphere --> Threshold{"Similarity >= Threshold (tau = 0.82) ?"}
    Threshold -- "YES" --> HIT["Instant Cache HIT (< 1ms)"]
    Threshold -- "NO" --> MISS["Route to Upstream LLM Provider"]
```

---

## The Vector Hypersphere Geometry

When an embedding model encodes text into a vector $\mathbf{v} \in \mathbb{R}^d$, the direction of the vector represents the semantic meaning, while the magnitude often reflects word frequency or sentence length.

To eliminate magnitude distortion, Aegis normalizes every vector to unit length:

$$\hat{\mathbf{v}} = \frac{\mathbf{v}}{\|\mathbf{v}\|_2} = \frac{\mathbf{v}}{\sqrt{\sum_{i=1}^d v_i^2}}$$

In unit vector space, every prompt resides on the surface of a unit hypersphere $\mathbb{S}^{d-1}$. The cosine similarity between two unit vectors $\hat{\mathbf{u}}$ and $\hat{\mathbf{v}}$ simplifies directly to their inner dot product:

$$S_C(\hat{\mathbf{u}}, \hat{\mathbf{v}}) = \cos(\theta) = \hat{\mathbf{u}} \cdot \hat{\mathbf{v}} = \sum_{i=1}^d \hat{u}_i \hat{v}_i$$

* When $\theta = 0^\circ \implies S_C = 1.0$ (Identical semantic direction).
* When $\theta = 90^\circ \implies S_C = 0.0$ (Orthogonal, unrelated topics).
* When $\theta = 180^\circ \implies S_C = -1.0$ (Diametrically opposed concepts).

---

## Canonical Prompt Serialization

To prevent extraneous formatting differences from altering vector coordinates, Aegis applies deterministic prompt canonicalization before embedding:

```python
def canonicalize_prompt(messages: List[ChatMessage]) -> str:
    """
    Normalizes multi-turn message history into a canonical deterministic string.
    Strips leading/trailing whitespace and filters null content.
    """
    lines = []
    for msg in messages:
        content = (msg.content or "").strip()
        if content:
            lines.append(f"{msg.role.lower()}: {content}")
    return "\n".join(lines)
```

This guarantees that:
* Variations in whitespace around inputs do not affect the embedding.
* Role prefixes (`system:`, `user:`, `assistant:`) preserve the context of multi-turn dialogues.

---

## Similarity Threshold ($\tau$) Sensitivity & Trade-Offs

The choice of similarity threshold $\tau \in [0.0, 1.0]$ governs the trade-off between **Precision** (avoiding false positive hits for subtly different questions) and **Recall** (maximizing token cost savings).

```text
Threshold tau | Classification Behavior | Typical Domains & Use Cases
-----------------------------------------------------------------------------------
0.88 - 0.94   | Highly Strict          | Code synthesis, legal contract review, 
              | Minimal false positives| medical diagnosis, financial calculations.
-----------------------------------------------------------------------------------
0.82 - 0.86   | Balanced (Recommended) | Technical documentation, customer support,
              | Optimal ROI & accuracy | knowledge base search, IT helpdesks.
-----------------------------------------------------------------------------------
0.75 - 0.80   | Highly Aggressive      | General FAQs, creative brainstorm chats,
              | Maximum token savings  | social media reply bots.
```

### The False-Positive Danger Zone ($\tau < 0.75$)
If the threshold is set too low, queries with opposing intent may trigger unintended cache hits:
* *"How do I delete my production database?"*
* *"How do I backup my production database?"*

At $\tau = 0.82$, Gemini's 3,072-dimensional embeddings distinguish these two intents with a similarity score of $\approx 0.61$, correctly resulting in a **Cache MISS**.

---

## Cache Invalidation & Expiration (TTL)

Aegis supports three mechanisms for vector cache invalidation:

1. **Automatic Time-To-Live (TTL):** Every cached entry stores a creation timestamp. During the nearest-neighbor search, candidates older than `ttl_seconds` (default 86,400 seconds = 24 hours) are skipped and lazily evicted:
   ```python
   if (now - entry.created_at) > self.ttl_seconds:
       continue  # Expired
   ```
2. **Explicit REST Endpoint Invalidation:** Call `POST /cache/clear` to flush all indexed vectors and reset cache statistics.
3. **CLI Invalidation:** Execute `aegis flush` from any terminal.
