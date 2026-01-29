# Rate Limiting Feature Specification

## Overview
Dual-layer rate limiting system controlling both proxy usage and target domain access using leaky bucket token strategy with circuit breaker protection. Includes adaptive rate limiting based on 429 responses.

## Core Requirements

### 1. Dual Rate Limiting Layers

#### Proxy-Level Rate Limiting
- **Purpose**: Prevent overwhelming individual proxy servers
- **Strategy**: Leaky bucket token algorithm
- **Scope**: Per proxy server
- **Default**: 10 requests/second, burst of 20
- **Circuit Breaker**: Per-proxy circuit breaker

#### Domain-Level Rate Limiting  
- **Purpose**: Respect target domain rate limits
- **Strategy**: Leaky bucket token algorithm
- **Scope**: Per domain group (see Domain Grouping)
- **Configurable**: Per-domain settings via Admin API
- **Circuit Breaker**: Per-domain circuit breaker
- **Adaptive**: Automatically reduces rate on 429 responses

### 2. Leaky Bucket Implementation

#### Token Bucket Algorithm
```csharp
public class TokenBucket
{
    public double Tokens { get; set; }
    public double MaxTokens { get; set; }
    public double RefillRate { get; set; } // tokens per second
    public DateTime LastRefill { get; set; }
}
```

#### Token Acquisition Logic
1. Calculate tokens to add based on elapsed time
2. Check if available tokens >= required tokens
3. If yes: consume tokens and allow request
4. If no: reject with HTTP 429 (Too Many Requests)

### 3. Circuit Breaker Integration

#### Circuit Breaker States (No HALF_OPEN)
- **CLOSED**: Normal operation, requests flow through
- **OPEN**: All requests rejected, timer-based recovery to CLOSED

#### Circuit Breaker Triggers
- **Error Threshold**: 20% error rate over 30 minutes
- **Minimum Requests**: At least 5 requests to establish baseline
- **Recovery Timeout**: 15 minutes timer, then auto-reset to CLOSED

#### Two Circuit Breakers
- **Per-Proxy**: Tracks errors for individual proxies
- **Per-Domain**: Tracks errors for domain groups

### 4. Domain Grouping

Domains are grouped for rate limiting using suffix matching.

#### Grouping Rules
- Configured domain list stored in SQLite (via Admin API)
- Match by exact domain OR subdomain (`.` + suffix)
- Prefer longer suffix matches first
- Fallback: extract first-level domain from URL
- **IP Addresses**: Each unique IP is its own domain group (all ports treated as same group)
- **IPv4 Only**: Only IPv4 addresses supported
- **Auto-creation**: Domain groups created automatically on first request with default rate limits

#### Examples
With configured domains: `google.com`, `sub.domain.pt`

| Request Domain | Grouped As |
|----------------|------------|
| `maps.google.com` | `google.com` |
| `api.maps.google.com` | `google.com` |
| `google.com` | `google.com` |
| `sub.domain.pt` | `sub.domain.pt` |
| `x.sub.domain.pt` | `sub.domain.pt` |
| `domain.pt` | `domain.pt` (fallback) |
| `unknown.com` | `unknown.com` (fallback) |

### 5. Adaptive Rate Limiting

Automatically adjusts domain rate limits based on 429 responses.

#### On 429 Response
1. Check `Retry-After` header - if present, pause for that duration
2. If no `Retry-After`, pause requests to domain for 5 minutes
3. Reduce domain rate limit by 20%
4. Rate reduction is permanent until manual reset via Admin API

### 6. Data Models

#### DomainGroup
```csharp
public class DomainGroup
{
    public string Domain { get; set; }              // e.g., "google.com"
    public double MaxRequestsPerSecond { get; set; } // Rate limit
    public int MaxBurstSize { get; set; }           // Burst capacity
    public double CurrentRateMultiplier { get; set; } = 1.0;  // Reduced by adaptive limiting
    public DateTime? PausedUntil { get; set; }      // Set on 429 response
}
```

#### CircuitBreakerState
```csharp
public class CircuitBreakerState
{
    public string Key { get; set; }                 // proxy address or domain
    public CircuitBreakerType Type { get; set; }    // Proxy or Domain
    public CircuitState State { get; set; }         // OPEN or CLOSED
    public DateTime StateChangeTime { get; set; }
    public DateTime? OpenUntil { get; set; }        // When OPEN, auto-reset time
    public int TotalRequests { get; set; }
    public int ErrorRequests { get; set; }
    public double ErrorRate { get; set; }
}

public enum CircuitState { CLOSED, OPEN }
public enum CircuitBreakerType { Proxy, Domain }
```

#### RateLimitResult
```csharp
public class RateLimitResult
{
    public bool Allowed { get; set; }
    public string Key { get; set; }
    public double AvailableTokens { get; set; }
    public TimeSpan WaitTime { get; set; }
    public string RejectionReason { get; set; }
    public RateLimitType Type { get; set; }         // Proxy or Domain
}
```

