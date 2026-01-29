# Proxy Selector Feature Specification

## Overview
Plugin-based proxy selection system that intelligently chooses the optimal proxy for each request based on performance metrics and current state. Supports HTTP, HTTPS, SOCKS4, and SOCKS5 proxies.

## Core Requirements

### 1. Plugin Architecture

#### IProxySelector Interface
```csharp
public interface IProxySelector
{
    Task<Proxy> SelectProxyAsync(
        IReadOnlyList<string> excludedProxyAddresses,
        CancellationToken cancellationToken);
    
    Task<Proxy?> GetProxyByAddressAsync(string proxyAddress);
    
    void MarkProxyExcluded(string proxyAddress);  // Immediately exclude blocked/banned
}
```

**Key Design Points**:
- **Pure selection logic**: Selector only selects from available pool, no header parsing
- **Stateless per-request**: Caller passes `excludedProxyAddresses` (previously failed proxies)
- **No header handling**: `X-SP-*` headers are parsed and handled by request handler
- **Caller responsibility**: Request handler decides when to call selector vs use forced proxy
- `MarkProxyExcluded` immediately removes proxy from selection pool (for blocked/banned proxies)

**Note**: If `X-SP-Proxy-Address` header is provided, request handler should use that proxy directly without calling `SelectProxyAsync`. The selector is only called when automatic selection is needed.

#### IRequest Interface
```csharp
public interface IRequest
{
    string TargetUrl { get; }
    string Method { get; }
    Dictionary<string, string> Headers { get; }
    string TargetDomain { get; }
    DateTime RequestTime { get; }
}
```

#### Proxy Entity (simplified)
```csharp
public class Proxy
{
    public string Address { get; set; }           // e.g., "socks5://192.168.1.1:1080"
    public ProxyType Type { get; set; }           // HTTP, HTTPS, SOCKS4, SOCKS5
    public ActiveState ActiveState { get; set; }  // ACTIVE, BLOCKED, BANNED
    public EvalState EvalState { get; set; }      // PASS, TAMPERED, WRONG, PENDING
    public double SuccessRate { get; set; }
    public int AverageLatencyMs { get; set; }
    public int RecentUsageCount { get; set; }     // Rolling 24 hours
}
```

### 2. O(1) Selection with Alias Method

