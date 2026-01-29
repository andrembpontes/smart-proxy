# Admin API Feature Specification

## Overview
RESTful API for managing smart-proxy configuration, monitoring proxy statistics, and administrative operations.

## Core Requirements

### 1. API Endpoints Overview

#### Proxy Management
```
GET    /api/proxies                    - List all proxies with stats
GET    /api/proxies/{addressBase64}    - Get specific proxy details
POST   /api/proxies/import             - Import proxies from CSV/JSON
PUT    /api/proxies/{addressBase64}/unban - Unban a banned proxy
POST   /api/proxies/{addressBase64}/test  - Trigger proxy evaluation
GET    /api/proxies/export             - Export proxy list to CSV
```

**Note**: Proxy address in URL path is Base64 URL safe encoded (e.g., `c29ja3M1Oi8vMTkyLjE2OC4xLjE6MTA4MA==` for `socks5://192.168.1.1:1080`)

URL-safe Base64 encodes binary data into a string using only characters permitted in URLs and filenames (RFC 4648). It replaces standard Base64 '+' with '-' (hyphen) and '/' with '_' (underscore), and removes '=' padding. This prevents characters from being misinterpreted in URL parameters or query strings. 

#### Source Management
```
GET    /api/sources                    - List proxy sources
GET    /api/sources/{name}             - Get source configuration
PUT    /api/sources/{name}             - Update source configuration (enable/disable, interval)
POST   /api/sources/{name}/scrape      - Trigger manual collection
```

**Note**: Sources are code plugins, not dynamically added. Only configuration can be updated.

#### Statistics & Monitoring
```
GET    /api/stats/overview             - System overview statistics
GET    /api/stats/proxies              - Proxy performance stats
GET    /api/stats/sources              - Source collection stats
GET    /api/stats/retries              - Retry statistics
GET    /api/stats/ratelimits           - Rate limiting stats
```

#### Domain Groups (Rate Limiting)
```
GET    /api/domains                    - List domain groups
POST   /api/domains                    - Add domain group
PUT    /api/domains/{domain}           - Update domain group (rate limits)
DELETE /api/domains/{domain}           - Remove domain group
POST   /api/domains/{domain}/reset-rate - Reset adaptive rate limit
```

#### Recent Requests
```
GET    /api/requests/recent            - Last 100 requests (in-memory buffer)
```

#### Admin Actions
```
POST   /api/admin/reset-stats          - Reset all statistics
POST   /api/admin/unban-all            - Unban all banned proxies
```

### 2. Data Models

#### ProxyDto
```csharp
public class ProxyDto
{
    public string Address { get; set; }           // e.g., "socks5://192.168.1.1:1080"
    public string AddressBase64 { get; set; }     // URL-safe Base64 for URL use
    public ProxyType Type { get; set; }           // HTTP, HTTPS, SOCKS4, SOCKS5
    public string? Country { get; set; }
    public string SourceName { get; set; }
    
    // State (enums serialized as strings)
    public ActiveState ActiveState { get; set; }  // ACTIVE, BLOCKED, BANNED
    public EvalState EvalState { get; set; }      // PENDING, PASS, TAMPERED, WRONG
    public EvalState? LastEvaluatedResult { get; set; } // Result of last evaluation
    public DateTime? BlockedUntil { get; set; }
    public string? BlockedReason { get; set; }
    public string? BannedReason { get; set; }
    
    // Stats
    public double SuccessRate { get; set; }
    public int AverageLatencyMs { get; set; }
    public long TotalRequests { get; set; }
    public long ErrorCount { get; set; }
    
    // Timestamps
    public DateTime FirstSeen { get; set; }
    public DateTime LastSeen { get; set; }
    public DateTime? LastEvaluatedAt { get; set; }
}

public enum ProxyType { HTTP, HTTPS, SOCKS4, SOCKS5 }
public enum ActiveState { ACTIVE, BLOCKED, BANNED }
public enum EvalState { PENDING, PASS, TAMPERED, WRONG }
```

#### DomainGroupDto
```csharp
public class DomainGroupDto
{
    public string Domain { get; set; }            // e.g., "google.com"
    public double MaxRequestsPerSecond { get; set; }
    public int MaxBurstSize { get; set; }
    public double CurrentRateMultiplier { get; set; }  // Reduced by adaptive limiting
    public DateTime? PausedUntil { get; set; }
}
```

