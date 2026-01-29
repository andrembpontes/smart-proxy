# Auto Retry Feature Specification

## Overview
Intelligent retry mechanism that automatically handles proxy failures, timeouts, and errors by attempting alternative proxies. Supports HTTP, HTTPS, SOCKS4, and SOCKS5 proxies.

## Core Requirements

### 1. Retry Strategy
- **Max Attempts**: 5 retry attempts per request (configurable, max 10)
- **Proxy Rotation**: Different proxy used for each retry attempt (when available)
- **Timeout Handling**: 30-second timeout before starting next proxy attempt
- **Race Condition**: Parallel requests with "first response wins" strategy
- **Cancellation Grace**: Don't cancel inflight requests until 2-minute mark OR have a winner (first successful response)
- **Small Pool Handling**: If fewer proxies than attempts, reuse proxies

### 2. Retry Triggers

#### Automatic Retry Conditions
- Connection timeout (>30s)
- Connection refused or DNS resolution failures
- HTTP status codes: 500, 502, 503, 504
- Proxy-specific errors (authentication failures, etc.)
- Network-level errors (socket exceptions)

#### No-Retry Conditions
- HTTP 4xx client errors (400, 401, 403, 404, etc.)
- HTTP 429 rate limiting (handled by rate limiter)
- Successful responses (2xx, 3xx)
- Explicit cancellation by client

### 3. Proxy Selection for Retries

Proxy selection is delegated to `IProxySelector`. Header handling (`X-SP-*`) is done at the request handler level.

```csharp
// Request handler handles headers and delegates to selector
public async Task<Proxy> GetProxyForRequestAsync(
    HttpRequestMessage request,
    IReadOnlyList<string> failedProxies,
    CancellationToken cancellationToken)
{
    // 1. Forced proxy - bypass selector entirely, IGNORE STATE
    if (request.Headers.TryGetValues("X-SP-Proxy-Address", out var forced))
    {
        var proxy = await _proxySelector.GetProxyByAddressAsync(forced.First());
        if (proxy == null)
            throw new ProxyUnavailableException(forced.First());
        // Use proxy regardless of ActiveState - user explicitly requested it
        return proxy;
    }
    
    // 2. Preferred proxies - try these first
    if (request.Headers.TryGetValues("X-SP-Preferred-Proxy-Address", out var preferred))
    {
        foreach (var addr in preferred.First().Split(',').Select(s => s.Trim()))
        {
            if (failedProxies.Contains(addr)) continue;
            var proxy = await _proxySelector.GetProxyByAddressAsync(addr);
            if (proxy != null && proxy.ActiveState == ActiveState.ACTIVE)
                return proxy;
        }
    }
    
    // 3. Normal selection
    return await _proxySelector.SelectProxyAsync(failedProxies, cancellationToken);
}
```

**Retry Loop**:
```csharp
var failedProxies = new List<string>();

for (int attempt = 0; attempt < maxAttempts; attempt++)
{
    var proxy = await GetProxyForRequestAsync(request, failedProxies, cancellationToken);
    var result = await SendRequestThroughProxy(request, proxy);
    
    if (result.Success)
        return result;
    
    failedProxies.Add(proxy.Address);  // Exclude on next retry
}
```

**Key Points**:
- **Request handler** parses headers and decides when to call selector
- Selector only does pure weighted selection, no header logic
- Caller tracks failed proxies in a list

See `specs/proxy_selector.md` for selection algorithm, weighting, and exclusion logic.

### 4. Data Models

#### RetryAttempt
```csharp
public class RetryAttempt
{
    public Guid AttemptId { get; set; }
    public Guid RequestId { get; set; }
    public int AttemptNumber { get; set; }
    public string ProxyAddress { get; set; }
    public DateTime StartTime { get; set; }
    public DateTime? EndTime { get; set; }
    public RetryOutcome Outcome { get; set; }
    public string ErrorMessage { get; set; }
    public TimeSpan? Duration { get; set; }
}
```

#### RetryResult
```csharp
public class RetryResult
{
    public Guid RequestId { get; set; }
    public bool Success { get; set; }
    public int TotalAttempts { get; set; }
    public string FinalProxyAddress { get; set; }
    public HttpResponseMessage FinalResponse { get; set; }
    public List<RetryAttempt> Attempts { get; set; }
    public TimeSpan TotalDuration { get; set; }
}
```

### 5. Service Interfaces

#### IRetryService
```csharp
public interface IRetryService
{
    Task<RetryResult> ExecuteWithRetryAsync(
        HttpRequestMessage request,
        CancellationToken cancellationToken);
    
    Task<RetryStats> GetRetryStatsAsync(TimeSpan period);
    Task<IEnumerable<RetryAttempt>> GetRetryAttemptsAsync(Guid requestId);
}
```

#### IProxySelector
```csharp
public interface IProxySelector
{
    Task<Proxy> SelectProxyAsync(
        IReadOnlyList<string> excludedProxyAddresses,
        CancellationToken cancellationToken);
    
    Task<Proxy?> GetProxyByAddressAsync(string proxyAddress);
    
    void MarkProxyExcluded(string proxyAddress);  // For blocked/banned proxies
}
```

**Note**: Selector does NOT handle `X-SP-*` headers. That's the request handler's job.

See `specs/proxy_selector.md` for full interface definition.

### 6. Configuration

