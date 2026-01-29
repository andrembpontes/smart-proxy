# Smart Proxy Specification Questions

Please review and answer these questions. Use the format:
- **Answer**: [your answer]

After answering, I'll update the specs accordingly.

---

## README.md

### Q1: Test Target Documentation
Should the README include a section about the **test target setup** (traefik/whoami container)?
- **Answer**: sure, better info is always better

### Q2: Docker Compose Example
Do you want a **docker-compose.yml example** included that shows both smart-proxy and the whoami test target?
- **Answer**: sure

---

## specs/eval_proxy.md

### Q3: TAMPERED Classification Details
For **TAMPERED classification** - should we differentiate between content appended at the beginning vs. end? Or is any append acceptable as TAMPERED (vs WRONG)?
- **Answer**: any append is acceptable as TAMPERED

### Q4: Tampering Analytics
Should we track **which type of tampering** occurred (ad injection, SSL interception, content modification) for analytics purposes?
- **Answer**: nope, not needed tamper is enough

### Q5: Classification State Changes
What happens to **existing stats** when a proxy goes from PERFECT → TAMPERED? Should we flag it, reset stats, or just update the classification?
- **Answer**: just update the classification, lets keep a log of ALL requests using 2 different views: by-domain and by-proxy. those can be used to recompute stats in the future if needed. since this is an append only and I'm expecting a high volume of requests, I don't want to do any updates to the database. I want CSV files to be created hourly with all requests -- keep those files forever e.g. requests/by-proxy/2024-01-28T10:00:00Z-requests-by-proxy.csv and requests/by-domain/2024-01-28T10:00:00Z-requests-by-domain.csv
include headers as first line of the file

### Q6: Auto-Blacklist Mechanism
Should we automatically **blacklist/remove proxies** that are consistently WRONG? (e.g., after 10 consecutive failures)
- **Answer**: sure, lets create multi layer classification: STATE: ACTIVE / BLOCKED / BANNED -- and EVAL: PERFECT / TAMPERED / WRONG

### Q7: Quarantine State
Should there be a **"quarantine" state** for proxies that fail repeatedly, before permanently removing them? This gives them a chance to recover.
- **Answer**: EVAL=WRONG means BLOCKED state is set. if a proxy is in BLOCKED state for 10 consecutive evaluations, it is set to BANNED., STATE_REASON=Banned (10 consecutive wrong evaluations)

---

## specs/auto_retry.md

### Q8: Race Condition - Late First Response
For the **race condition strategy** - if the first request succeeds after 35s (after we've already started a second request), should we:
- A) Return the first response immediately
- B) Wait briefly to see if the second one completes faster
- C) Always return whichever completes first
- **Answer**: A) Return the first response immediately

### Q9: All Retries Failed - Error Response
What should happen if **all 5 proxy attempts fail**? 
- A) Return the last error
- B) Return the first error
- C) Return a combined/aggregated error with all attempt details
- **Answer**: A) if all 5 attempts fail, return the last error, if timeout is reached, return timeout error

### Q10: Retry Persistence
Should we **persist all retry attempts** to SQLite for analytics? This adds write overhead but provides detailed failure analysis.
- **Answer**: yes, all requests should be stored but NOT in sqlite, just in csv files. store stats in SQLite, just counters and metrics, computed from requests/csv files.

### Q11: Minimum Proxy Pool for Parallel Retries
Should we have a **minimum proxy pool size** check before starting parallel attempts? (e.g., if only 3 healthy proxies, don't start 5 parallel attempts)
- **Answer**: no, we should always try to use all available proxies, even if it means using the same proxy multiple times. but if available we should try to use different proxies for each attempt.

---

## specs/rate_limit.md

### Q12: Wildcard Domain Support
For **domain rate limiting** - should we support wildcard domains? (e.g., `*.example.com` to cover all subdomains with one config)
- **Answer**: yes, we should support wildcard domains. by default assume just first level domains (e.g. example.com) for grouping and group all subdomains (e.g. *.example.com) under the same domain. Allow to configure and provide a list of domains to be grouped under the same domain, using a regex pattern. If domain is not matched by any pattern, it is grouped under the first level domain by default as fallback

### Q13: HALF_OPEN Test Request Selection
When circuit breaker is **HALF_OPEN**, how should we select which requests are the "test" requests?
- A) First N requests that arrive
- B) Random selection
- C) Specific test endpoint
- **Answer**: There is NOT half open state, either is OPEN or CLOSED.  