#### SourceConfigDto
```csharp
public class SourceConfigDto
{
    public string Name { get; set; }
    public bool Enabled { get; set; }
    public int ScrapeIntervalSeconds { get; set; }
    public Dictionary<string, object> Settings { get; set; }
    public DateTime LastScrape { get; set; }
    public DateTime NextScrape { get; set; }
    public int LastScrapeCount { get; set; }
    public string LastError { get; set; }
    public CollectionStats Stats { get; set; }
}
```

#### SystemStatsDto
```csharp
public class SystemStatsDto
{
    public int TotalProxies { get; set; }
    public int HealthyProxies { get; set; }
    public int EnabledProxies { get; set; }
    public double AverageSuccessRate { get; set; }
    public TimeSpan AverageLatency { get; set; }
    public int ActiveSources { get; set; }
    public DateTime LastCollection { get; set; }
    public long TotalRequests { get; set; }
    public double RequestsPerSecond { get; set; }
    public Dictionary<string, int> ProxyDistribution { get; set; }
}
```

### 3. Service Interfaces

#### IAdminApiService
```csharp
public interface IAdminApiService
{
    // Proxy Management
    Task<IEnumerable<ProxyDto>> GetProxiesAsync(ProxyFilter filter = null);
    Task<ProxyDto> GetProxyAsync(string address);
    Task<bool> AddProxyAsync(ProxyDto proxy);
    Task<bool> RemoveProxyAsync(string address);
    Task<bool> EnableProxyAsync(string address);
    Task<bool> DisableProxyAsync(string address);
    Task<TestResult> TestProxyAsync(string address);
    
    // Source Management
    Task<IEnumerable<SourceConfigDto>> GetSourcesAsync();
    Task<SourceConfigDto> GetSourceAsync(string name);
    Task<bool> UpdateSourceAsync(string name, SourceConfigDto config);
    Task<CollectionResult> TriggerCollectionAsync(string name);
    
    // Statistics
    Task<SystemStatsDto> GetSystemStatsAsync();
    Task<ProxyStatsDto> GetProxyStatsAsync(StatsFilter filter);
    Task<SourceStatsDto> GetSourceStatsAsync();
}
```

### 4. API Controllers

#### AdminController
```csharp
[ApiController]
[Route("api/[controller]")]
public class AdminController : ControllerBase
{
    [HttpGet("proxies")]
    public async Task<ActionResult<IEnumerable<ProxyDto>>> GetProxies(
        [FromQuery] ProxyFilter filter)
    {
        var proxies = await _adminService.GetProxiesAsync(filter);
        return Ok(proxies);
    }
    
    [HttpPost("proxies")]
    public async Task<ActionResult> AddProxy([FromBody] ProxyDto proxy)
    {
        var result = await _adminService.AddProxyAsync(proxy);
        return result ? Ok() : BadRequest();
    }
    
    [HttpGet("stats/overview")]
    public async Task<ActionResult<SystemStatsDto>> GetSystemStats()
    {
        var stats = await _adminService.GetSystemStatsAsync();
        return Ok(stats);
    }
}
```

### 5. Request/Response Formats

#### Proxy List Response
```json
{
  "proxies": [
    {
      "address": "socks5://192.168.1.100:1080",
      "addressBase64": "c29ja3M1Oi8vMTkyLjE2OC4xLjEwMDoxMDgw",
      "type": "SOCKS5",
      "country": "US",
      "sourceName": "FreeProxyList",
      "activeState": "ACTIVE",
      "evalState": "PASS",
      "lastEvaluatedResult": "PASS",
      "successRate": 0.95,
      "averageLatencyMs": 250,
      "totalRequests": 1000,
      "errorCount": 50,
      "firstSeen": "2024-01-10T08:00:00Z",
      "lastSeen": "2024-01-15T10:30:00Z",
      "lastEvaluatedAt": "2024-01-15T10:25:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 50,
    "totalItems": 150,
    "totalPages": 3
  }
}
```

#### Recent Request Response
```json
{
  "requests": [
    {
      "timestamp": "2024-01-15T10:30:00Z",
      "proxyAddress": "socks5://192.168.1.100:1080",
      "targetUrl": "https://example.com/api",
      "targetDomainGroup": "example.com",
      "statusCode": 200,
      "latencyMs": 450,
      "success": true,
      "attempts": 1,
      "requestBody": "...",
      "responseBody": "..."
    }
  ]
}
```

