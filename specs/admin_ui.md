# Admin UI Feature Specification

## Overview
Blazor Server-based administrative interface for monitoring and managing the smart-proxy system with real-time updates.

## Core Requirements

### 1. Technology Stack
- **Framework**: Blazor WebAssembly (.NET 8)
- **UI Components**: Blazor Bootstrap or Radzen
- **Real-time**: Polling-based updates (no SignalR dependency)
- **Authentication**: None (as requested)
- **Deployment**: Same Docker container as main application

### 2. Port Configuration

| Port | Purpose |
|------|--------|
| **80** | Admin UI, Admin API, OpenAPI docs |
| **8090** | HTTP Proxy endpoint |

#### URL Routing (Port 80)
```
:80/admin/*     → Blazor WebAssembly Admin UI
:80/api/*       → Admin API
:80/docs/*      → Swagger UI (OpenAPI)
:80/            → 302 Redirect to /admin/
```

#### Configuration
```csharp
// Program.cs routing
app.MapFallbackToFile("/admin/{*path:nonfile}", "admin/index.html");
app.UseSwaggerUI(c => c.RoutePrefix = "docs");

app.MapGet("/", () => Results.Redirect("/admin/"));
```

#### Environment Variables
- `SMART_PROXY_ADMIN_PORT` - Admin/API port (default: 80)
- `SMART_PROXY_PROXY_PORT` - Proxy port (default: 8090)

### 3. UI Layout & Navigation

#### Main Layout Structure
```
┌─────────────────────────────────────────────────────┐
│ Header: Smart Proxy Admin                           │
├─────────────────────────────────────────────────────┤
│ Sidebar                │ Main Content Area          │
│ ├ Dashboard            │                            │
│ ├ Proxies             │                            │
│ ├ Sources             │                            │
│ ├ Requests            │                            │
│ ├ Domains             │                            │
│ └ Configuration       │                            │
└─────────────────────────────────────────────────────┘
```

#### Navigation Menu
- **Dashboard**: System overview with key metrics
- **Proxies**: Proxy list, import, and management
- **Sources**: Proxy source configuration and status
- **Requests**: Last 100 requests with details (from in-memory buffer)
- **Domains**: Domain groups for rate limiting
- **Configuration**: Read-only system settings (edit requires restart)

### 4. Dashboard Page

#### Key Metrics Display
```csharp
public class DashboardViewModel
{
    public int TotalProxies { get; set; }
    public int HealthyProxies { get; set; }
    public double SystemSuccessRate { get; set; }
    public TimeSpan AverageLatency { get; set; }
    public int ActiveSources { get; set; }
    public long TotalRequests { get; set; }
    public double RequestsPerSecond { get; set; }
    public DateTime LastUpdate { get; set; }
}
```

#### Dashboard Components
- **Metric Cards**: Large, colorful cards showing key numbers
- **Health Gauge**: Visual representation of system health
- **Request Rate Chart**: Real-time requests per second graph
- **Proxy Status Pie Chart**: Healthy vs unhealthy proxy distribution
- **Recent Activity**: Timeline of recent system events
- **Quick Actions**: Buttons for common tasks (test all proxies, collect now, etc.)

#### Real-time Updates
- SignalR connection for live metric updates
- Auto-refresh every 5 seconds
- Manual refresh button
- Connection status indicator

### 5. Proxy Management Page

#### Proxy List View
```csharp
public class ProxyListViewModel
{
    public List<ProxyDto> Proxies { get; set; }
    public int CurrentPage { get; set; }
    public int TotalPages { get; set; }
    public string SortColumn { get; set; }
    public bool SortAscending { get; set; }
    public ProxyFilter Filter { get; set; }
}
```

#### Features
- **Sortable Columns**: Address, Type, Country, ActiveState, EvalState, Success Rate, Latency
- **Filtering**: By type (HTTP/HTTPS/SOCKS4/SOCKS5), country, source, state
- **Pagination**: 50 items per page with navigation
- **Search**: Quick search by address or country
- **Status Indicators**: Color-coded by ActiveState and EvalState
  - ACTIVE+PASS: Green
  - ACTIVE+TAMPERED: Yellow
  - BLOCKED: Orange
  - BANNED: Red
  - PENDING: Gray

