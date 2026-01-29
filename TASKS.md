# Smart Proxy Implementation Tasks

Detailed implementation tasks for the Smart Proxy project. Reference the `specs/` directory for full specifications.

## Phase 1: Project Setup & Core Infrastructure

### 1.1 Solution Structure
- [ ] Create .NET 8 solution with projects:
  - `SmartProxy.Core` - Domain models, interfaces, business logic
  - `SmartProxy.Infrastructure` - EF Core, SQLite, repositories
  - `SmartProxy.Api` - ASP.NET Core API, HTTP proxy endpoint
  - `SmartProxy.Admin` - Blazor WebAssembly admin UI
  - `SmartProxy.Tests` - Unit tests
  - `SmartProxy.IntegrationTests` - Integration tests
- [ ] Configure `Directory.Build.props` for shared settings
- [ ] Add `.editorconfig` for code style

### 1.2 Dependencies
- [ ] Add NuGet packages:
  - `Microsoft.EntityFrameworkCore.Sqlite`
  - `Serilog.AspNetCore`, `Serilog.Sinks.Console`
  - `prometheus-net.AspNetCore`
  - `Swashbuckle.AspNetCore`
- [ ] Configure `appsettings.json` with all config sections (see specs)

### 1.3 Database Setup
- [ ] Create `SmartProxyDbContext` with DbSets for:
  - `Proxies` (see `specs/eval_proxy.md` Section 10)
  - `ProxySources` (see `specs/public_proxy_collector.md` Section 8)
  - `DomainGroups` (see `specs/rate_limit.md` Section 10)
  - `CollectionStats` (see `specs/public_proxy_collector.md` Section 8)
- [ ] Create EF Core migrations
- [ ] Implement `IProxyRepository` with methods from `specs/public_proxy_collector.md` Section 5

### 1.4 Logging & Configuration
- [ ] Configure Serilog (see `specs/deployment.md` Section 3)
- [ ] Implement `IConfiguration` injection pattern throughout
- [ ] Add environment variable support for `SMART_PROXY_ADMIN_PORT`, `SMART_PROXY_PROXY_PORT`

---

## Phase 2: Domain Models & Enums

### 2.1 Core Enums
- [ ] Create enums in `SmartProxy.Core/Enums/`:
  ```csharp
  public enum ProxyType { HTTP, HTTPS, SOCKS4, SOCKS5 }
  public enum ActiveState { ACTIVE, BLOCKED, BANNED }
  public enum EvalState { PENDING, PASS, TAMPERED, WRONG }
  ```
- [ ] Configure `JsonStringEnumConverter` globally (see `specs/admin_api.md` Section 9)

### 2.2 Domain Entities
- [ ] Create `Proxy` entity (see `specs/eval_proxy.md` Section 6)
- [ ] Create `DomainGroup` entity (see `specs/rate_limit.md` Section 6)
- [ ] Create `ProxySource` entity (see `specs/public_proxy_collector.md` Section 6)
- [ ] Create DTOs: `ProxyDto`, `DomainGroupDto`, `ProxySourceDto` (see `specs/admin_api.md`)

### 2.3 Value Objects
- [ ] Create `ProxyAddress` value object with:
  - Parsing from string `{protocol}://{host}:{port}`
  - IP normalization (see `specs/public_proxy_collector.md` Section 2)
  - Base64 URL-safe encoding/decoding (see `specs/admin_api.md` Section 2)
  - **IPv4 only** - no IPv6 support

---

## Phase 3: Proxy Collection System

### 3.1 IProxySource Interface
- [ ] Implement interface (see `specs/public_proxy_collector.md` Section 3)
- [ ] Create `ProxyImport` model

### 3.2 Built-in Sources
- [ ] Implement `FreeProxyListSource` (scrapes free-proxy-list.net)
- [ ] Implement `GeonodeAPISource` (API-based)
- [ ] Implement `CsvImportSource` for manual imports

### 3.3 Collection Service
- [ ] Implement `IProxyCollectorService` (see `specs/public_proxy_collector.md` Section 5)
- [ ] Create `ProxyCollectionBackgroundService`:
  - Schedule sources based on `ScrapeIntervalSeconds`
  - Parallel collection with deduplication
  - IP normalization before storage
  - Set `ActiveState=ACTIVE`, `EvalState=PENDING` for new proxies
  - Update `LastSeen` for existing proxies

---

## Phase 4: Proxy Evaluation System

### 4.1 IProxyEvaluator Interface
- [ ] Implement interface (see `specs/eval_proxy.md` Section 8)
- [ ] Create `ProxyTestResult` model