#### Export Response (CSV)
```csv
address,type,state,eval,last_eval_result,success_rate,avg_latency_ms,total_requests,error_count,first_seen,last_seen,last_eval
socks5://192.168.1.100:1080,SOCKS5,ACTIVE,PASS,PASS,0.95,250,1000,50,2024-01-10T08:00:00Z,2024-01-15T10:30:00Z,2024-01-15T10:25:00Z
```

#### System Statistics Response
```json
{
  "totalProxies": 150,
  "healthyProxies": 120,
  "enabledProxies": 140,
  "averageSuccessRate": 0.87,
  "averageLatency": "00:00:00.450",
  "activeSources": 4,
  "lastCollection": "2024-01-15T10:25:00Z",
  "totalRequests": 10000,
  "requestsPerSecond": 25.5,
  "proxyDistribution": {
    "US": 60,
    "GB": 30,
    "DE": 25,
    "FR": 20,
    "Other": 15
  }
}
```

### 6. Filtering and Pagination

#### ProxyFilter
```csharp
public class ProxyFilter
{
    public string Protocol { get; set; }
    public string Country { get; set; }
    public string Source { get; set; }
    public bool? IsHealthy { get; set; }
    public bool? IsEnabled { get; set; }
    public double? MinSuccessRate { get; set; }
    public TimeSpan? MaxLatency { get; set; }
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 50;
}
```

#### Pagination Support
- Default page size: 50 items
- Maximum page size: 200 items
- Total count and pagination metadata included
- Sorting by multiple fields supported

### 7. Error Handling

#### Standard Error Response
```json
{
  "error": {
    "code": "PROXY_NOT_FOUND",
    "message": "Proxy with address '192.168.1.100:8080' not found",
    "details": {
      "address": "192.168.1.100:8080",
      "timestamp": "2024-01-15T10:30:00Z"
    }
  }
}
```

#### HTTP Status Codes
- `200 OK` - Successful request
- `201 Created` - Resource created
- `400 Bad Request` - Invalid request data
- `404 Not Found` - Resource not found
- `409 Conflict` - Resource already exists
- `500 Internal Server Error` - Server error

### 8. Enum Serialization

All enums are serialized as strings using `JsonStringEnumConverter`:

```csharp
services.AddControllers().AddJsonOptions(x =>
{
    x.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter());
});
```

### 9. Real-time Updates

#### Server-Sent Events (SSE)
```
GET /api/events/proxy-stats    - Real-time proxy statistics
GET /api/events/system-stats   - Real-time system statistics
GET /api/events/collection     - Collection progress updates
```

#### Event Format
```json
{
  "type": "proxy_health_change",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "address": "192.168.1.100:8080",
    "oldHealth": true,
    "newHealth": false,
    "reason": "consecutive_failures"
  }
}
```

### 10. Acceptance Criteria

#### Functional Tests
- [ ] All CRUD operations work for proxies
- [ ] Source management operations functional
- [ ] Statistics endpoints return accurate data
- [ ] Domain group rate limits configurable
- [ ] Error responses properly formatted
- [ ] Enums serialize as strings

#### Performance Tests
- [ ] API responses <100ms for simple queries
- [ ] Can handle 100+ concurrent API requests
- [ ] Large proxy lists paginated efficiently
- [ ] Statistics queries don't block main operations

#### Integration Tests
- [ ] Works with all backend services
- [ ] Real-time events delivered correctly
- [ ] Base64 URL encoding works correctly
- [ ] Export generates valid CSV
- [ ] Last 100 requests buffer works correctly

### 11. OpenAPI Documentation (Swashbuckle)

Auto-generated OpenAPI spec from controllers using Swashbuckle:

```csharp
services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1", new OpenApiInfo { Title = "Smart Proxy API", Version = "v1" });
});

app.UseSwagger();
app.UseSwaggerUI(c => c.SwaggerEndpoint("/docs/v1/openapi.json", "Smart Proxy API v1"));
```

#### Endpoints
- `/docs` - Swagger UI
- `/docs/v1/openapi.json` - OpenAPI spec

### 12. Security Considerations

#### Current Security (Minimal)
- No authentication required (as requested)
- Basic input validation
- Rate limiting on admin endpoints
- CORS configuration for admin UI

#### Future Security Enhancements
- API key authentication
- Role-based access control
- Request signing
- Audit logging for all operations
