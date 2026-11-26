# Distributed Architecture & Enterprise Scaling

While Aegis operates out-of-the-box as an in-memory, single-binary gateway with zero external dependencies, enterprise workloads processing millions of queries per day across multiple availability zones require horizontal scalability, distributed vector synchronization, and cache stampede protection.

---

## Horizontal Scaling Topology

In enterprise production deployments, multiple stateless Aegis gateway instances run behind an Application Load Balancer (ALB / NGINX / Envoy), backed by a distributed Redis Vector Store:

```mermaid
flowchart TD
    Client["Client Requests (Millions of Queries/Day)"] --> ALB["Application Load Balancer / Ingress Controller\n(Round-Robin / Least Connections)"]

    subgraph AegisCluster ["Aegis Gateway Pods (Stateless Cluster)"]
        ALB --> Pod1["Aegis Pod 1\n(FastAPI + Embedder)"]
        ALB --> Pod2["Aegis Pod 2\n(FastAPI + Embedder)"]
        ALB --> Pod3["Aegis Pod N\n(FastAPI + Embedder)"]
    end

    subgraph DistributedStorage ["Distributed Storage & Coordination Tier"]
        Pod1 & Pod2 & Pod3 <--> RedisCluster[("Redis Enterprise / Valkey Cluster\n(RediSearch HNSW Index + Vector KNN)")]
        Pod1 & Pod2 & Pod3 <--> PubSub["Redis Pub/Sub Channel\n(Cache Invalidation Broadcast)"]
        Pod1 & Pod2 & Pod3 <--> LockMgr["Distributed Lock Manager\n(Redlock Stampede Guard)"]
    end

    subgraph UpstreamProviders ["Upstream Frontier Providers"]
        Pod1 & Pod2 & Pod3 --> Gemini["Google Gemini API"]
        Pod1 & Pod2 & Pod3 --> OpenAI["OpenAI GPT-4o API"]
        Pod1 & Pod2 & Pod3 --> Anthropic["Anthropic Claude API"]
    end
```

---

## In-Memory vs. Distributed Redis Architecture

| Architecture Metric | In-Memory Vector Store (Default) | Distributed Redis Vector Store |
| :--- | :---: | :---: |
| **Target Scale** | $1 \text{ to } 50,000$ cached queries | $100,000 \text{ to } 10,000,000+$ cached queries |
| **Lookup Latency** | **$0.15 \text{ ms} - 0.74 \text{ ms}$** (in-process RAM) | **$1.8 \text{ ms} - 4.5 \text{ ms}$** (network TCP hop) |
| **External Dependencies** | **None (Zero infrastructure)** | Redis 7+ with `RediSearch` module |
| **Clustering Mode** | Standalone container | Multi-pod Kubernetes Deployment |
| **State Persistence** | Transient (wiped on process restart) | Persistent (RDB snapshots + AOF logs) |
| **Eviction Policy** | TTL scan + Ring-Buffer overwrite | `volatile-lru` / `allkeys-lru` / Vector TTL |
| **Search Algorithm** | Exact Vectorized Cosine Dot Product | Hierarchical Navigable Small World (HNSW) |

---

## Distributed Vector Search with RediSearch (HNSW)

When configured with Redis storage (`STORAGE_BACKEND=redis`), Aegis provisions a RediSearch index using Hierarchical Navigable Small World (HNSW) vector graphs:

### 1. Index Schema Definition
```redis
FT.CREATE idx:aegis_vectors ON HASH PREFIX 1 "aegis:vector:" SCHEMA
    prompt TEXT NOSTEM
    model TAG
    created_at NUMERIC SORTABLE
    ttl NUMERIC SORTABLE
    vector VECTOR HNSW 6
        TYPE FLOAT32
        DIM 3072
        DISTANCE_METRIC COSINE
        M 16
        EF_CONSTRUCTION 200
```

### 2. $K$-Nearest Neighbor (KNN) Vector Query
When a prompt arrives, Aegis computes the 3,072-dimensional normalized embedding $\mathbf{q}$ and queries the Redis index using vector cosine distance:

