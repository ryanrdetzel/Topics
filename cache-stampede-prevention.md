# Cache Stampede Prevention

## Summary

Techniques to prevent the thundering herd problem where many concurrent requests attempt to regenerate the same expired cache entry simultaneously, causing database overload. Critical for maintaining system stability under high load when popular cache entries expire.

## Key Concepts

- **Cache stampede**: Multiple threads regenerating same cache entry
- **Request coalescing**: Single thread regenerates, others wait
- **Mutex/Lock-based approaches**: Distributed locks for cache generation
- **Probabilistic early expiration**: Randomly regenerate before TTL
- **Token bucket**: Rate limiting cache regeneration
- **Stale-while-revalidate (SWR)**: Serve stale data during regeneration
- **Negative caching**: Cache "not found" responses

## Keywords

cache stampede, thundering herd, request coalescing, distributed locks, mutex, semaphore, lock-based caching, probabilistic expiration, XFetch algorithm, token bucket, rate limiting, stale-while-revalidate, SWR, stale-if-error, negative caching, cache miss storm, dog pile effect, cache regeneration, concurrent requests, database overload, cache coordination, leader election, jittered expiration, cache refresh, background refresh