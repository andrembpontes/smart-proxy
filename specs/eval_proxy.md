# Proxy Evaluation Feature Specification

## Overview
Continuous evaluation of public proxy servers to determine availability, correctness, and performance. Supports HTTP, HTTPS, SOCKS4, and SOCKS5 proxies.

## Core Requirements

### 1. Proxy State Machine

#### Persistent States (stored in SQLite)

**ACTIVE_STATE** (mutually exclusive):
| State | Description |
|-------|-------------|
| `ACTIVE` | Available for testing and potential use |
| `BLOCKED` | Temporarily disabled, auto-transitions to ACTIVE after `BLOCKED_UNTIL` |
| `BANNED` | Permanently disabled until manually unbanned |

**EVAL_STATE** (evaluation result):
| State | Description |
|-------|-------------|
| `PASS` | Good to use, no content modification |
| `TAMPERED` | Good to use, but content may be modified (ads appended) |
| `WRONG` | Not usable, failed evaluation |
| `PENDING` | Not yet evaluated |

#### Runtime States (computed in-memory, not persisted)
| State | Condition |
|-------|-----------|
| `READY` | ACTIVE_STATE=ACTIVE AND EVAL_STATE IN (PASS, TAMPERED) |
| `WAITING_TEST` | ACTIVE_STATE=ACTIVE AND EVAL_STATE=PENDING |
| `DISABLED` | ACTIVE_STATE IN (BLOCKED, BANNED) |

#### State Transitions
- `EVAL=WRONG` → Set `ACTIVE_STATE=BLOCKED`, `BLOCKED_UNTIL=now+15m`, `BLOCKED_REASON="Failed evaluation"`
- `BLOCKED` proxy expires (`now > BLOCKED_UNTIL`) → Set `ACTIVE_STATE=ACTIVE`
- `BLOCKED` proxy passes evaluation → Set `ACTIVE_STATE=ACTIVE`, update `EVAL_STATE`
- 10 consecutive `WRONG` evaluations → Set `ACTIVE_STATE=BANNED`, `BANNED_REASON="10 consecutive failed evaluations"`

### 2. Proxy Testing Framework
- **Test Target**: Self-hosted traefik/whoami Docker container (HTTPS in production, HTTP for local testing)
- **Test Method**: Send request through proxy with unique nonce query parameter
- **Proxy Types**: HTTP, HTTPS, SOCKS4, SOCKS5 (no SOCKS authentication support)
- **IPv4 Only**: Only IPv4 addresses supported
- **Response Classification**: PASS, TAMPERED, WRONG
- **Evaluation Rate**: 10 evaluations per second (configurable)
- **Queue-Based**: Proxies evaluated in order of `lastEvaluatedAt` timestamp

### 3. Response Classification Logic

#### PASS Response
- HTTP status 200
- Response contains exact expected nonce
- No content modifications detected
- Response time within acceptable limits

#### TAMPERED Response  
- HTTP status 200
- Expected nonce found in response
- Additional content appended (beginning or end - any append is acceptable)
- Original content intact

#### WRONG Response
- HTTP status != 200
- Expected nonce missing or modified
- Malformed response
- Timeout or connection errors

### 4. Test Implementation Details

#### Test Request Format
```
GET /?test={guid}&proxy={proxy_address}&timestamp={unix_timestamp}
Host: {test_target}
User-Agent: SmartProxy-Eval/1.0
```

#### Test Target Configuration
- **Protocol**: HTTPS only (all real targets will be HTTPS)
- **Nonce Format**: Simple GUID as query parameter `?test={guid}`
- **Expected Response**: JSON with request details including the GUID
- **Validation**: Verify GUID appears unmodified in response

#### Expected Response Pattern
```json
{
  "request": {
    "method": "GET",
    "path": "/",
    "query": "test={guid}&proxy={proxy_address}&timestamp={timestamp}"
  }
}
```

### 5. Performance Metrics Collection
- **Latency**: Request round-trip time in milliseconds
- **Success Rate**: Percentage of successful tests over time
- **Availability**: Uptime percentage
- **Error Types**: Categorization of failure reasons

### 6. Data Models

#### Proxy
```csharp
public class Proxy
{
    public string Address { get; set; }              // e.g., "socks5://10.30.2.1:80"
    public ProxyType Type { get; set; }              // HTTP, HTTPS, SOCKS4, SOCKS5
    public string Host { get; set; }
    public int Port { get; set; }
    public string? Country { get; set; }             // ISO 3166-1 alpha-2 (e.g., "US")
    public string SourceName { get; set; }           // e.g., "FreeProxyList", "CSV"
    
    // State
    public ActiveState ActiveState { get; set; }     // ACTIVE, BLOCKED, BANNED
    public EvalState EvalState { get; set; }         // PASS, TAMPERED, WRONG, PENDING
    public DateTime? BlockedUntil { get; set; }
    public string? BlockedReason { get; set; }
    public string? BannedReason { get; set; }
    public int ConsecutiveWrongCount { get; set; }
    
    // Timestamps
    public DateTime FirstSeen { get; set; }
    public DateTime LastSeen { get; set; }
    public DateTime? LastEvaluatedAt { get; set; }
    
    // Stats (computed from CSV, stored for quick access)
    public double SuccessRate { get; set; }
    public int AverageLatencyMs { get; set; }
    public long TotalRequests { get; set; }
    public long ErrorCount { get; set; }
}

public enum ActiveState { ACTIVE, BLOCKED, BANNED }
public enum EvalState { PENDING, PASS, TAMPERED, WRONG }
public enum ProxyType { HTTP, HTTPS, SOCKS4, SOCKS5 }
```

