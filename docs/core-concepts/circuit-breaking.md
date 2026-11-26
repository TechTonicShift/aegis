# Multi-Model Circuit Breaker & Failover Cascade

Frontier Large Language Model providers operate under extreme load. In production, applications consuming LLM APIs frequently encounter **HTTP 429 (Rate Limit Exceeded)**, **HTTP 503 (Service Unavailable)**, model capacity spikes, and TCP connection timeouts.

Without an automated resilience layer, upstream errors propagate directly to users, crashing interactive applications and degrading customer trust.

---

## The Three-State Finite State Machine (FSM)

Aegis adapts the industry-standard **Netflix Hystrix / Resilience4j** circuit breaker pattern specifically for AI model providers. Each upstream provider adapter (Gemini, OpenAI, Anthropic, Ollama) is encapsulated within an independent Three-State Finite State Machine:

```mermaid
stateDiagram-v2
    [*] --> CLOSED: System Startup

    state CLOSED {
        [*] --> Monitoring
        Monitoring --> Monitoring: Success (reset error count)
        Monitoring --> Breached: Error Detected
    }

    CLOSED --> OPEN: Consecutive Failures >= failure_threshold (3)
    
    state OPEN {
        [*] --> FastFail
        FastFail --> FastFail: All requests skipped (0ms latency penalty)
    }

    OPEN --> HALF_OPEN: Elapsed Time >= recovery_timeout (30s)

    state HALF_OPEN {
        [*] --> SingleProbe
        SingleProbe --> ProbeSuccess: Probe returns 200 OK
        SingleProbe --> ProbeFailed: Probe returns 429/5xx
    }

    HALF_OPEN --> CLOSED: ProbeSuccess (Provider Restored)
    HALF_OPEN --> OPEN: ProbeFailed (Cooldown Restarted)
```

### State Behavior Breakdown

| Circuit State | Outbound Traffic Behavior | Provider Health Status | Error Penalty |
| :--- | :--- | :--- | :--- |
| **`CLOSED`** | All inference requests proceed normally to upstream API. | **Healthy (Normal)** | Consecutive errors tracked. |
| **`OPEN`** | Traffic is instantly blocked; `can_call()` returns `False`. | **Unhealthy (Outage / Rate Limited)** | **0 ms (Zero latency penalty, fast-fail)** |
| **`HALF_OPEN`** | Permits exactly one trial probe request through. | **Testing Recovery** | Validates upstream health without storming. |

---

## Mathematical Cooldown with Jittered Exponential Backoff

When an upstream provider is overwhelmed, having multiple gateway instances simultaneously probe the provider at the exact same second can trigger an immediate secondary rate limit spike (probe collision).

To avoid this, Aegis computes recovery cooldown periods using **Exponential Backoff with Full Jitter**:

$$T_{\text{cooldown}} = \min\left(T_{\max}, \; T_0 \cdot 2^{k}\right) + \mathcal{U}(0, J)$$

Where:
* $T_0$ is the base recovery timeout (default $30\text{ seconds}$).
* $k$ is the number of consecutive circuit trips.
* $T_{\max}$ is the ceiling cooldown (default $300\text{ seconds}$).
* $\mathcal{U}(0, J)$ is a uniform random jitter interval between $0$ and $J$ seconds (default $J = 5\text{ s}$).

By spreading recovery probes evenly across the time domain, upstream capacity recovers smoothly without thundering-herd re-trips.

---

## Upstream Failure Categorization

Aegis categorizes upstream exceptions into **Trippable** and **Non-Trippable** errors:

```text
Exception Type                | HTTP Code | Circuit Action    | Explanation
-----------------------------------------------------------------------------------------
RateLimitExceeded             | 429       | Record Failure    | Provider quota exhausted.
ServiceUnavailable / Bad Gate | 502, 503  | Record Failure    | Upstream outage or maintenance.
Gateway Timeout / Timeout     | 504, N/A  | Record Failure    | Provider hangs on forward pass.
ContextLengthExceeded         | 400       | Bypass Circuit    | User prompt exceeds max tokens.
InvalidAuthentication         | 401       | Bypass Circuit    | Invalid API key (config error).
```

Only infrastructural and capacity failures (429, 5xx, timeouts) increment the failure counter. Client payload errors (e.g. invalid JSON, prompt too long) do not trip the circuit breaker.

---

## The Multi-Provider Fallback Cascade

When a primary provider trips its circuit breaker to `OPEN`, Aegis does not fail the request. Instead, it activates its **Multi-Model Fallback Cascade**:

```mermaid
flowchart TD
    Req["Inbound Request\n(Cache Miss)"] --> P1{"Primary Provider\n(Google Gemini 3.5 Flash)"}
    
    P1 -- "Healthy (CLOSED)" --> UP1["Execute Gemini API"]
    UP1 --> Done["Return 200 OK to Client"]
    
    P1 -- "Tripped (OPEN) or 429 Error" --> P2{"Secondary Provider\n(OpenAI GPT-4o-mini)"}
    P2 -- "Healthy (CLOSED)" --> UP2["Execute OpenAI API"]
    UP2 --> Done
    
    P2 -- "Tripped (OPEN) or 429 Error" --> P3{"Tertiary Fallback\n(Local Ollama / Mock)"}
    P3 --> UP3["Execute Local Fallback"]
    UP3 --> Done
```

### Cascade Execution Timing
Because an `OPEN` circuit breaker fast-fails in $< 0.001\text{ ms}$, escalating from a broken Gemini provider to an active OpenAI provider occurs in **under 20 ms**, completely transparent to the end-user application.