### 7. Service Interfaces

#### IRateLimitService
```csharp
public interface IRateLimitService
{
    Task<RateLimitResult> CheckRateLimitAsync(
        string key, 
        RateLimitType type,
        CancellationToken cancellationToken);
    
    Task<bool> TryConsumeTokenAsync(
        string key,
        RateLimitType type,
        CancellationToken cancellationToken);
    
    Task UpdateConfigAsync(string key, RateLimitConfig config);
    Task<RateLimitStats> GetStatsAsync(string key);
}
```

#### ICircuitBreakerService
```csharp
public interface ICircuitBreakerService
{
    Task<CircuitBreakerResult> CheckCircuitBreakerAsync(
        string key,
        CancellationToken cancellationToken);
    
    Task RecordSuccessAsync(string key);
    Task RecordFailureAsync(string key);
    Task<CircuitBreakerState> GetStateAsync(string key);
}
```

### 8. Configuration

#### appsettings.json
```json
{
  "RateLimit": {
    "Proxy": {
      "DefaultMaxRequestsPerSecond": 10.0,
      "DefaultMaxBurstSize": 20
    },
    "Domain": {
      "DefaultMaxRequestsPerSecond": 1.0,
      "DefaultMaxBurstSize": 10
    },
    "CircuitBreaker": {
      "ErrorThreshold": 0.2,
      "MinimumRequests": 5,
      "RecoveryTimeoutMinutes": 15,
      "EvaluationWindowMinutes": 30
    },
    "Adaptive": {
      "RateReductionPercent": 20,
      "DefaultPauseMinutes": 5
    }
  }
}
```

**Note**: Domain-specific rate limits and domain groupings are configured via Admin API, stored in SQLite.

### 9. Request Processing Flow

#### Rate Limit Check Sequence
1. **Domain Token Check**: Acquire token for target domain
2. **Proxy Token Check**: Acquire token for selected proxy  
3. **Circuit Breaker Check**: Verify domain circuit not broken
4. **Execute Request**: Proceed if all checks pass
5. **Update Metrics**: Record success/failure for circuit breaker

#### Rejection Handling
- **Both Limits Required**: Request waits until BOTH proxy AND domain rate limits have tokens available
- **No Immediate Rejection**: Instead of returning 429, delay the request until rate limit tokens are available
- **Circuit Breaker Open**: HTTP 503 with diagnostic info
- **Headers Added**: X-RateLimit-Remaining, X-RateLimit-Reset

### 10. Database Schema

#### DomainGroups Table
```sql
CREATE TABLE DomainGroups (
    Domain TEXT PRIMARY KEY,
    MaxRequestsPerSecond REAL NOT NULL,
    MaxBurstSize INTEGER NOT NULL,
    CurrentRateMultiplier REAL NOT NULL DEFAULT 1.0,
    PausedUntil DATETIME,
    CreatedAt DATETIME NOT NULL,
    UpdatedAt DATETIME NOT NULL
);
```

**Note**: Rate limit state (token buckets) is kept in-memory only, not persisted across restarts.

### 11. Background Services

#### TokenRefillService
- Periodic refill of token buckets (in-memory)
- Cleanup of inactive rate limit entries

#### CircuitBreakerRecoveryService
- Monitor circuit breaker states
- Automatic state transitions: OPEN → CLOSED after 15 minutes
- No HALF_OPEN state

### 12. Acceptance Criteria

#### Functional Tests
- [ ] Rate limits enforced correctly for proxies
- [ ] Rate limits enforced correctly for domain groups
- [ ] Domain grouping by suffix works correctly
- [ ] Token refill works as expected
- [ ] Circuit breaker triggers on error threshold
- [ ] Circuit breaker auto-recovers after 15 minutes
- [ ] Adaptive limiting reduces rate on 429
- [ ] Retry-After header respected

#### Performance Tests
- [ ] Rate limit checks <1ms latency
- [ ] Handles 10,000+ concurrent checks
- [ ] Memory usage stable under load

#### Integration Tests
- [ ] Works with auto-retry service
- [ ] Properly integrates with proxy selection
- [ ] Configuration requires restart to apply
- [ ] Domain groups configurable via Admin API

### 13. Monitoring & Metrics

#### Prometheus Metrics
- `rate_limit_tokens{key, type}` - Current token count
- `rate_limit_requests_total{key, type, outcome}` - Request count by outcome
- `rate_limit_rejections_total{key, type, reason}` - Rejection count by reason
- `circuit_breaker_state{key, state}` - Circuit breaker state
- `circuit_breaker_errors_total{key}` - Error count for circuit breaker

#### Health Checks
- Rate limit service responsiveness
- Circuit breaker state distribution
- Token bucket refill health

### 14. Response Headers

#### Rate Limit Information
```
X-RateLimit-Limit: 20
X-RateLimit-Remaining: 15
X-RateLimit-Reset: 1640995200
X-RateLimit-Type: proxy
X-CircuitBreaker-State: closed
```