#### ProxyTestResult
```csharp
public class ProxyTestResult
{
    public Guid TestId { get; set; }
    public string ProxyAddress { get; set; }
    public DateTime TestTimestamp { get; set; }
    public EvalState Outcome { get; set; }           // PASS, TAMPERED, WRONG
    public int LatencyMs { get; set; }
    public string? ErrorMessage { get; set; }
}
```

### 7. Configuration

#### appsettings.json
```json
{
  "EvalProxy": {
    "TestTargetUrl": "http://whoami:8443",
    "TestTimeoutSeconds": 30,
    "EvaluationsPerSecond": 10,
    "ActiveProxyIntervalSeconds": 300,
    "BlockedProxyIntervalSeconds": 900,
    "BlockedDurationSeconds": 900,
    "ConsecutiveWrongThreshold": 10,
    "PerformanceThresholdMs": 5000
  }
}
```

### 8. Service Architecture

**Separation of Concerns**:
- `IProxyEvaluator` - Interface for testing a single proxy (different implementations for different test types)
- `ProxyEvaluatorService` - Orchestrates queue, triggers evaluations, updates proxy state

#### IProxyEvaluator (just tests one proxy)
```csharp
public interface IProxyEvaluator
{
    Task<ProxyTestResult> TestProxyAsync(Proxy proxy, CancellationToken cancellationToken);
}
```

#### WhoAmIProxyEvaluator (concrete implementation)
```csharp
public class WhoAmIProxyEvaluator : IProxyEvaluator
{
    private readonly IConfiguration _configuration;
    private readonly IHttpClientFactory _httpClientFactory;
    private readonly ILogger<WhoAmIProxyEvaluator> _logger;
    
    public WhoAmIProxyEvaluator(IConfiguration configuration, ...)
    {
        _configuration = configuration;
        // Get test target URL from config
        var testTargetUrl = _configuration["EvalProxy:TestTargetUrl"];
    }
    
    public async Task<ProxyTestResult> TestProxyAsync(Proxy proxy, CancellationToken cancellationToken)
    {
        var nonce = Guid.NewGuid().ToString();
        // Send request through proxy to test target
        // Validate response contains nonce
        // Return PASS, TAMPERED, or WRONG
    }
}
```

#### ProxyEvaluatorService (orchestration)
```csharp
public class ProxyEvaluatorService : BackgroundService
{
    private readonly IProxyEvaluator _evaluator;
    private readonly IProxyRepository _proxyRepository;
    private readonly IProxySelector _proxySelector;
    private readonly IConfiguration _configuration;
    private readonly ILogger<ProxyEvaluatorService> _logger;
    
    // Responsibilities:
    // 1. Queue proxies for evaluation (ordered by LastEvaluatedAt)
    // 2. Trigger evaluations via IProxyEvaluator
    // 3. Update proxy state based on ProxyTestResult
    // 4. Handle state transitions (BLOCKED -> ACTIVE, BLOCKED -> BANNED)
    // 5. Notify IProxySelector when proxy is blocked/banned
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        var evalRate = _configuration.GetValue("EvalProxy:EvaluationsPerSecond", 10);
        var delay = TimeSpan.FromSeconds(1.0 / evalRate);
        
        while (!stoppingToken.IsCancellationRequested)
        {
            var proxy = await GetNextProxyToEvaluateAsync();
            if (proxy != null)
            {
                var result = await _evaluator.TestProxyAsync(proxy, stoppingToken);
                await UpdateProxyAfterEvaluationAsync(proxy, result);
            }
            await Task.Delay(delay, stoppingToken);
        }
    }
    
    private async Task UpdateProxyAfterEvaluationAsync(Proxy proxy, ProxyTestResult result)
    {
        proxy.LastEvaluatedAt = DateTime.UtcNow;
        proxy.EvalState = result.Outcome;
        
        if (result.Outcome == EvalState.WRONG)
        {
            proxy.ConsecutiveWrongCount++;
            proxy.ActiveState = ActiveState.BLOCKED;
            proxy.BlockedUntil = DateTime.UtcNow.AddSeconds(
                _configuration.GetValue("EvalProxy:BlockedDurationSeconds", 900));
            
            if (proxy.ConsecutiveWrongCount >= 
                _configuration.GetValue("EvalProxy:ConsecutiveWrongThreshold", 10))
            {
                proxy.ActiveState = ActiveState.BANNED;
                _proxySelector.MarkProxyExcluded(proxy.Address);
            }
        }
        else
        {
            proxy.ConsecutiveWrongCount = 0;
            proxy.ActiveState = ActiveState.ACTIVE;
        }
        
        await _proxyRepository.UpdateAsync(proxy);
    }
}
```

