# Public Proxy Collector Feature Specification

## Overview
Plugin-based system for automatically collecting public proxy servers from various web sources. Supports HTTP, HTTPS, SOCKS4, and SOCKS5 proxies. Also supports manual CSV import.

## Core Requirements

### 1. Proxy Address Format

All proxies use the format: `{protocol}://{host}:{port}`

| Protocol | Example |
|----------|--------|
| HTTP | `http://192.168.1.1:8080` |
| HTTPS | `https://192.168.1.1:8080` |
| SOCKS4 | `socks4://192.168.1.1:1080` |
| SOCKS5 | `socks5://192.168.1.1:1080` |

### 2. IP Normalization

All IP addresses are normalized before storage to enable duplicate detection:
- Remove leading zeros: `192.168.001.001` → `192.168.1.1`
- Normalize ports: `08080` → `8080`
- Lowercase protocol: `HTTP://` → `http://`
- **IPv4 Only**: Only IPv4 addresses supported (no IPv6)
- **No SOCKS Auth**: SOCKS4/SOCKS5 proxies without authentication only

### 3. Plugin Architecture

#### IProxySource Interface
```csharp
public interface IProxySource
{
    string Name { get; }
    string Description { get; }
    TimeSpan DefaultScrapeInterval { get; }
    
    Task<ICollection<ProxyImport>> SourceProxiesAsync(CancellationToken cancellationToken);
    Task<bool> ValidateConfigurationAsync();
}
```

#### ProxyImport Data Model
```csharp
public class ProxyImport
{
    public string Address { get; set; }      // e.g., "socks5://192.168.1.1:1080"
    public string? Country { get; set; }     // ISO 3166-1 alpha-2 (e.g., "US")
}
```

### 2. Built-in Proxy Sources

#### Free Proxy List Sources
- **FreeProxyList.net**: HTTP/HTTPS proxies with country info
- **ProxyList.geonode.com**: API-based proxy list with filtering
- **Spys.me**: Text-based proxy lists with anonymity levels
- **HideMy.name**: JSON API with proxy ratings

#### Configuration Examples
```json
{
  "ProxySources": {
    "FreeProxyList": {
      "Enabled": true,
      "ScrapeIntervalSeconds": 3600,
      "MaxProxiesPerScrape": 100,
      "Countries": ["US", "GB", "DE", "FR"]
    },
    "GeonodeAPI": {
      "Enabled": true,
      "ScrapeIntervalSeconds": 1800,
      "ApiKey": "optional-api-key",
      "Protocols": ["HTTP", "HTTPS"],
      "AnonymityLevel": "elite"
    }
  }
}
```

### 3. Scraping Engine

#### Background Service: ProxyCollectionService
- **Scheduling**: Configurable intervals per source
- **Parallel Collection**: Multiple sources scraped simultaneously
- **Deduplication**: Remove duplicate proxy addresses across sources
- **Validation**: Basic format validation before storage
- **Persistence**: Store in SQLite database

