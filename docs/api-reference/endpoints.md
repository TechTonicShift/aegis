# Complete API Reference & Wire Specifications

Aegis implements strict wire-compatibility with the OpenAI Chat Completions REST API standard, supplemented with enterprise telemetry and cache administration endpoints.

---

## 1. `POST /v1/chat/completions`

Primary inference endpoint. Intercepts queries via dense vector cosine similarity and routes cache misses through the circuit breaker cascade.

### Request Headers
| Header | Required | Type | Description |
| :--- | :---: | :--- | :--- |
| `Content-Type` | **Yes** | `string` | Must be `application/json`. |
| `Authorization` | Optional | `string` | `Bearer <virtual-key>` (e.g. `Bearer aegis-sk-live-1234`). |

### Request Payload (`ChatCompletionRequest`)
```json
{
  "model": "gpt-4o-mini",
  "messages": [
    {
      "role": "system",
      "content": "You are a cloud architect assistant."
    },
    {
      "role": "user",
      "content": "How do I configure bridge networking in Docker?"
    }
  ],
  "temperature": 0.7,
  "max_tokens": 1024,
  "stream": false
}
```

### Response Headers
```http
HTTP/1.1 200 OK
Content-Type: application/json
X-Aegis-Cache: HIT
X-Aegis-Similarity: 0.9412
X-Aegis-Latency-Ms: 0.18
X-Aegis-Provider: aegis_semantic_cache
X-Aegis-Tokens-Saved: 48
```

### Successful Response Body (`200 OK`)
```json
{
  "id": "chatcmpl-aegis-9a4f21b",
  "object": "chat.completion",
  "created": 1732185600,
  "model": "gpt-4o-mini",
  "provider_used": "aegis_semantic_cache",
  "cached": true,
  "latency_ms": 0.18,
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "To configure bridge networking in Docker..."
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 12,
    "completion_tokens": 36,
    "total_tokens": 48
  }
}
```

### Standard Error Responses

#### HTTP 422 Unprocessable Entity (Malformed Schema)
```json
{
  "detail": [
    {
      "loc": ["body", "messages"],
      "msg": "field required",
      "type": "value_error.missing"
    }
  ]
}
```

#### HTTP 429 Too Many Requests (Rate Limit Breached)
```json
{
  "error": {
    "message": "Token bucket rate limit exceeded. Retry after 2.4 seconds.",
    "type": "rate_limit_error",
    "param": null,
    "code": "rate_limit_exceeded"
  }
}
```

#### HTTP 503 Service Unavailable (All Providers Tripped)
```json
{
  "error": {
    "message": "All upstream model providers in cascade are currently degraded or rate limited.",
    "type": "circuit_breaker_open",
    "param": null,
    "code": "all_providers_unavailable"
  }
}
```

---

## 2. `GET /v1/models`

Enumerates all active and fallback models supported by registered provider cascades.

### Response (`200 OK`)
```json
{
  "object": "list",
  "data": [
    {"id": "gpt-4o-mini", "object": "model", "owned_by": "openai"},
    {"id": "gpt-4o", "object": "model", "owned_by": "openai"},
    {"id": "gemini-3.5-flash-lite", "object": "model", "owned_by": "google"},
    {"id": "gemini-1.5-pro", "object": "model", "owned_by": "google"},
    {"id": "aegis-auto", "object": "model", "owned_by": "aegis"}
  ]
}
```

---

## 3. `GET /health`

Liveness and readiness health probe for Kubernetes kubelet and load balancers.

### Response (`200 OK`)
```json
{
  "status": "healthy",
  "service": "aegis-ai-gateway",
  "active_providers": ["gemini", "openai", "mock"],
  "vector_store_ready": true
}
```

---

## 4. `GET /metrics`

Returns live telemetry, cache hit ratios, token savings, avoided costs, and circuit breaker finite state machines.

### Response (`200 OK`)
```json
{
  "cache": {
    "total_cached_entries": 434,
    "total_queries": 1420,
    "total_hits": 986,
    "hit_ratio_percent": 69.44,
    "total_tokens_saved": 62400,
    "estimated_cost_saved_usd": 0.1248,
    "recent_queries": [
      {
        "time": "14:22:10",
        "prompt": "user: How to configure Docker container networking?",
        "cached": true,
        "provider": "aegis_semantic_cache",
        "latency_ms": 0.18,
        "tokens_saved": 22
      }
    ]
  },
  "circuit_breakers": {
    "gemini": {
      "name": "gemini",
      "state": "CLOSED",
      "failure_count": 0,
      "success_count": 434,
      "last_failure_time": 0.0,
      "cooldown_seconds": 30.0
    },
    "openai": {
      "name": "openai",
      "state": "CLOSED",
      "failure_count": 0,
      "success_count": 0,
      "last_failure_time": 0.0,
      "cooldown_seconds": 30.0
    }
  }
}
```

---

## 5. `POST /cache/clear`

Flushes all indexed vectors from memory and resets telemetry counters.

### Response (`200 OK`)
```json
{
  "status": "cache_flushed",
  "evicted_entries": 434
}
```

---

## 6. `GET /dashboard`

Serves the interactive dark-mode control plane SPA, featuring live polling, interactive query sandbox, and circuit breaker badges.