### 4.2 WhoAmIProxyEvaluator
- [ ] Implement evaluator that:
  - Sends HTTPS request through proxy to test target
  - Uses GUID nonce in query parameter
  - Classifies response as PASS, TAMPERED, or WRONG
  - Supports HTTP, HTTPS, SOCKS4, SOCKS5 via HttpClient handlers
- [ ] Configure via `IConfiguration` for `TestTargetUrl`, `TestTimeoutSeconds`

### 4.3 ProxyEvaluatorService
- [ ] Implement background service (see `specs/eval_proxy.md` Section 8):
  - Queue proxies ordered by `LastEvaluatedAt`
  - Rate-limit evaluations (10/second configurable)
  - Update proxy state based on result
  - Handle state transitions:
    - WRONG → BLOCKED (15 min)
    - 10 consecutive WRONG → BANNED
    - PASS/TAMPERED → reset ConsecutiveWrongCount
  - Call `IProxySelector.MarkProxyExcluded()` when proxy banned

---

## Phase 5: Proxy Selector with O(1) Alias Method

### 5.1 AliasTable Implementation
- [ ] Implement Vose's Alias Method (see `specs/proxy_selector.md` Section 4):
  - Build probability and alias arrays in O(n)
  - O(1) selection with two random numbers
  - `HashSet<int>` for excluded indices
  - `MarkExcluded(string proxyAddress)` method

### 5.2 IProxySelector Interface
- [ ] Implement interface (see `specs/proxy_selector.md` Section 1):
  ```csharp
  Task<Proxy> SelectProxyAsync(
      IReadOnlyList<string> excludedProxyAddresses,
      CancellationToken cancellationToken);
  Task<Proxy?> GetProxyByAddressAsync(string proxyAddress);
  void MarkProxyExcluded(string proxyAddress);
  ```
- [ ] **Note**: Selector does NOT handle `X-SP-*` headers - that's request handler's job
- [ ] Increment `RecentUsageCount` on every successful selection (in-memory 24h rolling window)

### 5.3 WeightedProbabilitySelector
- [ ] Implement selector (see `specs/proxy_selector.md` Section 4):
  - Recompute alias table every 5 minutes
  - Weight calculation: `(SuccessRate * 0.4) + (LatencyScore * 0.4) + (UsageScore * 0.2)`
  - **TAMPERED proxies get 0.8x weight multiplier**
  - **Zero-weight proxies excluded from alias table entirely**
  - Exclude BLOCKED/BANNED and non-PASS/TAMPERED proxies
  - Use `SemaphoreSlim` for async-friendly sync (no locks)
  - Pure selection logic only - no header handling

---

## Phase 6: Rate Limiting & Circuit Breakers

### 6.1 Token Bucket Implementation
- [ ] Create in-memory `TokenBucket` class:
  - `MaxRequestsPerSecond` and `MaxBurstSize` configuration
  - Thread-safe token consumption
  - Automatic refill based on elapsed time

