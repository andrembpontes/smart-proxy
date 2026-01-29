# Smart Proxy Specification Questions - Round 2

Follow-up questions based on your answers to QUESTIONS.md.

---

## Proxy State Machine (from Q6, Q7)

### Q2.1: BLOCKED → ACTIVE Transition
You defined: `EVAL=WRONG → STATE=BLOCKED`. How does a BLOCKED proxy become ACTIVE again?
- A) After 1 successful evaluation, immediately set to ACTIVE
- B) After N consecutive successful evaluations (how many?)
- C) Manual intervention only
- D) Time-based (e.g., try again after X minutes)
- **Answer**: A) after 1 successful evaluation, immediately set to ACTIVE

### Q2.2: BLOCKED Evaluation Frequency
Should BLOCKED proxies be evaluated at a **different frequency** than ACTIVE proxies? (e.g., ACTIVE every 5 min, BLOCKED every 15 min)
- **Answer**: YES, every 5m for ACTIVE, every 15m for BLOCKED. I'm planning to have thousands/millions of proxies. it is NOT feasible to evaluate all of them every 5m. Use a timestamp lastEvaluatedAt to determine if a proxy should be evaluated or not, and handle them as a queue, evaluating proxies in order of lastEvaluatedAt. The BLOCKED should have a BLOCKED_UNTIL and BLOCKED_REASON by default set to 15m and "Unknown" respectively. after those 15m it moves from BLOCKED to ACTIVE. try to do 10 evaluations per second.

persistent states:

ACTIVE_STATE:
ACTIVE: not good to be used. good for testing.
BLOCKED: not good to be used, move to ACTIVE after BLOCKED_UNTIL, don't retest while blocked
BANNED: not good to be used, never test these

EVAL_STATE:
TAMPERED: good to be used, but content might be modified
WRONG: not good to be used. move to BLOCKED for 15m
PERFECT: good to be used

runtime states (computed in runtime, kept in-memory, not stored at DB)
READY: ACTIVE and EVAL=PERFECT|TAMPERED
WAITING_TEST: ACTIVE and EVAL=?? (not tested yet)
DISABLED: BLOCKED|BANNED



### Q2.3: BANNED Proxies - Evaluation
Should BANNED proxies **still be evaluated** periodically, or completely ignored until manually unbanned?
- **Answer**: Not while BANNED, only when unbaned.

---

## CSV Request Logging (from Q5, Q10)

### Q2.4: CSV Columns - by-proxy
What columns should be in `requests/by-proxy/*.csv`? Example:
```
timestamp,proxy_address,target_url,status_code,latency_ms,success,error_message,request_headers,response_headers
```
- **Answer**: + target_domain_group (computed from target_url and domains regex list)

