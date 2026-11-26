# Production Hardening & Operational Runbooks

Deploying Aegis into mission-critical production environments requires rigorous sizing, memory bounds enforcement, connection pool tuning, and zero-downtime lifecycle management.

---

## 1. Memory Capacity & Vector Sizing Formula

When using the in-memory vector store, memory consumption scales linearly with the number of cached entries $N$ and the embedding dimensionality $d = 3072$:

### Vector Storage Sizing
Each floating point coordinate in NumPy `float32` consumes $4\text{ bytes}$:

$$M_{\text{vectors}} = N \times d \times 4\text{ bytes} = N \times 3072 \times 4\text{ bytes} \approx N \times 12.288\text{ KB}$$

### Prompt & Response Metadata Sizing
Assuming an average of $300\text{ characters}$ per prompt and $1,500\text{ characters}$ per response ($\approx 2\text{ KB}$ UTF-8):

$$M_{\text{metadata}} \approx N \times 2.5\text{ KB}$$

### Total Memory Footprint Table

| Cached Entries ($N$) | Vector Array RAM | Metadata RAM | Base Runtime RAM | Total Recommended RAM |
| :--- | :---: | :---: | :---: | :---: |
| **$1,000$** | $12.3\text{ MB}$ | $2.5\text{ MB}$ | $85\text{ MB}$ | **$256\text{ MB}$** |
| **$10,000$** | $122.9\text{ MB}$ | $25.0\text{ MB}$ | $85\text{ MB}$ | **$512\text{ MB}$** |
| **$50,000$** | $614.4\text{ MB}$ | $125.0\text{ MB}$ | $85\text{ MB}$ | **$1.5\text{ GB}$** |
| **$100,000$** | $1,228.8\text{ MB}$ | $250.0\text{ MB}$ | $85\text{ MB}$ | **$3.0\text{ GB}$** |

For workloads requiring $>100,000$ cached vectors, transition to the distributed Redis Vector Store (`STORAGE_BACKEND=redis`) to offload vector indexing to a dedicated Redis cluster.

---

## 2. Uvicorn Worker Sizing & Concurrency

Aegis is asynchronous I/O bound. A single Uvicorn worker process running `uvloop` easily handles $>3,000\text{ requests/sec}$ for cache hits.

For high-throughput multi-core virtual machines:

$$\text{Recommended Workers} = 2 \times N_{\text{cores}} + 1$$

Launch command:
```bash
python -m uvicorn aegis.main:app \
  --host 0.0.0.0 \
  --port 8000 \
  --workers 4 \
  --loop uvloop \
  --http httptools \
  --limit-concurrency 1000 \
  --backlog 2048
```

---

## 3. Connection Pool Tuning (`httpx`)

Outbound communication with Google Gemini and OpenAI occurs over pooled HTTP/2 sessions:

```python
# Optimal production httpx.AsyncClient configuration
limits = httpx.Limits(
    max_keepalive_connections=50,
    max_connections=200,
    keepalive_expiry=30.0
)
timeout = httpx.Timeout(
    connect=5.0,
    read=30.0,
    write=10.0,
    pool=5.0
)
```

This prevents socket starvation during burst traffic spikes and eliminates SSL handshake overhead on consecutive upstream requests.

---

## 4. Graceful Shutdown & Inflight Request Draining

When Kubernetes initiates a rolling update or pod termination, it issues a `SIGTERM` signal:

```mermaid
sequenceDiagram
    autonumber
    participant K8s as Kubernetes Kubelet
    participant Pod as Aegis Gateway Pod
    participant Client as Active Inflight Client
    
    K8s->>Pod: SIGTERM Signal
    Note over Pod: Stop accepting new TCP connections
    Pod-->>K8s: Ingress endpoints marked Terminating
    
    Note over Pod: Drain inflight LLM requests (up to 30s)
    Pod->>Client: Complete inflight completion responses
    
    Note over Pod: Flush telemetry & close httpx connection pools
    Pod->>K8s: Process exits with status 0
```

* Aegis intercepts `SIGTERM` and enters graceful draining mode.
* Inflight LLM requests are given up to $30\text{ seconds}$ to complete and cache their responses.
* Zero dropped connections during production deployments.

---

## 5. Production Hardening Checklist

- [ ] **Non-Root Execution:** Verify Docker container runs under unprivileged UID `1000` (`aegis`).
- [ ] **Read-Only Root Filesystem:** Mount root `/` as read-only, allowing temporary writes only to `/tmp`.
- [ ] **Drop Linux Capabilities:** In Kubernetes `securityContext`, set `drop: ["ALL"]`.
- [ ] **Similarity Threshold Gating:** Ensure `SIMILARITY_THRESHOLD` is set between `0.80` and `0.85` to prevent false positive cache hits.
- [ ] **Health Probe Configuration:** Verify Kubernetes liveness probe checks `/health` with `initialDelaySeconds: 5`.
- [ ] **Secret Encryption:** Store `GEMINI_API_KEY` and `OPENAI_API_KEY` in Kubernetes Secrets or HashiCorp Vault, never hardcoded in images or repos.