### 6.2 IRateLimitService
- [ ] Implement dual-layer rate limiting (see `specs/rate_limit.md`):
  - Per-proxy rate limiting
  - Per-domain group rate limiting
  - **Both limits required - DELAY until both pass (don't return 429)**
  - Domain group configuration from database
  - **Auto-create domain groups on first request**
  - **Each IP is its own domain group (all ports same group)**

### 6.3 Circuit Breaker
- [ ] Implement per-proxy and per-domain circuit breakers:
  - States: CLOSED, OPEN (no HALF_OPEN)
  - **Error threshold: 20% over 30-minute window**
  - **Minimum 5 requests before acting**
  - Recovery timeout: 15 minutes
  - Automatic recovery (no manual test needed)

### 6.4 Adaptive Rate Limiting
- [ ] Implement 429 response handling (see `specs/rate_limit.md` Section 5):
  - Parse `Retry-After` header
  - Pause domain for specified duration (default 5 min)
  - Reduce domain rate by 20% permanently (until manual reset)

---

## Phase 7: Auto Retry System

### 7.1 IRetryService Interface
- [ ] Implement interface (see `specs/auto_retry.md` Section 5)

### 7.2 Retry Implementation
- [ ] Implement retry logic (see `specs/auto_retry.md`):
  - Max 5 attempts (configurable, max 10)
  - 30-second timeout before starting next attempt
  - Race condition: parallel requests, first success wins
  - 2-minute cancellation grace period
  - Track failed proxies in `List<string>` and pass to selector

### 7.3 Retry Triggers
- [ ] Define retryable conditions:
  - Connection timeout, refused, DNS failures
  - HTTP 500, 502, 503, 504
  - Socket exceptions
- [ ] Define non-retryable: 4xx, 429, 2xx, 3xx, cancellation

---

## Phase 8: HTTP Proxy Endpoint

### 8.1 Proxy Request Handler
- [ ] Create HTTP proxy endpoint on port 8090:
  - Accept incoming HTTP requests
  - **Handle X-SP-* headers at request handler level**:
    - `X-SP-Proxy-Address`: Use forced proxy directly, bypass selector
    - `X-SP-Preferred-Proxy-Address`: Try preferred list first, then selector
  - Select proxy via `IProxySelector.SelectProxyAsync()` (only if no forced proxy)
  - Forward request through selected proxy
  - Handle retries via `IRetryService`
  - Check rate limits before forwarding
  - Track failed proxies in `List<string>` and pass to selector on retry

### 8.2 Request/Response Processing
- [ ] Strip `X-SP-*` headers before forwarding to target
- [ ] Add response headers:
  - `X-SP-Proxy-Address`: Selected proxy address
  - `X-SP-Attempts`: Number of attempts used
- [ ] Support HTTPS CONNECT tunneling
- [ ] Support SOCKS4/SOCKS5 proxies via appropriate handlers

### 8.3 CSV Request Logging
- [ ] Implement CSV writer (see `specs/auto_retry.md` Section 13):
  - **Single singleton `ICsvRequestWriter`** - no concurrent file access
  - Location: `requests/` directory
  - Columns: `timestamp,proxy_address,target_url,target_domain_group,status_code,latency_ms,success,error_message,request_headers,response_headers`
  - **Headers serialized as JSON objects: `{"Header-Name": "value"}`**
  - Rotation: 100MB or hourly
  - Buffering: Flush every 60 seconds or 100MB
  - **Disk full: throw exception (acceptable)**

### 8.4 In-Memory Request Buffer
- [ ] Implement circular buffer for last 100 requests:
  - Include request/response bodies (capped at 1MB each)
  - Expose via Admin API

---

## Phase 9: Admin API

### 9.1 API Controllers
- [ ] Create controllers (see `specs/admin_api.md`):
  - `ProxiesController`: CRUD, export, import, unban, reset stats
  - `DomainsController`: Domain group management
  - `SourcesController`: Source management, manual scrape trigger
  - `StatsController`: System statistics, overview
  - `RequestsController`: Recent requests from buffer

### 9.2 Endpoint Implementation
- [ ] Implement all endpoints from `specs/admin_api.md` Section 2:
  - `GET/POST/DELETE /api/proxies`
  - `GET /api/proxies/{base64Address}`
  - `POST /api/proxies/{base64Address}/unban`
  - `POST /api/proxies/{base64Address}/reset-stats`
  - `GET /api/proxies/export`
  - `POST /api/proxies/import`
  - `GET/PUT /api/domains/{domain}`
  - `GET /api/sources`, `POST /api/sources/{name}/scrape`
  - `GET /api/stats/overview`
  - `GET /api/requests/recent`

### 9.3 OpenAPI Documentation
- [ ] Configure Swashbuckle for auto-generated OpenAPI spec
- [ ] Serve Swagger UI at `/docs`

---

## Phase 10: Admin UI (Blazor WebAssembly)

### 10.1 Project Setup
- [ ] Create Blazor WebAssembly project
- [ ] Configure routing: `/admin/*` paths
- [ ] Set up polling service for data refresh (5-second interval)

### 10.2 Layout & Navigation
- [ ] Create main layout with sidebar navigation:
  - Dashboard
  - Proxies
  - Domains
  - Sources
  - Requests
  - Configuration (read-only)

### 10.3 Dashboard Page
- [ ] Implement dashboard (see `specs/admin_ui.md` Section 5):
  - Proxy pool health overview
  - Request success rate chart
  - Active proxies count
  - Recent activity

### 10.4 Proxies Page
- [ ] Implement proxy management (see `specs/admin_ui.md` Section 6):
  - Data table with sorting, filtering, pagination
  - Color-coded status indicators (PASS=green, TAMPERED=yellow, BLOCKED=orange, BANNED=red)
  - Actions: Unban, Reset Stats, Delete
  - CSV import with client-side preview

### 10.5 Domains Page
- [ ] Implement domain group management:
  - List domain groups with rate limit config
  - Edit `MaxRequestsPerSecond`, `MaxBurstSize`
  - View circuit breaker status

### 10.6 Requests Page
- [ ] Display last 100 requests from in-memory buffer
- [ ] Show request/response details on click

---

## Phase 11: Deployment & DevOps

### 11.1 Dockerfile
- [ ] Create multi-stage Dockerfile (see `specs/deployment.md` Section 1):
  - Build stage with SDK
  - Runtime stage with ASP.NET runtime
  - Expose ports 80 and 8090

### 11.2 Docker Compose
- [ ] Create `docker-compose.yml`:
  - Smart Proxy service with volume mounts
  - `whoami` test target service
  - Health checks

### 11.3 URL Routing
- [ ] Configure Kestrel for dual-port listening:
  - Port 80: Admin UI (`/admin/*`), API (`/api/*`), Docs (`/docs/*`), Metrics (`/metrics`), Health (`/healthz`)
  - Port 8090: HTTP proxy endpoint
- [ ] Redirect `/` to `/admin/`

### 11.4 Health Checks
- [ ] Implement health endpoints (see `specs/deployment.md` Section 5):
  - `/healthz` - Overall health
  - Database connectivity
  - Proxy pool status
  - Background services running

### 11.5 Prometheus Metrics
- [ ] Add metrics (see `specs/deployment.md` Section 8):
  - `proxy_total{active_state, eval_state}`
  - `proxy_requests_total{success, proxy_type, domain_group}`
  - `proxy_request_duration_seconds{domain_group}`
  - `proxy_evaluations_total{outcome}`
  - `rate_limit_rejections_total{type}`
  - `circuit_breaker_state{type, key}`

---

## Phase 12: Testing

### 12.1 Unit Tests
- [ ] Test `AliasTable` construction and O(1) selection
- [ ] Test weight calculation formula
- [ ] Test IP normalization
- [ ] Test proxy state transitions
- [ ] Test token bucket rate limiting
- [ ] Test circuit breaker state machine

### 12.2 Integration Tests
- [ ] Test proxy collection from mock sources
- [ ] Test proxy evaluation with mock test target
- [ ] Test retry logic with simulated failures
- [ ] Test Admin API endpoints
- [ ] Test CSV import/export

### 12.3 Performance Tests
- [ ] Verify O(1) selection latency (<1ms)
- [ ] Verify alias table recompute (<100ms for 10k proxies)
- [ ] Verify 10,000+ selections per second throughput
- [ ] Verify 100+ concurrent retry operations

---

## Phase 13: Final Integration & Polish

### 13.1 End-to-End Testing
- [ ] Test complete request flow through proxy
- [ ] Test with real public proxy sources
- [ ] Test graceful shutdown (see `specs/deployment.md` Section 4)

### 13.2 Documentation
- [ ] Update README with final instructions
- [ ] Document all configuration options
- [ ] Add troubleshooting guide

### 13.3 Edge Cases Handling
- [ ] Handle empty proxy pool gracefully (503 response)
- [ ] Handle alias table with 0 proxies
- [ ] Handle CSV files with malformed rows
- [ ] Handle test target unavailability
- [ ] Handle database locked errors (SQLite)
- [ ] Handle port conflicts on startup

---

## Implementation Order Recommendation

1. **Phase 1-2**: Setup & models (foundation)
2. **Phase 3**: Collection (need proxies to test with)
3. **Phase 4**: Evaluation (validate collected proxies)
4. **Phase 5**: Selector (core selection logic)
5. **Phase 6**: Rate limiting (protect targets)
6. **Phase 7**: Retry (reliability)
7. **Phase 8**: Proxy endpoint (main functionality)
8. **Phase 9**: Admin API (management)
9. **Phase 10**: Admin UI (visualization)
10. **Phase 11**: Deployment (containerization)
11. **Phase 12-13**: Testing & polish

---

## Key Edge Cases to Handle

| Scenario | Expected Behavior |
|----------|-------------------|
| No proxies in pool | Return 503 with diagnostic message |
| All proxies excluded for request | Return 503 after exhausting retries |
| Alias table recompute during selection | Lock ensures consistency |
| BLOCKED proxy expiry during selection | Proxy returns to pool on next recompute |
| CSV import with duplicates | Skip silently, update LastSeen |
| Test target unreachable | Log warning, skip evaluation cycle |
| Database locked | Retry with exponential backoff |
| Graceful shutdown mid-request | Complete in-flight requests (30s timeout) |
| X-SP-Proxy-Address with BANNED proxy | **Use it anyway - user explicitly requested** |
| 429 with no Retry-After header | Use default 5-minute pause |
