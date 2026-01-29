# Deployment Feature Specification

## Overview
Docker-based deployment configuration for the Smart Proxy application, including logging, graceful shutdown, and health checks.

## Core Requirements

### 1. Docker Configuration

#### Dockerfile
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 8090

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["src/SmartProxy.Api/SmartProxy.Api.csproj", "SmartProxy.Api/"]
COPY ["src/SmartProxy.Core/SmartProxy.Core.csproj", "SmartProxy.Core/"]
COPY ["src/SmartProxy.Admin/SmartProxy.Admin.csproj", "SmartProxy.Admin/"]
RUN dotnet restore "SmartProxy.Api/SmartProxy.Api.csproj"
COPY . .
RUN dotnet build "SmartProxy.Api/SmartProxy.Api.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "SmartProxy.Api/SmartProxy.Api.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .

# Create directories for persistent data
RUN mkdir -p /app/data /app/requests

# Default environment variables
ENV SMART_PROXY_DB_PATH=/app/data/smart-proxy.db
ENV SMART_PROXY_REQUESTS_PATH=/app/requests
ENV SMART_PROXY_ADMIN_PORT=80
ENV SMART_PROXY_PROXY_PORT=8090

ENTRYPOINT ["dotnet", "SmartProxy.Api.dll"]
```

#### docker-compose.yml
```yaml
version: '3.8'
services:
  smart-proxy:
    build: .
    ports:
      - "80:80"
      - "8090:8090"
    volumes:
      - smart-proxy-data:/app/data
      - smart-proxy-requests:/app/requests
    environment:
      - SMART_PROXY_DB_PATH=/app/data/smart-proxy.db
      - SMART_PROXY_REQUESTS_PATH=/app/requests
      - SMART_PROXY_ADMIN_PORT=80
      - SMART_PROXY_PROXY_PORT=8090
      - Serilog__MinimumLevel__Default=Information
    depends_on:
      - whoami
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:80/healthz"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

  # Test target for proxy evaluation
  whoami:
    image: traefik/whoami
    ports:
      - "9000:80"

volumes:
  smart-proxy-data:
  smart-proxy-requests:
```

### 2. Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `SMART_PROXY_ADMIN_PORT` | Port for Admin UI, API, and docs | `80` |
| `SMART_PROXY_PROXY_PORT` | Port for HTTP proxy endpoint | `8090` |
| `SMART_PROXY_DB_PATH` | Path to SQLite database file | `./data/smart-proxy.db` |
| `SMART_PROXY_REQUESTS_PATH` | Directory for CSV request logs | `./requests` |
| `Serilog__MinimumLevel__Default` | Minimum log level | `Information` |

### 3. Logging with Serilog

#### Configuration
```json
{
  "Serilog": {
    "Using": ["Serilog.Sinks.Console"],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.AspNetCore": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "formatter": "Serilog.Formatting.Json.JsonFormatter, Serilog"
        }
      }
    ],
    "Enrich": ["FromLogContext", "WithMachineName", "WithThreadId"],
    "Properties": {
      "Application": "SmartProxy"
    }
  }
}
```

#### Log Output Format (JSON)
```json
{
  "Timestamp": "2024-01-15T10:30:00.000Z",
  "Level": "Information",
  "MessageTemplate": "Request completed via {ProxyAddress} to {TargetUrl}",
  "Properties": {
    "ProxyAddress": "socks5://192.168.1.1:1080",
    "TargetUrl": "https://example.com",
    "LatencyMs": 450,
    "StatusCode": 200,
    "Application": "SmartProxy"
  }
}
```

#### Structured Logging Examples
```csharp
// Request logging
_logger.LogInformation(
    "Request completed via {ProxyAddress} to {TargetUrl} in {LatencyMs}ms with status {StatusCode}",
    proxyAddress, targetUrl, latencyMs, statusCode);

// Proxy state change
_logger.LogWarning(
    "Proxy {ProxyAddress} state changed from {OldState} to {NewState}: {Reason}",
    proxyAddress, oldState, newState, reason);

// Evaluation result
_logger.LogDebug(
    "Proxy {ProxyAddress} evaluation: {EvalState} in {LatencyMs}ms",
    proxyAddress, evalState, latencyMs);
```

### 4. Graceful Shutdown

#### Shutdown Behavior
- **Stop accepting new requests**: Immediately stop accepting new proxy requests
- **Wait for in-flight requests**: Allow up to 30 seconds for in-flight requests to complete
- **Flush CSV buffer**: Write any buffered request logs to disk
- **Close database connections**: Properly dispose SQLite connections
- **Cancel background services**: Stop evaluation queue, collection services

#### Implementation
```csharp
public class GracefulShutdownService : IHostedService
{
    private readonly IHostApplicationLifetime _lifetime;
    private readonly IRequestTracker _requestTracker;
    private readonly ICsvWriter _csvWriter;
    private readonly TimeSpan _shutdownTimeout = TimeSpan.FromSeconds(30);