### Q2.5: CSV Columns - by-domain
What columns should be in `requests/by-domain/*.csv`? Is it the same as by-proxy, or aggregated differently?
- **Answer**: actually it does NOT make sense to have a by-domain CSV file and a by-proxy file these are record of requests, not stats. lets use single requests/*.csv hourly filed named with timestamp and store stats in SQLite, just counters and metrics, computed from requests/*.csv files.

### Q2.6: CSV File Rotation
You said hourly CSV files. Should we also support:
- A) File size limit (e.g., rotate at 100MB regardless of time)
- B) Daily rollup files for archival
- C) Just hourly is fine
- **Answer**: A) File size limit (e.g., rotate at 100MB regardless of time) use a random suffix to avoid overwriting files and simplify rotation e.g. requests/2024-01-28T10:00:00Z-requests.{6 random lowercase alfanumerical chars}.csv

### Q2.7: CSV Write Strategy
For high-volume scenarios, should we:
- A) Buffer in memory and flush every N seconds (risk of data loss on crash)
- B) Write immediately with async I/O (more disk I/O)
- C) Configurable flush interval
- **Answer**: A) Buffer in memory and flush every N seconds (risk of data loss on crash) - every 60s or when buffer size reaches 100MB. keep stats of current file size to rotate files when they reach 100MB.

---

## Circuit Breaker (from Q13)

### Q2.8: OPEN → CLOSED Transition
You said no HALF_OPEN state. How does the circuit breaker transition from OPEN back to CLOSED?
- A) Timer-based: After X seconds, automatically reset to CLOSED
- B) Manual intervention only
- C) After successful evaluation of the proxy
- **Answer**: A) Timer-based: After X seconds, automatically reset to CLOSED - X=15m

### Q2.9: Circuit Breaker Scope
Is the circuit breaker per-proxy, per-domain, or per-proxy-domain combination?
- **Answer**: we have 2 circuit breakers, one per proxy and one per domain

---

## Adaptive Rate Limiting (from Q15)

### Q2.10: 429 Response Handling
When we receive a 429 from a target domain, how should we adapt?
- A) Reduce rate limit by X% (what percentage?)
- B) Pause requests to that domain for X seconds (how long?)
- C) Exponential backoff
- D) Respect `Retry-After` header if present
- **Answer**: D) Respect `Retry-After` header if present , otherwise pause requests to that domain for 5m. reduce rate limit by 20%

### Q2.11: Rate Recovery
After reducing rate due to 429s, how do we recover to normal rate?
- A) Gradually increase over time
- B) Reset after X minutes with no 429s
- C) Manual reset only
- **Answer**: C) Manual reset only

---

## X-SP-* Headers (from Q26)

### Q2.12: Header Naming Typo
You wrote `X-SP-Attemps` - should this be `X-SP-Attempts` (with 't')?
- **Answer**: YES

### Q2.13: X-SP-Proxy-Address Override Behavior
When client provides `X-SP-Proxy-Address` to override proxy selection:
- A) Use ONLY that proxy, fail if it's unavailable/blocked
- B) Try that proxy first, fallback to normal selection if it fails
- C) Validate the proxy exists before using
- **Answer**: A) Use ONLY that proxy. ignore proxy state and circuit breaker. just use the proxy provided by the client.

### Q2.14: X-SP-Attempts Override
When client provides `X-SP-Attempts` to override retry count:
- A) Allow any value (1-100?)
- B) Cap at configured maximum (e.g., max 10)
- C) Only allow reducing attempts, not increasing
- **Answer**: B) max 10

---

## In-Memory Request Buffer (from Q38)

### Q2.15: Last 100 Requests Scope
"Last 100 requests" - is this:
- A) Total across all proxies/domains
- B) Per proxy (100 per proxy)
- C) Per domain (100 per domain)
- **Answer**: A) total. using a circular buffer of size 100 might be a good approach

### Q2.16: Body Storage - Request vs Response
You said include body capped at 1MB. Should we store:
- A) Request body only
- B) Response body only
- C) Both request and response body (2MB total max)
- **Answer**: C) Both request and response body (2MB total max)

---

## SOCKS Proxy Support (from Q39)

### Q2.17: SOCKS Proxy Evaluation
For SOCKS4/SOCKS5 proxies, how should evaluation work?
- A) Use the same HTTPS/whoami test (establish SOCKS tunnel, then HTTPS)
- B) Different test for SOCKS (simple TCP connect test)
- C) Both tests (TCP connect + HTTPS through tunnel)
- **Answer**: A)

### Q2.18: Proxy Type Storage
Should proxy type (HTTP/HTTPS/SOCKS4/SOCKS5) be:
- A) Auto-detected during evaluation
- B) Specified during import/creation
- C) Both (user can specify, or auto-detect if not specified)
- **Answer**: C) if possible but prefer B) specified during import/creation. use the {proto}://{host}:{port} format to store the proxy type (e.g. socks5://10.30.2.1:80)

---

## Manual Proxy CSV Upload (from Q20)

### Q2.19: CSV Import Format
What columns are required/optional for manual proxy CSV upload?
Example minimal: `address` (e.g., `192.168.1.1:8080`)
Example full: `address,type,country,source_name`
- **Answer**: address in {proto}://{host}:{port} format (e.g. socks5://10.30.2.1:80), country as ISO 3166-1 alpha-2 code (e.g. US) as optional, source_name is NOT provided by the user but is set to "CSV"

### Q2.20: Import Conflict Handling
If an imported proxy already exists:
- A) Skip silently (your answer from Q21)
- B) Update metadata if provided (e.g., update country)
- C) Show warning in UI but still skip
- **Answer**: A) Skip silently

---

## Domain Grouping for Rate Limiting (from Q12)

### Q2.21: Domain Regex Configuration Location
Where should domain grouping regex patterns be configured?
- A) appsettings.json only
- B) Admin API/UI (stored in SQLite)
- C) Both (appsettings.json as default, overridable via API)
- **Answer**: B) Admin API/UI (stored in SQLite)

### Q2.22: Domain Group Example
Just to confirm understanding - for a regex like `.*\.google\.com$`:
- `maps.google.com` → grouped as `google.com`
- `api.maps.google.com` → grouped as `google.com`
- `google.com` → grouped as `google.com`
Is this correct?
- **Answer**: Lets make this simpler. just group all subdomains of provided domain list. e.g.

- google.com -> maps.google.com, api.maps.google.com, google.com
- sub.domain.pt -> sub.domain.pt, sub2.sub.domain.pt, (domain.pt does NOT match)
- domain.pt -> domain.pt

this way we can simply provide a list of domains to be grouped under the same domain. e.g.:

- google.com
- domain.pt
- sub.domain.es

instead of regex patters, and during runtime we can simply eval if complete match OR "." + suffix matches. prefer to match with more specific suffixes first (ordering by length of suffix should do the trick)



---

## Graceful Shutdown (from Q40)

### Q2.23: Shutdown Timeout
When waiting for in-flight requests, what's the maximum wait time before force-killing?
- A) 30 seconds
- B) 2 minutes (matching the retry grace period)
- C) Configurable
- **Answer**: A) 30 seconds

---

## Proxy Export (from Q30)

### Q2.24: Export Format
You want proxy list export with/without stats. What format?
- A) CSV with configurable columns
- B) JSON
- C) Both options
- **Answer**: A) CSV with configurable columns

### Q2.25: Export Stats Columns
When exporting with stats, which stats to include?
Example: `address,type,state,eval,success_rate,avg_latency_ms,total_requests,last_seen`
- **Answer**:  those look good, add also "first_seen" and "last_eval" and "error_count"

---

## Logs Page (from Q33)

### Q2.26: Application Logs Source
For application logs tab, should we:
- A) Read from Serilog file sink
- B) Keep last N log entries in memory ring buffer
- C) Both (file for history, memory for real-time)
- **Answer**: No need to show application logs in the UI, just show them in the console. I can use grafana to visualize them if I want. present just the requests with their status and latency in the UI and proxies used, and attemps made.

### Q2.27: Application Logs Retention in UI
How many application log entries to show in UI?
- A) Last 100
- B) Last 500
- C) Last 1000
- D) Configurable
- **Answer**: No application logs are presented in the UI

---

*Total: 27 follow-up questions*