### Q14: Rate Limit State Persistence
Should rate limit state (token buckets) **persist across restarts**? Or start fresh each time?
- **Answer**: No, rate limit state should not persist across restarts. 

### Q15: Adaptive Rate Limiting
Should we implement **adaptive rate limiting** - automatically adjust domain limits based on 429 responses from targets?
- **Answer**: Yes, thats a good idea

### Q16: Global Rate Limit
Should there be a **global rate limit** cap (overall system throughput limit) in addition to per-proxy and per-domain limits?
- **Answer**: No

---

## specs/public_proxy_collector.md

### Q17: Proxy Format Validation Strictness
Should we **validate proxy format** beyond basic regex? Examples:
- Check port is valid range (1-65535)
- Verify IP format strictly
- Attempt DNS resolution for hostname proxies
- **Answer**: No, we should just validate that the proxy is in the correct format and that it is reachable. Then use evals based on traefik/whoami to validate the proxy.

### Q18: Duplicate Detection - IP Normalization
For **duplicate detection** - should we normalize IPs? (e.g., treat `192.168.1.1:8080` and `192.168.001.001:8080` as duplicates)
- **Answer**: Yes, we should normalize IPs to remove leading zeros. and ports to remove leading zeros.

### Q19: Proxy Expiration Policy
How should we handle **proxy expiration**?
- A) Remove proxies not seen from any source in X days (what value for X?)
- B) Remove proxies with 0% success rate for X days
- C) Never auto-remove, only manual cleanup
- D) Combination of above
- **Answer**: C) Never auto-remove, only manual cleanup. But put them as BANNED state. with proper reason and timestamp.

### Q20: Manual Proxy Addition
Should we support **manual proxy addition** via the Admin API (in addition to scraped proxies)?
- **Answer**: Yes, we should support manual proxy addition via the Admin API (in addition to scraped proxies). Allow to add multiple proxies at once! support CSV upload and check parsing result on the UI clientside before submitting proxies.

### Q21: Source Priority for Duplicates
When the same proxy appears in **multiple sources**, should we:
- A) Keep the first occurrence
- B) Keep the most recent occurrence
- C) Track all sources but use the highest-rated source's metadata
- **Answer**: A) Keep the first occurrence. when importing duplicates just ignore it as a noop KISS

### Q22: Proxy Freshness Score
Should we add a **freshness score** that decays over time since a proxy was last seen in a scrape?
- **Answer**: No, but store last scrape and first scrape timestamp. When duplicate is detected update the last scrape timestamp to the current time. 

---

## specs/proxy_selector.md

### Q23: Configurable Weights at Runtime
Should the **weight formula coefficients** (currently 0.4/0.4/0.2) be configurable via the Admin API at runtime?
- **Answer**: No, we should just use the default weights and let the user configure them in the config file.

### Q24: Geo-Targeting Support
Should we support **geo-targeting**? (e.g., prefer proxies from specific countries for certain target domains)
- **Answer**: No, we should just use the default weights and let the user configure them in the config file.

### Q25: Recent Usage Time Window
For **`RecentUsageCount`** - what time window should we use?
- A) Rolling 1 hour
- B) Rolling 24 hours
- C) Since application startup
- D) Configurable
- **Answer**: B) Rolling 24 hours 

### Q26: Sticky Sessions
Should we support a **"sticky" option** - prefer the same proxy for multiple requests to the same domain (for session consistency)?
- **Answer**: No, we should just use the default weights and let the user configure them in the config file.
Enrich the HTTP response with: X-SP-Proxy-Address header to show the selected proxy address. X-SP-Attemps header to show the number of attempts made to the target. Allow the user to provide explicit instructions while requesting via headers as well: X-SP-Proxy-Address to override the proxy selection, X-SP-Attemps to override the number of attempts. X-SP-Prefered-Proxy-Address can be a comma separated list of proxies to try in order, after these continue with regular proxy selection from the pool. All X-SP-* headers should NOT be forwarded to the target.

---

## specs/admin_api.md

### Q27: Bulk Operations
Should the API support **bulk operations**? Examples:
- Delete multiple proxies at once
- Enable/disable multiple proxies
- Bulk test proxies
- **Answer**:  No, keep it simple