#### CSV Import Feature
- **Upload**: Drag-and-drop or file picker for CSV
- **Client-side Preview**: Parse and validate CSV before submission
- **Preview Table**: Show parsed proxies with validation errors highlighted
- **Submit**: Send validated proxies to API
- **Results**: Show imported/skipped/error counts

#### Proxy Details Modal
```csharp
public class ProxyDetailViewModel
{
    public ProxyDto Proxy { get; set; }
    public List<ProxyTestResult> RecentTests { get; set; }
    public ProxyPerformanceStats Performance { get; set; }
    public bool IsLoading { get; set; }
}
```

#### Detail View Features
- **Comprehensive Information**: Address, type, country, state, timestamps
- **State Display**: ActiveState, EvalState, BlockedUntil, BlockedReason, BannedReason
- **Stats Display**: SuccessRate, AverageLatencyMs, TotalRequests, ErrorCount
- **Manual Actions**: Test proxy, Unban (if banned)
- **Timestamps**: FirstSeen, LastSeen, LastEvaluatedAt

### 6. Source Management Page

#### Source List View
```csharp
public class SourceListViewModel
{
    public List<SourceConfigDto> Sources { get; set; }
    public Dictionary<string, CollectionStats> Stats { get; set; }
}
```

#### Features
- **Source Status**: Enabled/disabled with visual indicators
- **Collection Schedule**: Next scrape time countdown
- **Last Collection Results**: Success count, errors, duration
- **Configuration**: Edit scrape interval and settings
- **Manual Collection**: Trigger immediate scraping
- **Add New Source**: Form for adding custom proxy sources

#### Source Configuration Modal
```csharp
public class SourceConfigViewModel
{
    public string Name { get; set; }
    public bool Enabled { get; set; }
    public int ScrapeIntervalSeconds { get; set; }
    public Dictionary<string, object> Settings { get; set; }
    public List<string> AvailableSettings { get; set; }
}
```

### 7. Requests Page

Displays last 100 requests from in-memory circular buffer.

#### Request List View
```csharp
public class RequestListViewModel
{
    public List<RecentRequestDto> Requests { get; set; }
    public int BufferSize { get; set; } = 100;
}

public class RecentRequestDto
{
    public DateTime Timestamp { get; set; }
    public string ProxyAddress { get; set; }
    public string TargetUrl { get; set; }
    public string TargetDomainGroup { get; set; }
    public int StatusCode { get; set; }
    public int LatencyMs { get; set; }
    public bool Success { get; set; }
    public int Attempts { get; set; }
    public string? RequestBody { get; set; }   // Capped at 1MB
    public string? ResponseBody { get; set; }  // Capped at 1MB
}
```

#### Features
- **Real-time Updates**: New requests appear at top via SignalR
- **Request Details Modal**: Show full request/response including body
- **Status Indicators**: Color-coded by success/failure
- **Filtering**: By status code, success, proxy, domain

### 8. Domains Page

Manage domain groups for rate limiting.

#### Domain Group List
- **Domain**: The domain suffix for grouping
- **Rate Limit**: Current max tokens and refill rate
- **Rate Multiplier**: Current adaptive rate multiplier (reduced on 429s)
- **Paused Until**: If paused due to 429
- **Actions**: Edit, Delete, Reset Rate

#### Add/Edit Domain Group Modal
- **Domain**: Domain suffix (e.g., "google.com")
- **Max Tokens**: Burst limit
- **Refill Rate**: Tokens per second
- **Reset Rate**: Button to reset adaptive multiplier to 1.0

### 9. Configuration Page

Configuration is **read-only** in the UI. Changes require editing `appsettings.json` and restarting.

#### Configuration Display
```csharp
public class ConfigurationViewModel
{
    public RateLimitConfig RateLimit { get; set; }
    public AutoRetryConfig AutoRetry { get; set; }
    public EvalProxyConfig EvalProxy { get; set; }
    public ProxySelectorConfig ProxySelector { get; set; }
}
```

#### Features
- **Read-Only Display**: Show current configuration values
- **Restart Required Banner**: Prominent message that changes require restart
- **Configuration Path**: Show path to `appsettings.json`
- **Copy to Clipboard**: Button to copy current config as JSON

