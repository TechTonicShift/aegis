# Security, Authentication & Enterprise Guardrails

Connecting client applications directly to commercial LLM APIs introduces severe enterprise security liabilities: API keys leak into client-side code, users inadvertently paste personally identifiable information (PII) into prompts, and rogue clients can drain enterprise API budgets without rate controls.

Aegis AI Gateway acts as a hardened **Security and Governance Firewall** for all outbound inference traffic.

---

## 1. Virtual API Keys & Tenant Isolation

Aegis abstracts away upstream provider secrets. Client applications do not possess raw OpenAI or Google Gemini API keys. Instead, clients authenticate to Aegis using **Virtual API Keys**:

```http
POST /v1/chat/completions HTTP/1.1
Host: gateway.internal.corp:8000
Authorization: Bearer aegis-sk-live-7f89b4a1c3e042d8
Content-Type: application/json
```

```mermaid
flowchart LR
    Client["Client App / Web Frontend"] 
    -->|Virtual Key: aegis-sk-live-1234| Ingress["Aegis Security Firewall"]
    
    subgraph SecureVault ["Aegis Gateway Core (Vault / Env)"]
        Ingress --> AuthValidate{"Validate Key & Check Tenant Quotas"}
        AuthValidate --> UpstreamSecrets[("Encrypted Upstream Secrets\nOPENAI_API_KEY\nGEMINI_API_KEY")]
    end

    UpstreamSecrets -->|Upstream Authentication| Provider["Upstream LLM Provider"]
```

### Key Management Capabilities
* **Instant Revocation:** Compromised virtual keys can be revoked immediately in Aegis without rotating upstream provider credentials.
* **Per-Tenant Scoping:** Assign different virtual keys to different internal services, teams, or microservices with dedicated token budgets.
* **Environment Separation:** Support for `aegis-sk-dev-...`, `aegis-sk-stage-...`, and `aegis-sk-live-...`.

---

## 2. Token-Bucket Rate Limiting

To prevent DoS attacks and runaway client loops from exhausting API quotas, Aegis enforces a high-performance **Token Bucket Rate Limiting Algorithm**:

```mermaid
flowchart TD
    Req["Inbound Request"] --> CheckBucket{"Tokens in Bucket >= 1 ?"}
    CheckBucket -- "YES" --> Consume["Consume 1 Token\nProceed to Inference"]
    CheckBucket -- "NO" --> Reject["Reject Request (HTTP 429)\nRetry-After: N seconds"]
    
    Clock["Replenishment Timer\n(+r tokens/sec)"] --> FillBucket["Replenish Bucket\nUp to Burst Capacity (C)"]
    FillBucket --> CheckBucket
```

### Mathematical Formulation
Let each tenant's bucket possess:
* Maximum capacity: $C$ tokens (burst ceiling).
* Replenishment rate: $r$ tokens per second.
* Last update timestamp: $t_{\text{last}}$.
* Current token count: $b(t)$.

Upon an arrival at time $t_{\text{now}}$:

$$b(t_{\text{now}}) = \min\left(C, \; b(t_{\text{last}}) + r \cdot (t_{\text{now}} - t_{\text{last}})\right)$$

If $b(t_{\text{now}}) \ge 1$:
$$b(t_{\text{now}}) \leftarrow b(t_{\text{now}}) - 1, \quad t_{\text{last}} \leftarrow t_{\text{now}} \implies \text{Request Granted}$$

If $b(t_{\text{now}}) < 1$:
$$\text{Request Denied} \implies \text{HTTP 429 Too Many Requests}$$

---

## 3. PII & Sensitive Secret Redaction (DLP)

Enterprise compliance (GDPR, HIPAA, SOC 2) mandates that sensitive customer data and credentials must never leave enterprise boundaries or be ingested into third-party LLM training corpuses.

Aegis includes an embedded **Data Loss Prevention (DLP)** regex sanitizer that intercepts prompts before vectorization and upstream dispatch:

```text
Pattern Name              | Regular Expression Match Target                | Masking Replacement
-------------------------------------------------------------------------------------------------
Credit Card Numbers       | \b(?:\d{4}[ -]?){3}\d{4}\b                     | [REDACTED_CREDIT_CARD]
US Social Security (SSN)  | \b\d{3}-\d{2}-\d{4}\b                          | [REDACTED_SSN]
API Keys & Private Tokens | \b(?:sk-[a-zA-Z0-9]{32,}|ghp_[a-zA-Z0-9]{36})\b| [REDACTED_SECRET_KEY]
Email Addresses           | \b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z]{2,}\b| [REDACTED_EMAIL]
```

### Processing Flow:
1. Inbound prompt: *"Customer John Doe with SSN 123-45-6789 requested password reset for john@example.com"*.
2. Aegis DLP sanitizer redacts: *"Customer John Doe with SSN [REDACTED_SSN] requested password reset for [REDACTED_EMAIL]"*.
3. Vectorization and upstream inference execute against the sanitized prompt.
4. Compliance guarantee: Sensitive credentials and PII never traverse public network boundaries to third-party model providers.