#### appsettings.json
```json
{
  "AutoRetry": {
    "MaxAttempts": 5,
    "TimeoutSeconds": 30,
    "ParallelStartDelaySeconds": 30,
    "CancellationGracePeriodMinutes": 2,
    "RetryableStatusCodes": [500, 502, 503, 504],
    "RetryableExceptions": [
      "TimeoutException",
      "SocketException", 
      "HttpRequestException"
    ]
  }
}
```

### 7. Implementation Details

#### Retry Flow with Race Condition
1. Receive incoming request
2. Select best available proxy
3. Start first request attempt
4. After 30s timeout, start second request with different proxy (in parallel)
5. Continue starting new attempts every 30s with different proxies
6. First successful response wins → return immediately
7. Cancel remaining attempts (unless >2m elapsed)
8. Log all attempts for statistics

#### Parallel Request Management
- **Concurrent Attempts**: Up to 5 requests running simultaneously
- **Response Racing**: First successful response terminates others
- **Cancellation Policy**: Grace period of 2 minutes before forced cancellation
- **Resource Management**: Prevent proxy pool exhaustion

#### Backoff Strategy
- **Linear**: 1s delay between attempts (default)
- **Exponential**: 1s, 2s, 4s delays (configurable)
- **Jitter**: Random ±25% variation to avoid thundering herd

### 8. Statistics & Monitoring

#### Retry Metrics (Prometheus only, not stored in DB)
- **Retry Rate**: Percentage of requests requiring retries
- **Success Rate**: Success rate after all retry attempts
- **Attempt Distribution**: Which attempt number typically succeeds

**Note**: Retries are NOT stored in database. All request data is logged to CSV files. Metrics are computed from CSV or kept in-memory as Prometheus counters.

### 9. Error Handling

#### Retry Exhaustion
- Return last error to client
- If timeout reached before all attempts, return timeout error
- Include retry information in X-SP-* response headers
- Log all attempts to CSV for analytics

#### Proxy Pool Depletion
- Return 503 Service Unavailable if no healthy proxies
- Include diagnostic information about proxy pool status
- Trigger proxy collection service if pool too small

#### Cancellation Handling
- Propagate cancellation to all ongoing attempts
- Clean up partial attempts gracefully
- Update statistics for cancelled requests

### 10. Acceptance Criteria

#### Functional Tests
- [ ] Successful requests work without retries
- [ ] Failed requests retry with different proxies
- [ ] Non-retryable errors don't trigger retries
- [ ] Max attempts respected
- [ ] Timeouts handled correctly

#### Performance Tests
- [ ] Retry overhead <100ms per attempt
- [ ] Can handle 100+ concurrent retry operations
- [ ] Memory usage stable under retry load
- [ ] Database updates don't block retries

#### Integration Tests
- [ ] Works with proxy evaluation service
- [ ] Respects rate limiting during retries
- [ ] Properly integrates with monitoring
- [ ] Configuration requires restart to apply
- [ ] All requests logged to CSV files

### 11. Monitoring & Metrics

#### Prometheus Metrics
- `retry_attempts_total{outcome, attempt_number}` - Retry attempt count
- `retry_success_rate` - Overall retry success rate
- `retry_proxy_performance{proxy}` - Success rate by proxy
- `retry_duration_seconds` - Time spent in retries

#### Health Checks
- Retry service availability
- Proxy pool size health
- Average retry success rate

### 12. X-SP-* Headers

#### Response Headers (added by Smart Proxy)
```
X-SP-Proxy-Address: socks5://10.30.2.1:8080
X-SP-Attempts: 2
```

#### Request Headers (client can provide to override behavior)
| Header | Description |
|--------|-------------|
| `X-SP-Proxy-Address` | Force use of specific proxy (ignores ALL state checks - BLOCKED, BANNED, etc.) |
| `X-SP-Attempts` | Override retry count (capped at 10) |
| `X-SP-Preferred-Proxy-Address` | Comma-separated list of proxies to try first, then continue with pool |

**Important**: All `X-SP-*` headers are stripped before forwarding to target.

#### Override Behavior
- `X-SP-Proxy-Address`: Uses ONLY that proxy, fails if unavailable (no fallback)
- `X-SP-Attempts`: Capped at configured maximum (default 10)
- `X-SP-Preferred-Proxy-Address`: Try these first in order, then continue with normal selection

### 13. Request Logging (CSV)

All requests are logged to CSV files for analytics. Stats in SQLite are computed from these files.

#### CSV File Format
- **Location**: `requests/` directory
- **Naming**: `{timestamp}-requests.{random6}.csv` (e.g., `2024-01-28T10-00-00Z-requests.a1b2c3.csv`)
- **Rotation**: New file when size reaches 100MB or hourly
- **Buffering**: Flush every 60 seconds or when buffer reaches 100MB
- **Writer**: Single singleton `ICsvRequestWriter` manages all writes (no concurrent file access)
- **Disk Full**: Throws exception (acceptable failure mode)

#### CSV Columns
```csv
timestamp,proxy_address,target_url,target_domain_group,status_code,latency_ms,success,error_message,request_headers,response_headers
```

#### Header Serialization
- `request_headers` and `response_headers` are JSON objects: `{"Header-Name": "value", ...}`
- Multi-value headers: `{"Accept": "text/html, application/json"}`

#### In-Memory Buffer
- Last 100 requests kept in circular buffer
- Includes request and response body (capped at 1MB each, 2MB total)
- Exposed via Admin API and UI for debugging
