# Rate Limiting and Circuit Breakers

## Summary

Resilience patterns that protect services from overload and cascading failures. Rate limiting controls request flow to prevent resource exhaustion, while circuit breakers provide fast-fail mechanisms when downstream services are unhealthy, allowing systems to recover gracefully from failures.

## Key Concepts

- **Rate limiting algorithms**: Fixed window, sliding window, token bucket
- **Circuit breaker states**: Closed, Open, Half-Open
- **Failure threshold**: Triggers circuit opening
- **Half-open probes**: Testing service recovery
- **Timeout budgets**: Maximum wait times from SLOs
- **Bulkheads**: Isolating resources to prevent total failure
- **Fallback strategies**: Alternative responses when circuit opens

## Keywords

rate limiting, circuit breaker, resilience patterns, fixed window, sliding window, sliding log, token bucket, leaky bucket, distributed rate limiting, per-user limits, per-tenant limits, API throttling, circuit states, failure threshold, success threshold, half-open state, timeout, bulkhead pattern, fallback, graceful degradation, fail fast, retry storms, cascading failures, back pressure, overload protection, hystrix, resilience4j