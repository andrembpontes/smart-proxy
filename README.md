# Smart Proxy

A high-performance HTTP/HTTPS/SOCKS4/SOCKS5 proxy server that transparently manages unreliable public proxies for web scraping and crawling operations.

## Overview

Smart Proxy acts as a single proxy interface while automatically managing a pool of public proxies in the background. It handles proxy failures, retries, rate limiting, and health monitoring to provide reliable scraping capabilities.

## Key Features

### Core Functionality
- **Transparent Proxy Management**: Use as a single proxy, smart-proxy handles the complexity
- **Automatic Proxy Collection**: Scrape public proxy sources automatically
- **Intelligent Health Monitoring**: Continuous evaluation of proxy availability and correctness
- **Smart Retry Logic**: Automatic retries with different proxies on failures
- **Dual Rate Limiting**: Per-proxy and per-domain rate limiting with circuit breakers

### Advanced Features
- **Real-time Admin UI**: Blazor WebAssembly administrative interface with polling updates
- **RESTful Admin API**: Complete management and monitoring API
- **Prometheus Metrics**: Comprehensive metrics for monitoring
- **SQLite Storage**: Persistent proxy and statistics storage
- **Docker Deployment**: Single-container deployment

## Architecture

### Spec-Driven Development
This project follows spec-driven development methodology. Each feature is fully specified in the `specs/` directory:

- [`specs/eval_proxy.md`](specs/eval_proxy.md) - Proxy evaluation and health monitoring
- [`specs/auto_retry.md`](specs/auto_retry.md) - Intelligent retry mechanism
- [`specs/rate_limit.md`](specs/rate_limit.md) - Rate limiting and circuit breakers
- [`specs/public_proxy_collector.md`](specs/public_proxy_collector.md) - Public proxy collection
- [`specs/proxy_selector.md`](specs/proxy_selector.md) - Intelligent proxy selection
- [`specs/admin_api.md`](specs/admin_api.md) - Administrative API
- [`specs/admin_ui.md`](specs/admin_ui.md) - Administrative web interface
- [`specs/deployment.md`](specs/deployment.md) - Docker deployment and configuration

### Technology Stack
- **.NET 8** with ASP.NET Core
- **Entity Framework Core** with SQLite
- **Blazor WebAssembly** for admin UI
- **Prometheus** for metrics
- **Docker** for deployment

## Quick Start

### Prerequisites
- Docker and Docker Compose
- .NET 8 SDK (for development)

### Running with Docker
```bash
# Clone the repository
git clone <repository-url>
cd smart-proxy

# Run with Docker Compose (includes test target)
docker-compose up -d

# Access admin UI
open http://localhost/admin
```

### Docker Compose Example
```yaml
version: '3.8'
services:
  smart-proxy:
    build: .
    ports:
      - "80:80"      # Admin UI, API, Docs
      - "8090:8090"  # HTTP Proxy
    volumes:
      - ./data:/app/data          # SQLite DB
      - ./requests:/app/requests  # CSV request logs
    environment:
      - SMART_PROXY_DB_PATH=/app/data/smart-proxy.db
      - SMART_PROXY_REQUESTS_PATH=/app/requests
      - SMART_PROXY_ADMIN_PORT=80
      - SMART_PROXY_PROXY_PORT=8090
    depends_on:
      - whoami

  # Test target for proxy evaluation
  whoami:
    image: traefik/whoami
    ports:
      - "9000:80"
```

### Test Target Setup
Smart Proxy uses a test target to evaluate proxy health. The default configuration expects a `traefik/whoami` container that echoes request details. Configure your test target URL in `appsettings.json`:
```json
{
  "EvalProxy": {
    "TestTargetUrl": "http://whoami:8443"
  }
}
```

### Development Setup
```bash
# Install dependencies
dotnet restore

# Run the application
dotnet run

# Run tests
dotnet test
```

## Usage

### As a Proxy
Configure your scraping tools to use:
```
http://localhost:8090
```

Smart Proxy will automatically:
1. Select the best available proxy
2. Handle rate limiting
3. Retry failed requests with different proxies
4. Monitor proxy health
5. Collect new proxies as needed

### Admin Interface
Access the web admin interface at `http://localhost/admin` to:
- Monitor proxy pool health
- View performance statistics
- Configure rate limits
- Manage proxy sources
- View real-time metrics

### API Endpoints
- `GET /metrics` - Prometheus metrics
- `GET /healthz` - Health check
- `GET /api/proxies` - Proxy management API
- `GET /api/stats/overview` - System statistics

## Configuration

### Basic Configuration (appsettings.json)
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
    }
  },
  "AutoRetry": {
    "MaxAttempts": 5,
    "TimeoutSeconds": 30
  },
  "EvalProxy": {
    "TestIntervalSeconds": 300,
    "TestTimeoutSeconds": 30
  }
}
```

### Environment Variables
- `SMART_PROXY_ADMIN_PORT` - Admin UI, API, and docs port (default: 80)
- `SMART_PROXY_PROXY_PORT` - HTTP proxy port (default: 8090)
- `SMART_PROXY_DB_PATH` - SQLite database path
- `SMART_PROXY_REQUESTS_PATH` - CSV request logs directory

## Monitoring

### Prometheus Metrics
- `proxy_eval_total_tests{outcome, proxy}` - Proxy test results
- `retry_attempts_total{outcome, attempt_number}` - Retry statistics
- `rate_limit_tokens{key, type}` - Rate limiting status
- `circuit_breaker_state{key, state}` - Circuit breaker status

### Health Checks
- `/healthz` - Overall system health
- `/healthz/proxies` - Proxy pool health
- `/healthz/database` - Database connectivity

## Development

### Project Structure
```
smart-proxy/
├── src/                    # Source code
│   ├── SmartProxy.Core/    # Core business logic
│   ├── SmartProxy.Api/     # HTTP API
│   ├── SmartProxy.Admin/   # Admin UI
│   └── SmartProxy.Tests/   # Tests
├── specs/                  # Feature specifications
├── docker/                 # Docker files
└── docs/                   # Documentation
```

### Running Tests
```bash
# Unit tests
dotnet test src/SmartProxy.Tests/

# Integration tests
dotnet test src/SmartProxy.IntegrationTests/

# Performance tests
dotnet test src/SmartProxy.PerformanceTests/
```

### Code Quality
- .NET code analyzers and formatting
- Minimum 80% test coverage required
- Comprehensive error handling
- Structured logging with Serilog

## Contributing

1. Follow the spec-driven development approach
2. Create/update specifications before implementing
3. Ensure all tests pass
4. Update documentation
5. Follow the existing code style

## License

[License information]

## Support

For support and questions:
- Create an issue in the repository
- Check the admin interface for diagnostic information
- Review the logs for detailed error information