#### Collection Flow
1. Trigger source scraping based on schedule
2. Execute IProxySource.SourceProxiesAsync()
3. Normalize IP addresses and ports
4. Validate proxy format (protocol://host:port)
5. Deduplicate against existing proxy list (skip silently if exists)
6. Store new proxies with `ActiveState=ACTIVE`, `EvalState=PENDING`
7. Update `LastSeen` timestamp for existing proxies
8. Update collection statistics

### 4. Manual CSV Import

#### CSV Format
```csv
address,country
socks5://192.168.1.1:1080,US
http://10.0.0.1:8080,GB
https://proxy.example.com:3128,
```

- **address** (required): `{protocol}://{host}:{port}` format
- **country** (optional): ISO 3166-1 alpha-2 code
- **source_name**: Automatically set to `"CSV"`

#### Import Behavior
- **Duplicates**: Last writer wins - `SourceName` and other fields are updated
- `FirstSeen` set only on new proxies
- `LastSeen` updated for all imported proxies (including existing)
- UI provides client-side CSV parsing preview before submission

### 5. Service Interfaces

#### IProxyCollectorService
```csharp
public interface IProxyCollectorService
{
    Task StartCollectionAsync(CancellationToken cancellationToken);
    Task StopCollectionAsync();
    Task<CollectionResult> CollectFromSourceAsync(string sourceName, CancellationToken cancellationToken);
    Task<CollectionStats> GetCollectionStatsAsync();
    Task<IEnumerable<ProxySourceConfig>> GetSourceConfigsAsync();
    Task UpdateSourceConfigAsync(string sourceName, ProxySourceConfig config);
}
```

#### IProxyRepository
```csharp
public interface IProxyRepository
{
    Task AddProxiesAsync(IEnumerable<Proxy> proxies);
    Task RemoveProxiesAsync(IEnumerable<string> addresses);
    Task<Proxy> GetProxyAsync(string address);
    Task<IEnumerable<Proxy>> GetProxiesBySourceAsync(string source);
    Task<IEnumerable<Proxy>> GetAllProxiesAsync();
    Task<int> GetProxyCountAsync();
}
```

### 6. Configuration Management

#### ProxySourceConfig Model
```csharp
public class ProxySourceConfig
{
    public string Name { get; set; }
    public bool Enabled { get; set; }
    public int ScrapeIntervalSeconds { get; set; }
    public Dictionary<string, object> Settings { get; set; }
    public DateTime LastScrape { get; set; }
    public DateTime NextScrape { get; set; }
    public int LastScrapeCount { get; set; }
    public string LastError { get; set; }
}
```

#### Configuration
- Source configurations stored in SQLite
- Managed via Admin API
- Configuration changes require restart to apply

### 7. Error Handling & Resilience

#### Collection Failures
- **Network Errors**: Retry with exponential backoff
- **Parsing Errors**: Log and continue with partial results
- **Source Unavailable**: Temporarily disable source
- **Rate Limiting**: Respect source rate limits

#### Error Recovery
- Automatic retry for failed collections
- Source health tracking
- Gradual backoff for consistently failing sources
- Manual source enable/disable via admin API

### 8. Database Schema

#### Proxies Table
See `specs/eval_proxy.md` for complete Proxies table schema. Key fields for collection:

```sql
-- Collection-related fields in Proxies table
Address TEXT PRIMARY KEY,        -- e.g., "socks5://192.168.1.1:1080"
Type TEXT NOT NULL,              -- HTTP, HTTPS, SOCKS4, SOCKS5
Host TEXT NOT NULL,
Port INTEGER NOT NULL,
Country TEXT,                    -- ISO 3166-1 alpha-2
SourceName TEXT NOT NULL,        -- e.g., "FreeProxyList", "CSV"
FirstSeen DATETIME NOT NULL,
LastSeen DATETIME NOT NULL
```

#### ProxySources Table
```sql
CREATE TABLE ProxySources (
    Name TEXT PRIMARY KEY,
    Enabled INTEGER NOT NULL,
    ScrapeIntervalSeconds INTEGER NOT NULL,
    Settings TEXT, -- JSON
    LastScrape DATETIME,
    NextScrape DATETIME,
    LastScrapeCount INTEGER,
    LastError TEXT
);
```

#### CollectionStats Table
```sql
CREATE TABLE CollectionStats (
    Id INTEGER PRIMARY KEY AUTOINCREMENT,
    SourceName TEXT NOT NULL,
    ScrapeTime DATETIME NOT NULL,
    ProxiesFound INTEGER NOT NULL,
    ProxiesAdded INTEGER NOT NULL,
    Errors INTEGER NOT NULL,
    DurationMs INTEGER NOT NULL
);
```

### 9. Built-in Source Implementations

#### FreeProxyListSource
```csharp
public class FreeProxyListSource : IProxySource
{
    public string Name => "FreeProxyList";
    public string Description => "Free-proxy-list.net HTTP proxies";
    public TimeSpan DefaultScrapeInterval => TimeSpan.FromHours(1);
    
    public async Task<ICollection<Proxy>> SourceProxiesAsync(CancellationToken token)
    {
        // Scrape https://free-proxy-list.net/
        // Parse HTML table for proxy information
        // Extract IP, port, country, anonymity, speed
    }
}
```

#### GeonodeAPISource
```csharp
public class GeonodeAPISource : IProxySource
{
    public string Name => "GeonodeAPI";
    public string Description => "Geonode proxy API service";
    public TimeSpan DefaultScrapeInterval => TimeSpan.FromMinutes(30);
    
    public async Task<ICollection<Proxy>> SourceProxiesAsync(CancellationToken token)
    {
        // Call https://proxylist.geonode.com/api/proxy-list
        // Parse JSON response with filtering options
        // Apply configured filters (country, protocol, etc.)
    }
}
```

### 10. Acceptance Criteria

#### Functional Tests
- [ ] All configured sources scrape successfully
- [ ] Duplicate proxies skipped silently
- [ ] IP addresses normalized before storage
- [ ] New proxies created with EvalState=PENDING
- [ ] LastSeen updated for existing proxies on re-scrape
- [ ] CSV import works with preview in UI
- [ ] HTTP, HTTPS, SOCKS4, SOCKS5 all supported
- [ ] Source failures handled gracefully
- [ ] Configuration changes require restart

#### Performance Tests
- [ ] Collection completes within source intervals
- [ ] Multiple sources run in parallel
- [ ] Database updates don't block collection
- [ ] Memory usage stable during collection

#### Integration Tests
- [ ] Works with proxy evaluation service
- [ ] Properly integrates with rate limiting
- [ ] Admin API can manage sources
- [ ] Statistics collection accurate

### 11. Monitoring & Metrics

#### Prometheus Metrics
- `proxy_collection_total{source, outcome}` - Collection attempts by outcome
- `proxy_collected_total{source}` - Proxies collected by source
- `proxy_collection_duration_seconds{source}` - Collection duration
- `proxy_sources_active` - Number of active sources
- `proxy_database_size` - Total proxies in database

#### Health Checks
- Collection service running status
- Last successful collection per source
- Database connectivity and size

### 12. Admin API Integration

#### Source Management Endpoints
```
GET    /api/sources              - List all proxy sources
GET    /api/sources/{name}       - Get specific source config
PUT    /api/sources/{name}       - Update source config
POST   /api/sources/{name}/scrape - Trigger manual collection
DELETE /api/sources/{name}       - Disable source
```

#### Manual Import Endpoint
```
POST   /api/proxies/import       - Import proxies from CSV
```

Request body:
```json
{
  "proxies": [
    { "address": "socks5://192.168.1.1:1080", "country": "US" },
    { "address": "http://10.0.0.1:8080" }
  ]
}
```

Response:
```json
{
  "imported": 1,
  "skipped": 1,
  "errors": []
}
```

#### Collection Statistics
```
GET    /api/sources/stats        - Collection statistics
GET    /api/sources/{name}/stats - Per-source statistics
GET    /api/proxies/count        - Total proxy count
```