### 9. Background Service

#### ProxyEvaluationService
- Hosted background service running continuous evaluations
- Queue-based: selects proxies ordered by `LastEvaluatedAt` (oldest first)
- Rate-limited: 10 evaluations per second (configurable)
- Skips BLOCKED proxies until `BlockedUntil` expires
- Skips BANNED proxies entirely
- Updates proxy state based on evaluation result
- Handles state transitions (BLOCKED → ACTIVE, BLOCKED → BANNED)

#### Evaluation Queue Logic
```csharp
// Select next proxy to evaluate
var nextProxy = await _db.Proxies
    .Where(p => p.ActiveState == ActiveState.ACTIVE ||
                (p.ActiveState == ActiveState.BLOCKED && p.BlockedUntil <= DateTime.UtcNow))
    .OrderBy(p => p.LastEvaluatedAt ?? DateTime.MinValue)
    .FirstOrDefaultAsync();
```

### 10. Database Schema

#### Proxies Table
```sql
CREATE TABLE Proxies (
    Address TEXT PRIMARY KEY,
    Type TEXT NOT NULL,
    Host TEXT NOT NULL,
    Port INTEGER NOT NULL,
    Country TEXT,
    SourceName TEXT NOT NULL,
    
    ActiveState TEXT NOT NULL DEFAULT 'ACTIVE',
    EvalState TEXT NOT NULL DEFAULT 'PENDING',
    BlockedUntil DATETIME,
    BlockedReason TEXT,
    BannedReason TEXT,
    ConsecutiveWrongCount INTEGER NOT NULL DEFAULT 0,
    
    FirstSeen DATETIME NOT NULL,
    LastSeen DATETIME NOT NULL,
    LastEvaluatedAt DATETIME,
    
    SuccessRate REAL NOT NULL DEFAULT 0,
    AverageLatencyMs INTEGER NOT NULL DEFAULT 0,
    TotalRequests INTEGER NOT NULL DEFAULT 0,
    ErrorCount INTEGER NOT NULL DEFAULT 0
);

CREATE INDEX idx_proxies_eval_queue ON Proxies (ActiveState, LastEvaluatedAt);
CREATE INDEX idx_proxies_ready ON Proxies (ActiveState, EvalState);
```

### 11. Error Handling

#### Test Failures
- Connection timeouts: Mark as WRONG, increment `ConsecutiveWrongCount`
- DNS resolution failures: Mark as WRONG, proxy likely invalid
- HTTP errors: Classify based on status code
- Content tampering: Mark as TAMPERED if nonce intact

#### State Transition on Failure
```csharp
if (result.Outcome == EvalState.WRONG)
{
    proxy.ConsecutiveWrongCount++;
    proxy.ActiveState = ActiveState.BLOCKED;
    proxy.BlockedUntil = DateTime.UtcNow.AddSeconds(_config.BlockedDurationSeconds);
    proxy.BlockedReason = result.ErrorMessage ?? "Failed evaluation";
    
    if (proxy.ConsecutiveWrongCount >= _config.ConsecutiveWrongThreshold)
    {
        proxy.ActiveState = ActiveState.BANNED;
        proxy.BannedReason = $"Banned after {proxy.ConsecutiveWrongCount} consecutive failed evaluations";
    }
}
else
{
    proxy.ConsecutiveWrongCount = 0;
    proxy.ActiveState = ActiveState.ACTIVE;
}
```

### 12. Acceptance Criteria

#### Functional Tests
- [ ] Perfectly working proxies classified as PASS
- [ ] Proxies that append content classified as TAMPERED  
- [ ] Broken/invalid proxies classified as WRONG
- [ ] WRONG evaluation sets proxy to BLOCKED state
- [ ] 10 consecutive WRONG evaluations sets proxy to BANNED
- [ ] BLOCKED proxy auto-transitions to ACTIVE after BlockedUntil expires
- [ ] Successful evaluation resets ConsecutiveWrongCount
- [ ] HTTP, HTTPS, SOCKS4, SOCKS5 proxies all evaluated correctly

#### Performance Tests
- [ ] Evaluation rate of 10/second sustained
- [ ] Can handle millions of proxies in queue
- [ ] Memory usage stable during continuous testing
- [ ] Database updates don't block evaluation queue

#### Integration Tests
- [ ] Test target validation works
- [ ] Background service recovers from errors
- [ ] Queue prioritizes oldest LastEvaluatedAt
- [ ] Configuration requires restart to apply

### 13. Monitoring & Metrics

#### Prometheus Metrics
- `proxy_eval_total{outcome}` - Evaluation count by outcome
- `proxy_eval_latency_seconds` - Evaluation latency histogram
- `proxy_eval_queue_size` - Number of proxies pending evaluation
- `proxy_state_count{active_state, eval_state}` - Proxy count by state
- `proxy_evaluations_per_second` - Current evaluation rate

#### Health Checks
- Test target availability
- Background service running status
- Database connectivity
- Evaluation queue processing