```redis
FT.SEARCH idx:aegis_vectors "*=>[KNN 1 @vector $query_vec AS vector_distance]"
    PARAMS 2 query_vec "\x00\x00..."
    RETURN 3 prompt response vector_distance
    SORTBY vector_distance ASC
    DIALECT 2
```

In RediSearch, cosine distance $D_C$ relates to cosine similarity $S_C$ as:
$$D_C(\mathbf{u}, \mathbf{v}) = 1.0 - S_C(\mathbf{u}, \mathbf{v})$$
Therefore, a minimum similarity threshold $\tau = 0.82$ corresponds to:
$$D_C(\mathbf{u}, \mathbf{v}) \le 1.0 - 0.82 = 0.18$$
If the nearest neighbor satisfies $D_C \le 0.18$, Aegis retrieves the cached response payload immediately.

---

## Cache Stampede & Thundering Herd Prevention

In high-concurrency systems, if 100 concurrent requests arrive for the exact same uncached prompt simultaneously, all 100 requests could experience a cache miss and trigger 100 parallel calls to upstream LLM APIs. This is known as the **Cache Stampede** or **Thundering Herd** problem.

Aegis implements the **Redlock Distributed Mutex** pattern:

```mermaid
sequenceDiagram
    autonumber
    participant Client1 as Client Request 1
    participant Client2 as Client Request 2
    participant Pod1 as Aegis Pod 1
    participant Pod2 as Aegis Pod 2
    participant Redis as Redis Cluster (Lock & Cache)
    participant Upstream as Upstream LLM

    Client1->>Pod1: Inbound Prompt Q
    Client2->>Pod2: Inbound Identical Prompt Q
    
    Pod1->>Redis: Search Vector Cache (MISS)
    Pod2->>Redis: Search Vector Cache (MISS)
    
    Pod1->>Redis: SET lock:Q my_random_token NX PX 5000
    Redis-->>Pod1: OK (Acquired Lock)
    
    Pod2->>Redis: SET lock:Q my_random_token NX PX 5000
    Redis-->>Pod2: nil (Lock Denied)
    
    Note over Pod2: Pod 2 enters exponential wait & poll (50ms)
    
    Pod1->>Upstream: Single LLM Inference Request
    Upstream-->>Pod1: Completion Response
    
    Pod1->>Redis: Write to Vector Cache (Q, Vec, Response)
    Pod1->>Redis: Release Lock (DEL lock:Q)
    Pod1-->>Client1: Return Response (Cache MISS)
    
    Pod2->>Redis: Poll Vector Cache
    Redis-->>Pod2: HIT (Populated by Pod 1)
    Pod2-->>Client2: Return Response (Cache HIT, <2ms)
```

1. **Lock Acquisition:** The first pod to detect the cache miss attempts to acquire a short-lived distributed mutex (`PX 5000` = 5s TTL) in Redis using `SET key token NX PX 5000`.
2. **Leader Election for Upstream Call:** Only the lock holder issues the expensive upstream inference call.
3. **Follower Backoff & Cache Polling:** All other concurrent pods back off and poll the cache every $50\text{ ms}$.
4. **Resolution:** Once the leader writes the completion to the vector store and releases the lock, all waiting requests resolve as sub-millisecond cache hits, protecting upstream rate limits and avoiding redundant spend.

---

## Cluster-Wide Cache Invalidation via Redis Pub/Sub

When an administrator clears or invalidates cache entries (via `POST /cache/clear` or programmatic webhook):

1. The initiating Aegis node publishes an invalidation event to the Redis Pub/Sub channel:
   ```json
   {
       "event": "CACHE_FLUSH",
       "timestamp": 1716301200,
       "pattern": "*"
   }
   ```
2. All listening Aegis worker pods receive the broadcast message and clear their local embedding caches and connection caches within $5\text{ ms}$.
3. High-availability clusters achieve synchronized, zero-drift cache state across all Kubernetes pods.