    public async Task StopAsync(CancellationToken cancellationToken)
    {
        _logger.LogInformation("Graceful shutdown initiated, waiting for in-flight requests...");
        
        // Wait for in-flight requests with timeout
        using var cts = new CancellationTokenSource(_shutdownTimeout);
        try
        {
            await _requestTracker.WaitForCompletionAsync(cts.Token);
            _logger.LogInformation("All in-flight requests completed");
        }
        catch (OperationCanceledException)
        {
            _logger.LogWarning("Shutdown timeout reached, forcing shutdown");
        }
        
        // Flush CSV buffer
        await _csvWriter.FlushAsync();
        _logger.LogInformation("CSV buffer flushed");
    }
}
```

#### Configuration
```json
{
  "Shutdown": {
    "TimeoutSeconds": 30
  }
}
```

### 5. Health Checks

#### Health Endpoints
```
GET /healthz           - Overall system health
GET /healthz/ready     - Readiness check (can accept traffic)
GET /healthz/live      - Liveness check (process is running)
```

#### Health Check Components
```csharp
public class SmartProxyHealthCheck : IHealthCheck
{
    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken)
    {
        var checks = new Dictionary<string, object>();
        
        // Database connectivity
        checks["database"] = await CheckDatabaseAsync();
        
        // Proxy pool health
        var readyProxies = await _proxyRepository.GetReadyProxyCountAsync();
        checks["ready_proxies"] = readyProxies;
        
        // Evaluation service running
        checks["evaluation_service"] = _evaluationService.IsRunning;
        
        // CSV writer buffer size
        checks["csv_buffer_size"] = _csvWriter.BufferSize;
        
        var healthy = readyProxies > 0 && checks["database"] == "OK";
        
        return healthy 
            ? HealthCheckResult.Healthy("System is healthy", checks)
            : HealthCheckResult.Unhealthy("System is unhealthy", data: checks);
    }
}
```

#### Health Response Format
```json
{
  "status": "Healthy",
  "totalDuration": "00:00:00.025",
  "entries": {
    "database": {
      "status": "Healthy",
      "duration": "00:00:00.010"
    },
    "proxy_pool": {
      "status": "Healthy",
      "data": {
        "ready_proxies": 150,
        "total_proxies": 200
      }
    },
    "evaluation_service": {
      "status": "Healthy",
      "data": {
        "evaluations_per_second": 9.5
      }
    }
  }
}
```

### 6. Prometheus Metrics

#### Metrics Endpoint
```
GET /metrics           - Prometheus metrics
```

#### Key Metrics
```
# Proxy metrics
proxy_total{active_state, eval_state}
proxy_evaluations_total{outcome}
proxy_evaluation_duration_seconds

# Request metrics
proxy_requests_total{success, proxy_type, domain_group}
proxy_request_duration_seconds{domain_group}
proxy_retry_attempts_total{attempt_number, domain_group}

# Rate limiting metrics
rate_limit_tokens{type, key}
rate_limit_rejections_total{type}
circuit_breaker_state{type, key}

# System metrics
csv_buffer_size_bytes
csv_files_written_total
in_flight_requests
```

### 7. Data Persistence

#### SQLite Database
- **Location**: Configured via `SMART_PROXY_DB_PATH`
- **Auto-creation**: Database and tables created on first run
- **Migrations**: EF Core migrations applied automatically
- **Backup**: Copy `smart-proxy.db` file for backup

#### CSV Request Logs
- **Location**: Configured via `SMART_PROXY_REQUESTS_PATH`
- **Naming**: `{timestamp}-requests.{random6}.csv`
- **Rotation**: New file at 100MB or hourly
- **Retention**: Files kept forever (manage externally)

### 8. Acceptance Criteria

#### Deployment Tests
- [ ] Docker image builds successfully
- [ ] Container starts and becomes healthy
- [ ] Health checks return correct status
- [ ] Prometheus metrics exposed correctly
- [ ] Logs output as structured JSON

#### Graceful Shutdown Tests
- [ ] New requests rejected during shutdown
- [ ] In-flight requests complete within timeout
- [ ] CSV buffer flushed before exit
- [ ] Database connections closed properly
- [ ] Exit code 0 on clean shutdown

#### Persistence Tests
- [ ] Data survives container restart
- [ ] SQLite database accessible via volume
- [ ] CSV files written to volume
- [ ] Configuration loaded from environment

### 9. Monitoring Integration

#### Grafana Dashboard
Recommended panels:
- Request rate and success rate
- Proxy pool health (ready/blocked/banned)
- Evaluation rate and latency
- Rate limit token availability
- Circuit breaker states

#### Alerting Rules (Prometheus)
```yaml
groups:
  - name: smart-proxy
    rules:
      - alert: LowReadyProxies
        expr: proxy_total{active_state="ACTIVE", eval_state=~"PASS|TAMPERED"} < 10
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Low number of ready proxies"
          
      - alert: HighErrorRate
        expr: rate(proxy_requests_total{success="false"}[5m]) / rate(proxy_requests_total[5m]) > 0.2
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High proxy error rate"
```

### 10. Startup Sequence

1. Load configuration from `appsettings.json` and environment
2. Initialize Serilog logging
3. Create/migrate SQLite database
4. Initialize in-memory structures (rate limit buckets, circuit breakers)
5. Start background services:
   - Proxy evaluation service
   - Proxy collection services
   - CSV writer service
   - Token refill service
6. Start HTTP server
7. Register health check endpoints
8. Begin accepting requests

#### Startup Logging
```
[INF] Starting Smart Proxy v1.0.0
[INF] Database initialized at /app/data/smart-proxy.db
[INF] Loaded 1500 proxies (800 ready, 500 blocked, 200 banned)
[INF] Starting evaluation service (10 evals/second)
[INF] Starting 4 proxy collection services
[INF] CSV writer initialized at /app/requests
[INF] Admin server listening on http://+:80
[INF] Proxy server listening on http://+:8090
[INF] Smart Proxy started successfully
```