For thousands of proxies, we need **true O(1)** selection. The **Alias Method** (Vose's algorithm) achieves this.

#### Why Not Binary Search?
Binary search on prefix sums is O(log n). With 10,000 proxies, that's ~13 comparisons per selection. Under high load (1000+ req/s), this adds up significantly.

#### The Problem
With 10,000 proxies and different weights, we need to pick one randomly according to their weights. Naive approaches:
- **Linear scan**: O(n) - too slow
- **Binary search on prefix sums**: O(log n) - still 13+ comparisons per selection

#### The Alias Method Solution

**Key insight**: Transform any weighted distribution into a structure where each "slot" has exactly probability 1/n, but each slot can contain pieces of up to 2 items.

##### Step 1: Normalize Weights
```
Proxies: [A, B, C, D]
Weights: [0.5, 0.25, 0.15, 0.10]  (sum = 1.0)

Scale to n (4 slots): multiply each by n
Scaled:  [2.0, 1.0, 0.6, 0.4]
```

##### Step 2: Build Alias Table
Each slot gets:
- **Probability**: How much of this slot is "self"
- **Alias**: Which other proxy fills the rest

```
Slot 0 (A): prob=1.0, alias=A  (A has excess, donates to others)
Slot 1 (B): prob=1.0, alias=B  (B is exactly 1.0)
Slot 2 (C): prob=0.6, alias=A  (C=0.6, A fills remaining 0.4)
Slot 3 (D): prob=0.4, alias=A  (D=0.4, A fills remaining 0.6)
```

##### Step 3: O(1) Selection
```csharp
// Two random numbers, two array lookups, done!
int i = Random.Next(n);           // Pick slot 0-3
double coin = Random.NextDouble(); // Flip coin

if (coin < probability[i])
    return proxies[i];            // Use slot's own proxy
else
    return proxies[alias[i]];     // Use alias proxy
```

##### Visual Example
```
Before (variable weights):
[====A====][==B==][=C=][D]

After (uniform slots, each exactly 1/4):
┌─────────┬─────────┬─────────┬─────────┐
│   A     │   B     │ C | A   │ D | A   │
│  100%   │  100%   │60%|40%  │40%|60%  │
└─────────┴─────────┴─────────┴─────────┘
  Slot 0    Slot 1    Slot 2    Slot 3
```

**Selection flow examples**:
1. Random slot = 2 → look at slot 2
2. Random coin = 0.35 → 0.35 < 0.6 (C's probability) → **return C**

Or:
1. Random slot = 3 → look at slot 3
2. Random coin = 0.7 → 0.7 > 0.4 (D's probability) → **return A** (the alias)

#### Complexity Summary

| Operation | Complexity |
|-----------|------------|
| Build table | O(n) once every 5 minutes |
| Select proxy | O(1) per request |
| Mark excluded | O(1) - just add to HashSet |

With 10,000 proxies and 1000 req/s:
- Old way: 13 comparisons × 1000 = 13,000 comparisons/sec
- Alias method: 2 random + 2 lookups × 1000 = effectively instant

The table is rebuilt every 5 minutes to incorporate weight changes. Between rebuilds, excluded proxies (blocked/banned) are skipped via a HashSet check.

#### Weight Calculation Formula
```
Proxy Score = (SuccessRate * 0.4) + (LatencyScore * 0.4) + (UsageScore * 0.2)

Where:
- SuccessRate: 0.0 to 1.0 (higher is better)
- LatencyScore: 1.0 / (1 + latency_seconds) (lower latency = higher score)
- UsageScore: 1.0 / (1 + recent_usage_count) (less used = higher score)

TAMPERED Penalty:
- TAMPERED proxies get 0.8x weight multiplier (lower priority than PASS)

Zero-Weight Handling:
- Proxies with calculated weight <= 0 are EXCLUDED from alias table entirely
```

#### Exclusion Criteria
Proxies are excluded from selection if:
- **ActiveState != ACTIVE**: BLOCKED or BANNED
- **EvalState not in (PASS, TAMPERED)**: PENDING or WRONG
- **Marked excluded**: Via `MarkProxyExcluded()` call
- **Zero weight**: Calculated weight <= 0

#### Usage Tracking
- Every call to `SelectProxyAsync()` that returns a proxy increments that proxy's `RecentUsageCount` by 1
- Usage counts are tracked in-memory with 24-hour rolling window

### 3. Data Models

#### ProxySelectionContext
```csharp
public class ProxySelectionContext
{
    public IRequest Request { get; set; }
    public IEnumerable<IProxy> AvailableProxies { get; set; }
    public IEnumerable<IProxy> ExcludedProxies { get; set; }
    public Dictionary<string, string> ExclusionReasons { get; set; }
    public DateTime SelectionTime { get; set; }
}
```

#### ProxyStatsUpdate
```csharp
public class ProxyStatsUpdate
{
    public bool Success { get; set; }
    public TimeSpan Latency { get; set; }
    public string ErrorMessage { get; set; }
    public DateTime CompletionTime { get; set; }
    public string TargetDomain { get; set; }
}
```

#### WeightedProxy
```csharp
public class WeightedProxy
{
    public IProxy Proxy { get; set; }
    public double Weight { get; set; }
    public double SuccessRateComponent { get; set; }
    public double LatencyComponent { get; set; }
    public double UsageComponent { get; set; }
}
```

### 4. Service Implementation

#### AliasTable (Precomputed Structure)
```csharp
public class AliasTable
{
    private readonly Proxy[] _proxies;
    private readonly double[] _probabilities;
    private readonly int[] _aliases;
    private readonly HashSet<int> _excludedIndices;
    
    public AliasTable(IReadOnlyList<Proxy> proxies, IReadOnlyList<double> weights)
    {
        _proxies = proxies.ToArray();
        _excludedIndices = new HashSet<int>();
        
        // Vose's Alias Method initialization
        var n = weights.Count;
        _probabilities = new double[n];
        _aliases = new int[n];
        
        var scaledWeights = weights.Select(w => w * n / weights.Sum()).ToArray();
        var small = new Queue<int>();
        var large = new Queue<int>();
        
        for (int i = 0; i < n; i++)
        {
            (scaledWeights[i] < 1.0 ? small : large).Enqueue(i);
        }
        
        while (small.Count > 0 && large.Count > 0)
        {
            var l = small.Dequeue();
            var g = large.Dequeue();
            
            _probabilities[l] = scaledWeights[l];
            _aliases[l] = g;
            
            scaledWeights[g] = (scaledWeights[g] + scaledWeights[l]) - 1.0;
            (scaledWeights[g] < 1.0 ? small : large).Enqueue(g);
        }
        
        while (large.Count > 0) _probabilities[large.Dequeue()] = 1.0;
        while (small.Count > 0) _probabilities[small.Dequeue()] = 1.0;
    }
    
    public Proxy? Select(IReadOnlyList<string> excludedAddresses)
    {
        // O(1) selection with retry for excluded proxies
        // In practice, few retries needed unless pool is nearly exhausted
        var excludedSet = excludedAddresses.Count > 0 
            ? new HashSet<string>(excludedAddresses) 
            : null;
        
        for (int attempt = 0; attempt < _proxies.Length; attempt++)
        {
            var i = Random.Shared.Next(_proxies.Length);
            var proxy = Random.Shared.NextDouble() < _probabilities[i] 
                ? _proxies[i] 
                : _proxies[_aliases[i]];
            
            if (!_excludedIndices.Contains(Array.IndexOf(_proxies, proxy)) 
                && (excludedSet == null || !excludedSet.Contains(proxy.Address)))
            {
                return proxy;
            }
        }
        return null;  // No available proxy
    }
    
    public void MarkExcluded(string proxyAddress)
    {
        var idx = Array.FindIndex(_proxies, p => p.Address == proxyAddress);
        if (idx >= 0) _excludedIndices.Add(idx);
    }
}
```

#### WeightedProbabilitySelector
```csharp
public class WeightedProbabilitySelector : IProxySelector
{
    private readonly IProxyRepository _proxyRepository;
    private readonly IConfiguration _configuration;
    private readonly ILogger<WeightedProbabilitySelector> _logger;
    
    private AliasTable _aliasTable;
    private DateTime _lastRecompute = DateTime.MinValue;
    private readonly TimeSpan _recomputeInterval = TimeSpan.FromMinutes(5);
    private readonly SemaphoreSlim _recomputeSemaphore = new(1, 1);  // Prefer async, no locks
    
    public async Task<Proxy> SelectProxyAsync(
        IReadOnlyList<string> excludedProxyAddresses,
        CancellationToken cancellationToken)
    {
        await EnsureAliasTableFreshAsync();
        
        var selectedProxy = _aliasTable.Select(excludedProxyAddresses);
        
        if (selectedProxy == null)
            throw new NoAvailableProxiesException();
        
        return selectedProxy;
    }
    
    public async Task<Proxy?> GetProxyByAddressAsync(string proxyAddress)
    {
        return await _proxyRepository.GetByAddressAsync(proxyAddress);
    }
    
    public void MarkProxyExcluded(string proxyAddress)
    {
        _aliasTable?.MarkExcluded(proxyAddress);
    }
    
    private async Task EnsureAliasTableFreshAsync()
    {
        if (DateTime.UtcNow - _lastRecompute < _recomputeInterval && _aliasTable != null)
            return;
        
        await _recomputeSemaphore.WaitAsync();
        try
        {
            if (DateTime.UtcNow - _lastRecompute < _recomputeInterval && _aliasTable != null)
                return;
            
            var startTime = DateTime.UtcNow;

            var proxies = await _proxyRepository.GetReadyProxiesAsync();  // ACTIVE + (PASS|TAMPERED)
            var weights = proxies.Select(CalculateWeight).ToList();
            
            // Filter out zero-weight proxies
            var filtered = proxies.Zip(weights, (p, w) => (p, w)).Where(x => x.w > 0).ToList();
            
            _aliasTable = new AliasTable(
                filtered.Select(x => x.p).ToList(), 
                filtered.Select(x => x.w).ToList());
            _lastRecompute = DateTime.UtcNow;
            
            _logger.LogInformation("Recomputed alias table with {Count} proxies in {Duration} ms", filtered.Count, DateTime.UtcNow - startTime);
        }
        finally
        {
            _recomputeSemaphore.Release();
        }
    }
    
    private double CalculateWeight(Proxy proxy)
    {
        var config = _configuration.GetSection("ProxySelector:WeightedProbability");
        var successWeight = config.GetValue("SuccessRateWeight", 0.4);
        var latencyWeight = config.GetValue("LatencyWeight", 0.4);
        var usageWeight = config.GetValue("UsageWeight", 0.2);
        
        var latencyScore = 1.0 / (1.0 + proxy.AverageLatencyMs / 1000.0);
        var usageScore = 1.0 / (1.0 + proxy.RecentUsageCount);
        
        var baseWeight = (proxy.SuccessRate * successWeight) 
                       + (latencyScore * latencyWeight) 
                       + (usageScore * usageWeight);
        
        // TAMPERED proxies get 0.8x weight (lower priority than PASS)
        return proxy.EvalState == EvalState.TAMPERED ? baseWeight * 0.8 : baseWeight;
    }
}
```

### 5. Configuration

#### appsettings.json
```json
{
  "ProxySelector": {
    "WeightedProbability": {
      "SuccessRateWeight": 0.4,
      "LatencyWeight": 0.4,
      "UsageWeight": 0.2,
      "RecomputeIntervalMinutes": 5,
      "RecentUsageWindowHours": 24
    }
  }
}
```

### 6. Plugin Registration

#### Service Collection Extensions
```csharp
public static class ProxySelectorExtensions
{
    public static IServiceCollection AddProxySelectors(this IServiceCollection services, IConfiguration configuration)
    {
        services.AddScoped<IProxyRepository, ProxyRepository>();
        services.AddScoped<WeightedProbabilitySelector>();
        
        // Register default selector
        var defaultSelector = configuration["ProxySelector:DefaultSelector"] ?? "WeightedProbability";
        
        services.AddScoped<IProxySelector>(provider =>
        {
            return defaultSelector switch
            {
                "WeightedProbability" => provider.GetRequiredService<WeightedProbabilitySelector>(),
                _ => throw new InvalidOperationException($"Unknown proxy selector: {defaultSelector}")
            };
        });
        
        return services;
    }
}
```

### 7. Statistics and Monitoring

#### Selection Metrics
- **Selection Count**: Number of times each proxy is selected
- **Selection Success Rate**: Success rate of requests using selected proxies
- **Exclusion Reasons**: Count of proxies excluded by reason
- **Weight Distribution**: Distribution of proxy weights over time

#### Prometheus Metrics
```csharp
// Selection metrics
private readonly Counter _proxySelectionsTotal = Metrics
    .CreateCounter("proxy_selections_total", "Total proxy selections", "proxy_address", "selector");
    
private readonly Histogram _selectionWeight = Metrics
    .CreateHistogram("proxy_selection_weight", "Proxy selection weight", "proxy_address");

// Exclusion metrics
private readonly Counter _proxy_exclusions_total = Metrics
    .CreateCounter("proxy_exclusions_total", "Total proxy exclusions", "reason");
```

### 8. Error Handling

#### No Available Proxies
```csharp
public class NoAvailableProxiesException : Exception
{
    public IEnumerable<string> ExclusionReasons { get; }
    
    public NoAvailableProxiesException(IEnumerable<string> exclusionReasons) 
        : base($"No available proxies. Exclusion reasons: {string.Join(", ", exclusionReasons)}")
    {
        ExclusionReasons = exclusionReasons;
    }
}
```

#### Selection Failures
- **Repository Errors**: Log and rethrow as service unavailable
- **Configuration Errors**: Use default weights and log warning
- **Calculation Errors**: Fallback to round-robin selection

### 9. Acceptance Criteria

#### Functional Tests
- [ ] Weighted selector prefers high-performing proxies
- [ ] Rate-limited proxies are excluded
- [ ] Circuit-broken proxies are excluded
- [ ] Unhealthy proxies are excluded
- [ ] Selection distribution matches weight probabilities

#### Performance Tests
- [ ] Selection latency <1ms (O(1) with alias method)
- [ ] Can handle 10,000+ selections per second
- [ ] Memory usage stable with large proxy pools
- [ ] Thread-safe concurrent selections
- [ ] Alias table recompute <100ms for 10,000 proxies

#### Integration Tests
- [ ] Integrates with rate limiting service
- [ ] Integrates with circuit breaker service
- [ ] Updates proxy statistics correctly
- [ ] Works with retry service
- [ ] Respects X-SP-Proxy-Address override
- [ ] Respects X-SP-Preferred-Proxy-Address list
- [ ] Configuration requires restart to apply

### 10. X-SP-* Header Handling

**Important**: Header handling is done by the **request handler**, NOT the proxy selector.

| Header | Behavior | Handler Responsibility |
|--------|----------|------------------------|
| `X-SP-Proxy-Address` | Use ONLY this proxy | Don't call selector, use `GetProxyByAddressAsync` directly |
| `X-SP-Preferred-Proxy-Address` | Try these first | Try each preferred proxy before calling `SelectProxyAsync` |

**Request Handler Implementation**:
```csharp
public class ProxyRequestHandler
{
    private readonly IProxySelector _proxySelector;
    
    public async Task<Proxy> GetProxyForRequestAsync(
        HttpRequestMessage request,
        IReadOnlyList<string> failedProxies,
        CancellationToken cancellationToken)
    {
        // 1. Check for forced proxy header - bypass selector entirely
        if (request.Headers.TryGetValues("X-SP-Proxy-Address", out var forced))
        {
            var forcedAddress = forced.First();
            var proxy = await _proxySelector.GetProxyByAddressAsync(forcedAddress);
            if (proxy == null || proxy.ActiveState != ActiveState.ACTIVE)
                throw new ProxyUnavailableException(forcedAddress);
            return proxy;
        }
        
        // 2. Check for preferred proxies header - try these first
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
        
        // 3. Normal selection via selector
        return await _proxySelector.SelectProxyAsync(failedProxies, cancellationToken);
    }
}
```

**Retry Flow in Request Handler**:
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
