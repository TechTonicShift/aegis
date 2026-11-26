# Migration from Direct APIs & Legacy Proxies

This guide outlines the 2-minute migration path for transitioning production applications from direct model API calls (OpenAI, Gemini, Anthropic) or legacy proxies to Aegis AI Gateway.

---

## 1. Migrating from Direct OpenAI API Calls

Because Aegis matches the OpenAI Chat Completions REST spec byte-for-byte, migrating requires changing only the `base_url` parameter in your client initialization.

### Before: Direct OpenAI Integration
```python
import os
from openai import OpenAI

# Direct call to public OpenAI servers
client = OpenAI(
    api_key=os.environ.get("OPENAI_API_KEY")
)
```

### After: Routed via Aegis Gateway
```python
from openai import OpenAI

# Routed through Aegis reverse proxy
client = OpenAI(
    base_url="https://aegis.internal.company.com/v1",  # Or http://localhost:8000/v1
    api_key="not-needed"  # Handled centrally by Aegis
)
```

### Immediate Gains:
* Repetitive queries drop from $1,200\text{ ms}$ to $< 1\text{ ms}$.
* Rate limits (HTTP 429) no longer crash client code (failover to secondary models).
* Live telemetry visible in the `/dashboard`.

---

## 2. Migrating from Direct Google Gemini SDK (`google-generativeai`)

If your application currently uses Google's proprietary Python SDK:

### Before: Direct Gemini SDK
```python
import google.generativeai as genai

genai.configure(api_key=os.environ["GEMINI_API_KEY"])
model = genai.GenerativeModel("gemini-1.5-flash")
response = model.generate_content("How do I configure Docker networking?")
print(response.text)
```

### After: Standard OpenAI SDK via Aegis
```python
from openai import OpenAI

# Aegis maps standard chat requests to Gemini upstream automatically
client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="not-needed"
)

response = client.chat.completions.create(
    model="gemini-3.5-flash",
    messages=[{"role": "user", "content": "How do I configure Docker networking?"}]
)
print(response.choices[0].message.content)
```

### Immediate Gains:
* Standardizes your codebase on the universal OpenAI REST schema.
* Gain dense vector caching and multi-model circuit breaker failover.

---

## 3. Zero-Downtime Cutover Strategy

For high-throughput enterprise systems handling live customer traffic:

```mermaid
flowchart LR
    Traffic["Inbound Production Traffic"] --> DNS["DNS / Ingress Routing\n(Weighted Route53 / Cloudflare)"]
    DNS -->|Phase 1: 5% Canary| Aegis["Aegis Gateway Cluster"]
    DNS -->|Phase 1: 95% Main| Legacy["Direct Upstream APIs"]
    
    Aegis --> Health{"Verify Cache Hit Ratio > 50%\n& Error Rate == 0%"}
    Health -- "PASS" --> ScaleUp["Ramp Traffic: 5% -> 25% -> 50% -> 100%"]
    Health -- "FAIL" --> Rollback["Instant DNS Rollback to 0%"]
```

1. **Deploy Aegis Cluster:** Stand up Aegis pods with `SIMILARITY_THRESHOLD=0.82` and configure upstream API keys in environment secrets.
2. **Canary Verification (5% Traffic):** Route 5% of application traffic through the gateway. Monitor `/dashboard` and `/metrics` for hit ratios and zero 5xx error spikes.
3. **Stepwise Ramp (25% $\to$ 100%):** Gradually increase traffic over 30 minutes as the semantic cache warms up.
4. **Verification & Audit:** Confirm monthly API invoice reductions and latency drops.
