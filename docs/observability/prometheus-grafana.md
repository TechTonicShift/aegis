# Prometheus & Grafana Monitoring Architecture

In enterprise production clusters, operational telemetry must integrate seamlessly with central monitoring stacks (Prometheus, Grafana, Datadog). 

Aegis provides a dedicated Prometheus metrics exposition endpoint and pre-built Grafana dashboards.

---

## 1. Prometheus Metrics Specification

Aegis exports OpenMetrics/Prometheus compliant metrics:

```text
# HELP aegis_requests_total Total number of chat completion requests processed
# TYPE aegis_requests_total counter
aegis_requests_total{status="hit",provider="semantic_cache"} 986
aegis_requests_total{status="miss",provider="gemini"} 314
aegis_requests_total{status="miss",provider="openai"} 120

# HELP aegis_tokens_saved_total Total prompt and completion tokens saved via semantic caching
# TYPE aegis_tokens_saved_total counter
aegis_tokens_saved_total 62400

# HELP aegis_cost_saved_usd Total estimated LLM API expenditures avoided in USD
# TYPE aegis_cost_saved_usd counter
aegis_cost_saved_usd 0.1248

# HELP aegis_circuit_breaker_state Current state of upstream provider circuit breakers (0=CLOSED, 1=HALF_OPEN, 2=OPEN)
# TYPE aegis_circuit_breaker_state gauge
aegis_circuit_breaker_state{provider="gemini"} 0
aegis_circuit_breaker_state{provider="openai"} 0

# HELP aegis_cache_entries_active Number of active vectors in semantic cache
# TYPE aegis_cache_entries_active gauge
aegis_cache_entries_active 434

# HELP aegis_request_duration_seconds End-to-end request latency distribution
# TYPE aegis_request_duration_seconds histogram
aegis_request_duration_seconds_bucket{le="0.001",status="hit"} 982
aegis_request_duration_seconds_bucket{le="0.005",status="hit"} 986
aegis_request_duration_seconds_bucket{le="0.5",status="miss"} 12
aegis_request_duration_seconds_bucket{le="1.5",status="miss"} 410
aegis_request_duration_seconds_bucket{le="+Inf"} 1420
```

---

## 2. Prometheus Scraping Configuration (`prometheus.yml`)

Add the Aegis scrape job to your Prometheus server configuration:

```yaml
global:
  scrape_interval: 10s
  evaluation_interval: 10s

scrape_configs:
  - job_name: "aegis-gateway"
    metrics_path: "/metrics"
    static_configs:
      - targets: ["aegis-service.aegis-system.svc.cluster.local:8000"]
        labels:
          environment: "production"
          service: "aegis-ai-gateway"
```

---

## 3. Recommended Prometheus Alerting Rules

Configure automated Alertmanager rules to detect upstream degradation before users are impacted:

```yaml
groups:
  - name: AegisGatewayAlerts
    rules:
      - alert: LLMCircuitBreakerTripped
        expr: aegis_circuit_breaker_state > 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Upstream LLM Provider Circuit Breaker Tripped"
          description: "Provider {{ $labels.provider }} circuit breaker transitioned to OPEN state."

      - alert: HighCacheMissRate
        expr: (sum(rate(aegis_requests_total{status="miss"}[5m])) / sum(rate(aegis_requests_total[5m]))) > 0.80
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "Semantic Cache Hit Ratio Dropped Below 20%"
          description: "Over 80% of requests are resulting in cache misses over the last 15 minutes."

      - alert: UpstreamLatencyDegraded
        expr: histogram_quantile(0.90, sum(rate(aegis_request_duration_seconds_bucket{status="miss"}[5m])) by (le)) > 2.5
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Upstream LLM P90 Latency Exceeds 2.5s"
          description: "P90 latency on cache misses has spiked above 2.5 seconds."
```

---

## 4. Ready-to-Import Grafana Dashboard Architecture

```mermaid
flowchart TD
    subgraph GrafanaDashboard ["Aegis Production Grafana Dashboard"]
        subgraph Row1 ["Row 1: Executive KPI Meters"]
            G1["Global Hit Ratio: 69.4% (Gauge)"]
            G2["Monthly Cost Saved: $4,280 USD (Stat)"]
            G3["Tokens Intercepted: 2.14B (Stat)"]
        end
        
        subgraph Row2 ["Row 2: Latency & Throughput"]
            G4["P50 / P90 / P99 Latency Heatmap\n(Cache Hit vs Miss)"]
            G5["Requests Per Second by Provider\n(Stacked Graph)"]
        end

        subgraph Row3 ["Row 3: Upstream Provider Health"]
            G6["Circuit Breaker States (Discrete Bar)"]
            G7["HTTP 429 Rate Limit Errors over Time"]
        end
    end
```

### Essential PromQL Queries for Dashboards:

* **Real-Time Hit Ratio:**
  ```promql
  sum(rate(aegis_requests_total{status="hit"}[5m])) 
  / 
  sum(rate(aegis_requests_total[5m])) * 100
  ```

* **P99 Cache Hit Latency ($< 1\text{ ms}$):**
  ```promql
  histogram_quantile(0.99, sum(rate(aegis_request_duration_seconds_bucket{status="hit"}[5m])) by (le))
  ```

* **P90 Upstream Model Latency:**
  ```promql
  histogram_quantile(0.90, sum(rate(aegis_request_duration_seconds_bucket{status="miss"}[5m])) by (le))
  ```
