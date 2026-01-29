# Smart Proxy Implementation Prompt

You are tasked with implementing the Smart Proxy project - a high-performance HTTP/HTTPS/SOCKS4/SOCKS5 proxy server that manages unreliable public proxies for web scraping operations.

## Pre-Implementation Setup

### 1. Context Gathering
Before writing any code, thoroughly read and understand:
1. `README.md` - Project overview and architecture
2. `TASKS.md` - Complete task breakdown with implementation order
3. All specification files in `specs/`:
   - `specs/eval_proxy.md` - Proxy evaluation and health monitoring
   - `specs/proxy_selector.md` - O(1) weighted proxy selection (Alias Method)
   - `specs/public_proxy_collector.md` - Proxy collection from sources
   - `specs/rate_limit.md` - Dual-layer rate limiting with circuit breakers
   - `specs/auto_retry.md` - Intelligent retry mechanism
   - `specs/admin_api.md` - RESTful admin API
   - `specs/admin_ui.md` - Blazor WebAssembly admin interface
   - `specs/deployment.md` - Docker deployment configuration


---

## Workflow Instructions

### Execution Pattern
Execute tasks **one phase at a time** from `TASKS.md`. For each task:

1. **Read the task** and corresponding spec section
2. **Implement the feature** following the spec exactly
3. **Write unit tests** for the implementation (aim for 80%+ coverage)
4. **Run validation**:
   ```bash
   dotnet build
   dotnet test
   ```
5. **Mark task complete** in `TASKS.md`:
   - Change `- [ ]` to `- [x]`
6. **Commit progress** (if git is configured):
   ```bash
   git add -A && git commit -m "Complete: [task description]"
   ```
7. **Proceed to next task**

### Build Verification Cadence
Run these commands frequently:
- After every new file creation: `dotnet build`
- After completing each sub-task: `dotnet build && dotnet test`
- Before moving to next phase: Full `dotnet test` with all tests passing

### Error Handling
If `dotnet build` or `dotnet test` fails:
1. Read the error message carefully
2. Fix the issue in the source code
3. Re-run build/test before proceeding
4. Do NOT skip failing tests

---

## Implementation Standards

### Code Quality Requirements
- **No hardcoded values** - Use `IConfiguration` for all settings
- **Async/await throughout** - All I/O operations must be async
- **Structured logging** - Use `ILogger<T>` with message templates
- **Dependency injection** - Register all services in DI container
- **Interface-first** - Define interfaces before implementations

### Testing Requirements
- **Unit tests for all services** - Mock dependencies using Moq or NSubstitute
- **Test edge cases explicitly**:
  - Empty proxy pool
  - All proxies excluded
  - Zero-weight scenarios
  - Concurrent access
  - Timeout scenarios
- **Integration tests** for API endpoints
- **Test file naming**: `{ClassName}Tests.cs`

### Project Structure
```
smart-proxy/
├── src/
│   ├── SmartProxy.Core/           # Domain models, interfaces, business logic
│   │   ├── Entities/              # Proxy, DomainGroup, ProxySource
│   │   ├── Enums/                 # ProxyType, ActiveState, EvalState
│   │   ├── Interfaces/            # IProxySelector, IProxyEvaluator, etc.
│   │   ├── Services/              # Core service implementations
│   │   └── ValueObjects/          # ProxyAddress
│   ├── SmartProxy.Infrastructure/ # EF Core, SQLite, repositories
│   │   ├── Data/                  # DbContext, migrations
│   │   ├── Repositories/          # IProxyRepository implementation
│   │   └── Services/              # CSV writer, external services
│   ├── SmartProxy.Api/            # ASP.NET Core API + proxy endpoint
│   │   ├── Controllers/           # Admin API controllers
│   │   ├── Middleware/            # Proxy request handler
│   │   └── Program.cs             # App configuration
│   ├── SmartProxy.Admin/          # Blazor WebAssembly UI
│   │   ├── Pages/                 # Dashboard, Proxies, Sources, etc.
│   │   ├── Components/            # Reusable UI components
│   │   └── Services/              # API client services
│   ├── SmartProxy.Tests/          # Unit tests
│   └── SmartProxy.IntegrationTests/
├── specs/                         # Feature specifications
├── docker/                        # Dockerfile, docker-compose
├── TASKS.md                       # Task tracking
├── README.md                      # Project documentation
└── SmartProxy.sln                 # Solution file
```

---

## Phase-by-Phase Guidance

### Phase 1: Project Setup
**Critical first steps:**
```bash
dotnet new sln -n SmartProxy
dotnet new classlib -n SmartProxy.Core -o src/SmartProxy.Core
dotnet new classlib -n SmartProxy.Infrastructure -o src/SmartProxy.Infrastructure
dotnet new webapi -n SmartProxy.Api -o src/SmartProxy.Api
dotnet new blazorwasm -n SmartProxy.Admin -o src/SmartProxy.Admin
dotnet new xunit -n SmartProxy.Tests -o src/SmartProxy.Tests
dotnet new xunit -n SmartProxy.IntegrationTests -o src/SmartProxy.IntegrationTests

dotnet sln add src/SmartProxy.Core/SmartProxy.Core.csproj
dotnet sln add src/SmartProxy.Infrastructure/SmartProxy.Infrastructure.csproj
dotnet sln add src/SmartProxy.Api/SmartProxy.Api.csproj
dotnet sln add src/SmartProxy.Admin/SmartProxy.Admin.csproj
dotnet sln add src/SmartProxy.Tests/SmartProxy.Tests.csproj
dotnet sln add src/SmartProxy.IntegrationTests/SmartProxy.IntegrationTests.csproj
```