#### Admin Actions Section
- **Reset All Statistics**: Clear all stats in SQLite (keeps proxies)
- **Unban All Proxies**: Set all BANNED proxies to ACTIVE
- **Confirmation Dialogs**: Require confirmation for destructive actions

### 10. Data Refresh Strategy

Since Blazor WebAssembly doesn't use SignalR, data is refreshed via polling:

#### Polling Intervals
- **Dashboard metrics**: Every 5 seconds
- **Proxy list**: Every 30 seconds (or manual refresh)
- **Recent requests**: Every 10 seconds
- **Domain groups**: Every 30 seconds

#### Implementation
```csharp
@implements IDisposable

@code {
    private Timer? _refreshTimer;
    
    protected override void OnInitialized()
    {
        _refreshTimer = new Timer(async _ => 
        {
            await LoadDataAsync();
            await InvokeAsync(StateHasChanged);
        }, null, TimeSpan.Zero, TimeSpan.FromSeconds(5));
    }
    
    public void Dispose() => _refreshTimer?.Dispose();
}
```

#### Manual Refresh
- Refresh button on each page
- Pull-to-refresh on mobile

### 11. Component Library

#### Custom Blazor Components
```csharp
// MetricCard.razor
<div class="metric-card @StatusClass">
    <div class="metric-value">@Value</div>
    <div class="metric-label">@Label</div>
    @if (Trend != null)
    {
        <div class="metric-trend @TrendClass">@Trend</div>
    }
</div>

// ProxyStatusIndicator.razor
<span class="proxy-status @StatusClass" title="@Tooltip">
    <i class="fas fa-circle"></i>
</span>

// RealTimeChart.razor
<div class="chart-container">
    <canvas id="@ChartId"></canvas>
</div>
```

#### Reusable UI Elements
- **Status Indicators**: Consistent visual status representation
- **Data Tables**: Sortable, filterable tables with pagination
- **Charts**: Reusable chart components with Chart.js integration
- **Modals**: Consistent modal dialogs for forms and details
- **Loading States**: Skeleton loaders and spinners

### 12. Responsive Design

#### Breakpoints
- **Desktop**: 1200px+ - Full multi-column layout
- **Tablet**: 768px-1199px - Collapsible sidebar
- **Mobile**: <768px - Stacked layout, hamburger menu

#### Mobile Adaptations
- **Collapsible Sidebar**: Hamburger menu for navigation
- **Simplified Tables**: Horizontal scrolling for complex tables
- **Touch-friendly**: Larger tap targets and gestures
- **Reduced Charts**: Simpler charts for small screens

### 13. Performance Considerations

#### Optimization Strategies
- **Component Lazy Loading**: Load components on demand
- **Virtual Scrolling**: For large proxy lists
- **Debounced Updates**: Throttle rapid UI updates
- **Caching**: Cache API responses and computed data
- **SignalR Optimization**: Efficient message batching

#### Memory Management
- **Dispose Pattern**: Proper disposal of resources
- **Event Handler Cleanup**: Remove event handlers on component disposal
- **Timer Management**: Clear timers when components unmount
- **Connection Pooling**: Reuse HTTP connections efficiently

### 14. Acceptance Criteria

#### Functional Tests
- [ ] All pages load and display data correctly
- [ ] Real-time updates work as expected
- [ ] Form validation prevents invalid submissions
- [ ] Navigation and routing work properly
- [ ] Error states display helpful messages

#### Performance Tests
- [ ] Initial page load <3 seconds
- [ ] Real-time updates <100ms latency
- [ ] Large proxy lists scroll smoothly
- [ ] Memory usage stable during extended use
- [ ] SignalR reconnection works reliably

#### Usability Tests
- [ ] Interface intuitive for new users
- [ ] Common tasks easy to accomplish
- [ ] Responsive design works on mobile
- [ ] Accessibility features functional
- [ ] Error messages clear and actionable

### 15. Deployment Integration

#### Docker Configuration
```dockerfile
EXPOSE 80
EXPOSE 8090

ENV SMART_PROXY_ADMIN_PORT=80
ENV SMART_PROXY_PROXY_PORT=8090
```

#### Static Assets
- Blazor WASM files served from `/admin/`
- CSS/JS bundling and minification
- Cache headers for static content
- Gzip compression enabled
