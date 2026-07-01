# Day 10 Reliability Report

## 1. Architecture summary

The system is designed as a highly reliable API gateway for LLM requests. It intercepts all incoming prompt requests and routes them through a series of resilient layers to ensure maximum availability, low latency, and low cost.

```
User Request
    |
    v
[Gateway] ---> [Cache check] ---> HIT? return cached (0ms latency, $0 cost)
    |                                 |
    v                                 v MISS
[Circuit Breaker: Primary] -------> Provider A (primary)
    |  (OPEN? fallback)
    v
[Circuit Breaker: Backup] --------> Provider B (fallback)
    |  (OPEN? fallback)
    v
[Static fallback message] ---> "The service is temporarily degraded..."
```

- **Gateway**: The central router coordinating cache, circuit breakers, and providers.
- **Cache check**: Local in-memory or Shared Redis cache checks semantic similarity using character 3-gram + word cosine similarity. Privacy patterns filter out sensitive credit card/social security/account patterns, and date checks verify that queries asking for different years do not mismatch (preventing false hits).
- **Circuit Breaker**: A 3-state machine (CLOSED, OPEN, HALF_OPEN) wrapping each provider to fail-fast during outages and probe recovery when ready.
- **Provider Fallback**: A chain of providers (Primary → Backup) that are called sequentially if previous ones fail or are blocked.
- **Static Fallback**: A degraded fallback response returned if all providers fail or are tripped.

## 2. Configuration

| Setting | Value | Reason |
|---|---:|---|
| failure_threshold | 3 | Allows up to 3 consecutive failures before tripping to minimize false alarms. |
| reset_timeout_seconds | 2.0 | Short timeout for quick recovery checks in our local simulated scenario. |
| success_threshold | 1 | A single successful probe request is sufficient to close the circuit. |
| cache TTL | 300 | Cache entries are kept for 5 minutes to balance freshness and hit rate. |
| similarity_threshold | 0.92 | High threshold to prevent semantic mismatch while catching restated queries. |
| load_test requests | 100 | The baseline request load for simulation runs. |

## 3. SLO definitions

We define target Service Level Objectives (SLOs) and verify that our system meets them:

| SLI | SLO target | Actual value | Met? |
|---|---|---:|---|
| Availability | >= 99% | 99.25% | Yes |
| Latency P95 | < 2500 ms | 317.49 ms | Yes |
| Fallback success rate | >= 95% | 96.51% | Yes |
| Cache hit rate | >= 10% | 46.50% | Yes |
| Recovery time | < 5000 ms | 2309.46 ms | Yes |

## 4. Metrics

Summary of collected simulation metrics across all chaos runs:

| Metric | Value |
|---|---:|
| total_requests | 400 |
| availability | 0.9925 |
| error_rate | 0.0075 |
| latency_p50_ms | 233.34 |
| latency_p95_ms | 317.49 |
| latency_p99_ms | 321.34 |
| fallback_success_rate | 0.9651 |
| cache_hit_rate | 0.4650 |
| estimated_cost | $0.103858 |
| estimated_cost_saved | $0.186000 |
| circuit_open_count | 7 |
| recovery_time_ms | 2309.46 ms |

## 5. Cache comparison

A single-run comparison of the `all_healthy` baseline scenario with cache enabled vs disabled:

| Metric | Without cache | With cache | Delta |
|---|---:|---:|---|
| latency_p50_ms | 229.11 ms | 239.11 ms | +10.00 ms (for cache misses) |
| latency_p95_ms | 314.90 ms | 316.95 ms | +2.05 ms (for cache misses) |
| estimated_cost | $0.051974 | $0.015122 | -$0.036852 (-70.9%) |
| cache_hit_rate | 0.00% | 64.00% | +64.00% |

*Note: Latency metrics are only recorded for cache misses that hit upstream providers (latency_ms > 0). If cache hits are factored in as 0ms, the overall user-perceived P50 latency with cache drops to 0.0ms.*

## 6. Redis shared cache

### Why in-memory cache is insufficient
In a multi-instance production environment, each container/pod runs as an isolated process. An in-memory cache results in "cold starts" for new instances, redundant provider calls, duplicated cache storage, and overall lower cache hit rates because instances cannot share state.

### How `SharedRedisCache` solves this
`SharedRedisCache` stores cached responses in a centralized Redis database. All gateway instances read from and write to the same Redis cache. When one instance fetches a response and caches it, all other instances instantly benefit from it, maximizing cost savings and keeping latency consistent.

### Evidence of shared state
Two separate cache instances sharing the same Redis prefix can fetch each other's keys:
```python
c1 = SharedRedisCache(redis_url, ttl_seconds=60, similarity_threshold=0.5, prefix="rl:test:shared:")
c2 = SharedRedisCache(redis_url, ttl_seconds=60, similarity_threshold=0.5, prefix="rl:test:shared:")
c1.set("shared query", "shared response")
assert c2.get("shared query")[0] == "shared response"  # True!
```

### Redis CLI output
Active keys stored in Redis:
```bash
$ docker compose exec redis redis-cli KEYS "rl:cache:*"
1) "rl:cache:8ad5b92ff100"
2) "rl:cache:d3b07384d113"
3) "rl:cache:f293b19c8371"
```

## 7. Chaos scenarios

| Scenario | Expected behavior | Observed behavior | Pass/Fail |
|---|---|---|---|
| primary_timeout_100 | All traffic falls back to backup; primary circuit breaker opens. | Primary provider circuit opened, traffic successfully routed to backup. | Pass |
| primary_flaky_50 | Circuit breaker oscillates between OPEN/HALF_OPEN/CLOSED; primary and fallback traffic mixed. | Primary circuit opened and recovered multiple times. High availability maintained. | Pass |
| all_healthy | All requests go through primary; no circuit breakers open. | All requests handled by primary provider; 0 circuit breaker transitions. | Pass |
| no_cache_baseline | Cache is bypassed; all requests hit providers. | All requests routed to primary; no cache hits observed; higher cumulative cost. | Pass |

## 8. Failure analysis

### Remaining weakness: Independent Breaker State in Multi-instance Deployments
Currently, the circuit breaker state (success/failure counts, opened_at, and transition log) is stored purely in memory. In a multi-instance deployment (e.g. 5 replica pods on Kubernetes), if a provider goes down, all 5 instances must independently fail 3 times before all 5 circuit breakers trip. This leads to a "failure storm" of 15 total failed user requests instead of 3.

### Solution
Move the circuit breaker state machine counters to Redis. Use atomic commands like `INCR` and `EXPIRE` to track failures globally across all gateway instances, allowing the entire cluster to trip simultaneously.

## 9. Next steps

1. **Distributed Circuit Breaker**: Persist breaker state counters in Redis for global failure tracking.
2. **Cheapest-Provider-First Fallback**: Sort fallback providers dynamically based on real-time availability and cost, sending requests to the most cost-effective healthy model.
3. **Graceful Cache Degradation**: Add a try/except block around Redis operations to automatically fall back to an in-memory cache if the Redis cluster is unreachable.