Add project references:
```bash
dotnet add src/SmartProxy.Infrastructure reference src/SmartProxy.Core
dotnet add src/SmartProxy.Api reference src/SmartProxy.Core src/SmartProxy.Infrastructure
dotnet add src/SmartProxy.Tests reference src/SmartProxy.Core src/SmartProxy.Infrastructure
```

### Phase 2: Domain Models
Start with enums, then entities. Key files:
- `SmartProxy.Core/Enums/ProxyType.cs`
- `SmartProxy.Core/Enums/ActiveState.cs`
- `SmartProxy.Core/Enums/EvalState.cs`
- `SmartProxy.Core/Entities/Proxy.cs`
- `SmartProxy.Core/ValueObjects/ProxyAddress.cs`

**ProxyAddress must handle:**
- Parsing: `{protocol}://{host}:{port}`
- IP normalization: Remove leading zeros
- Base64 URL-safe encoding for API paths

### Phase 5: Alias Method Implementation
This is the most algorithmic component. Key considerations:
- Vose's Alias Method for O(1) weighted selection
- Zero-weight proxies excluded from alias table entirely
- Use `SemaphoreSlim` for async-friendly synchronization (no locks)
- Retry loop for excluded proxies (max = pool size attempts)

**Weight Calculation:**
```csharp
var latencyScore = 1.0 / (1.0 + proxy.AverageLatencyMs / 1000.0);
var usageScore = 1.0 / (1.0 + proxy.RecentUsageCount);
var baseWeight = (proxy.SuccessRate * 0.4) + (latencyScore * 0.4) + (usageScore * 0.2);

// TAMPERED proxies get 0.8x weight (lower priority than PASS)
var weight = proxy.EvalState == EvalState.TAMPERED ? baseWeight * 0.8 : baseWeight;

// Filter out zero-weight proxies
var filtered = proxies.Zip(weights, (p, w) => (p, w)).Where(x => x.w > 0).ToList();
```

### Phase 8: HTTP Proxy Endpoint
Critical complexity here. Implement in order:
1. Basic HTTP request forwarding
2. HTTPS CONNECT tunneling
3. SOCKS4/SOCKS5 support via handlers
4. X-SP-* header processing (at handler level, not selector)
5. Retry integration
6. Rate limit checks
7. CSV logging

### Phase 10: Blazor Admin UI
Use polling, not SignalR:
```csharp
private Timer? _refreshTimer;

protected override void OnInitialized()
{
    _refreshTimer = new Timer(async _ => 
    {
        await LoadDataAsync();
        await InvokeAsync(StateHasChanged);
    }, null, TimeSpan.Zero, TimeSpan.FromSeconds(5));
}
```

---

## Edge Cases to Handle

Implement explicit handling for these scenarios:

| Scenario | Implementation |
|----------|----------------|
| Empty proxy pool | Return HTTP 503 with `{"error": "No proxies available"}` |
| All proxies excluded during retry | Return HTTP 503 after exhausting retries |
| Zero-weight proxies | Exclude from alias table entirely |
| Alias table recompute during selection | Use `SemaphoreSlim` for async safety |
| CSV disk full | Throw exception (acceptable failure mode) |
| SQLite locked | Retry with exponential backoff (100ms, 200ms, 400ms) |
| BLOCKED proxy expires mid-selection | Handled at next alias table recompute |
| IPv4 only | No IPv6 support |
| Domain group not configured | Auto-create with default rate limits |
| Rate limit exceeded | DELAY request until tokens available (don't return 429) |
| X-SP-Proxy-Address with BANNED proxy | Use it anyway - user explicitly requested |

---

## Testing Checklist

Before considering a phase complete, verify:

### Unit Tests
- [ ] All public methods have at least one test
- [ ] Edge cases covered (null, empty, boundary values)
- [ ] Async methods tested with `async Task` test methods
- [ ] Exceptions tested with `Assert.ThrowsAsync<T>()`

### Integration Tests
- [ ] API endpoints return correct status codes
- [ ] Database operations persist correctly
- [ ] Background services start and stop cleanly

### Build Verification
```bash
dotnet build --no-restore
dotnet test --no-build --verbosity normal
```

---

## Completion Criteria

The project is complete when:
1. All tasks in `TASKS.md` are marked `[x]`
2. `dotnet build` succeeds with no warnings
3. `dotnet test` passes all tests
4. `docker build .` creates valid image
5. `docker-compose up` starts system successfully
6. Admin UI accessible at `http://localhost/admin`
7. Proxy endpoint accepts requests at `http://localhost:8090`
8. Health check returns healthy at `http://localhost/healthz`

---

## Quick Reference Commands

```bash
# Build
dotnet build

# Test
dotnet test

# Run locally
dotnet run --project src/SmartProxy.Api

# Docker build
docker build -t smart-proxy .

# Docker run
docker-compose up -d

# View logs
docker-compose logs -f smart-proxy

# Test proxy
curl -x http://localhost:8090 https://httpbin.org/ip
```

---

## Final Notes

- **Be methodical**: Complete one task fully before starting the next
- **Test continuously**: Run `dotnet build && dotnet test` after every significant change
- **Follow specs**: When in doubt, refer to the spec files
- **Mark progress**: Update `TASKS.md` checkboxes as you complete tasks
- **Handle errors**: Fix build/test failures immediately, don't accumulate technical debt