### Q28: Proxy Address URL Encoding
For **proxy address in URL paths** (e.g., `/api/proxies/192.168.1.1:8080`), how should we handle the colon?
- A) URL encode the address
- B) Use base64 encoding
- C) Use a different identifier (e.g., hash or database ID)
- **Answer**: use base64 encoding for the proxy address in the URL path for both IPs and domains as well

### Q29: Statistics Retention
Should statistics have **retention limits**? (e.g., only keep last 30 days of detailed data, aggregate older data)
- **Answer**: Stats are kept forever on Sqlite DB. Requests are stored on CSV files on disk-- and kept forever as well.

### Q30: Database Export Endpoint
Should we add an **export endpoint** for full database backup? (`GET /api/export`)
- **Answer**:  nope. we can just copy the sqlite db file and the csv files on disk. But add an option to export the proxy list to a CSV file with (and without) the stats.

### Q31: Webhook Support
Should we add **webhook support** for external integrations? (e.g., notify external systems when circuit breaker opens, proxy pool critically low, etc.)
- **Answer**:  nope. 

---

## specs/admin_ui.md

### Q32: Charting Library
Which **charting library** should we use?
- A) Chart.js
- B) ApexCharts
- C) Whatever is included in Blazor Bootstrap/Radzen
- D) No preference
- **Answer**: D) No preference

### Q33: Logs Page Content
Should the **Logs page** show:
- A) Application logs (errors, warnings, info)
- B) Proxy request logs (each request through the proxy)
- C) Both with separate tabs
- **Answer**: C) Both with separate tabs

### Q34: Dark Mode
Do you want **dark mode** support?
- **Answer**: No, keep it simple

### Q35: Danger Zone Section
Should we add a **"Danger Zone"** section with destructive actions? (clear all proxies, reset database, reset all statistics)
- **Answer**: Just reset all statistics, and UNBAN all proxies. I dONT WANT TO REMOVE PROXYS EVER

---

## Missing Specs

### Q36: Testing Strategy Spec
Should we create a dedicated **`specs/testing.md`** to define:
- Unit testing approach
- Integration testing setup
- E2E testing with mock proxies
- Performance testing methodology
- **Answer**: If you find the need create a testing.md file. Yet, prefer to keep the testing strategy close to the spec (e.g. tests for eval_proxy should be in the eval_proxy.md spec)

### Q37: Deployment Spec
Should we create a dedicated **`specs/deployment.md`** to define:
- Docker configuration details
- Environment variables
- Health check configuration
- Logging configuration
- **Answer**: Sure, logging use serilog and JSON structured output

---

## Architecture Questions

### Q38: Request Logging Granularity
For each proxied request, how much should we log/store?
- A) Minimal (timestamp, proxy used, success/fail, latency)
- B) Medium (above + target domain, response status code)
- C) Full (above + request headers, response headers, error details)
- D) Configurable
- **Answer**: C) Full on the CSV files. Keep last 100 requests on memory and expose them via Admin API and UI. For these last requests include body as well -- cap the body to 1MB, keep first 1MB and truncate the rest.

### Q39: Proxy Protocol Support
Beyond HTTP/HTTPS proxies, should we support:
- SOCKS4 proxies
- SOCKS5 proxies
- Both
- HTTP/HTTPS only for now
- **Answer**: Both

### Q40: Graceful Shutdown
During application shutdown, should we:
- A) Immediately cancel all in-flight requests
- B) Wait for in-flight requests to complete (with timeout)
- C) Configurable behavior
- **Answer**: B) Wait for in-flight requests, but stop accepting new ones

---

## Suggestions to Confirm

### S1: Thread-Safe Random
I'll update the proxy selector to use `Random.Shared` instead of `new Random()` for thread safety. **OK?**
- **Answer**: Proxy Selector should be thread-safe. it is used by multiple threads and shared across the application.

### S2: Remove All Hot-Reload References
I'll remove all hot-reload mentions from specs since we agreed on restart-based config changes. **OK?**
- **Answer**: YES

### S3: Fix README Outdated Values
I'll fix the README to show `MaxAttempts: 5` and remove TypeScript/ESLint references. **OK?**
- **Answer**: YES

### S4: Add proxy_selector.md to README
I'll add the missing `specs/proxy_selector.md` reference to the README spec list. **OK?**
- **Answer**: YES

---

*Total: 40 questions + 4 suggestions to confirm*
