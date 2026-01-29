# Questions Round 3

Based on your spec review feedback, I have some clarifying questions.

---

## Admin UI / Blazor

### Q1: SignalR with Blazor Server
You asked if SignalR is required with Blazor. **Blazor Server uses SignalR by default** for all UI interactions (it's how the server renders and sends DOM diffs to the browser). 

The question is whether we need **additional** SignalR hubs for real-time data updates (e.g., live request feed, proxy state changes) or if polling/manual refresh is sufficient.

**Options**:
- **A)** Use Blazor Server's built-in SignalR + periodic polling for data refresh
- **B)** Use Blazor Server's built-in SignalR + custom hub for push updates (new requests, state changes)
- **C)** Switch to Blazor WebAssembly (no SignalR dependency, client-side rendering)

**Answer**:  I'm fine with Blazor WebAssembly if that simplifies the codebase. 

---

## Proxy Selector - O(1) Selection

### Q2: Precomputed Weight Structure
For O(1) proxy selection, I'm thinking of a **prefix-sum array** approach:

```
Proxies: [A, B, C, D]
Weights: [0.4, 0.3, 0.2, 0.1]
Prefix:  [0.4, 0.7, 0.9, 1.0]

Selection: random(0,1) = 0.65 → binary search → proxy B
```

This gives O(log n) selection with binary search, or true O(1) with alias method.

**Questions**:
- **Q2a)** Is O(log n) via binary search acceptable, or do you want true O(1) via alias method?
- **Q2b)** How often should we recompute weights? Options:
  - Every N seconds (e.g., every 30s)
  - After N requests
  - After any proxy state change (blocked/banned)
- **Q2c)** When a proxy is blocked/banned mid-interval, should we:
  - Mark it excluded in-place (skip during selection, recompute later)
  - Trigger immediate recompute

**Answer Q2a**: Proxies are expected to be thousands, so O(log n) is NOT acceptable. True O(1) is required.
**Answer Q2b**: Recomputing every 5m is acceptable.
**Answer Q2c**: Mark it excluded in-place.

I'm not sure about the alias method. can you explain it in detail and provide flow examples? how does this weight / prefix work? I'm not sure I understand it.

---

## Proxy Selector - Retry Integration

### Q3: IProxySelector.AcquireProxyForRequest Interface
You mentioned `IProxySelector.acquireProxyForRequest(Request, retryAttempt): Task<Proxy>`

**Questions**:
- **Q3a)** Should the selector track which proxies were already used for this request (to avoid reuse), or should the caller pass excluded proxies?
  - Option A: `AcquireProxyForRequest(request, retryAttempt, excludedProxies[])`
  - Option B: `AcquireProxyForRequest(requestId, retryAttempt)` - selector tracks internally
- **Q3b)** For the weighted selection, should retry attempts use different weights (e.g., attempt 1 favors best, attempt 3 is more random), or same weights for all attempts?

**Answer Q3a**: Option B
**Answer Q3b**: No preference. keep simple

---

## Eval Proxy - Evaluator Interface

### Q4: WhoAmIProxyEvaluator Configuration
You mentioned `WhoAmIProxyEvaluator : IProxyEvaluator` receives configs via DI.

**Question**: Should we support multiple evaluator types simultaneously (e.g., WhoAmI + custom health check), or is it always exactly one evaluator configured at startup?

**Answer**: lets start with one evaluator and add more later if needed. in the future we might want to combine result of multiple evaluators, but for now let's keep it simple.

---

## Admin API - Domain Rate Limits

### Q5: PUT /api/domains/{domain} Rate Limit Fields
What fields should be settable via PUT?

**Proposed fields**:
```json
{
  "maxTokens": 10,
  "refillRatePerSecond": 1.0,
  "resetRateMultiplier": true  // optional: reset adaptive multiplier to 1.0
}
```

**Question**: Is this sufficient, or do you want additional fields (e.g., pause duration, custom circuit breaker settings per domain)?

**Answer**: this sounds enough. tokens are an implementation detail prefer maxRequestsPerSecond and maxBurstSize

---

## Deployment - Ports

### Q6: Port Configuration Clarity
You specified:
- Port 80: Admin UI + Admin API + OpenAPI docs
- Port 8090: HTTP proxy

**Questions**:
- **Q6a)** Should these ports be configurable via environment variables, or hardcoded?
- **Q6b)** For Docker, should we expose both ports, or just 80 with proxy on internal network only?

**Answer Q6a**: ENV VARS configurable
**Answer Q6b**: expose both ports

---

## CSV Request Logging

### Q7: Domain Group in CSV
You want `domain_group` as a metric dimension. Should we also add it to the CSV request log columns?

**Current CSV columns**: timestamp, proxy_address, target_url, status_code, latency_ms, success, attempts, request_body, response_body

**Proposed addition**: domain_group

**Answer**: YES! good catch!

---

## General

### Q8: Enum Serialization
You want all enums serialized as strings. Should enum values be:
- **UPPER_CASE**: `"ACTIVE"`, `"BLOCKED"`, `"PASS"`
- **PascalCase**: `"Active"`, `"Blocked"`, `"Pass"`
- **camelCase**: `"active"`, `"blocked"`, `"pass"`

**Answer**: use whatver dotnet default

Convert Enums to Strings with JsonStringEnumConverter
To convert enums to strings in API responses so the above role would return the value "role": "Admin", add a call to .AddJsonOptions() after services.AddControllers() in the Program.cs file, and add a new JsonStringEnumConverter() to the JsonSerializerOptions.Converters list like the following.

services.AddControllers().AddJsonOptions(x =>
{
    // serialize enums as strings in api responses (e.g. Role)
    x.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter());
});

