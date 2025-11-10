# Caching Strategies

## Summary

Techniques for storing frequently accessed data in faster storage layers to improve performance and reduce load on primary data stores. Effective caching requires choosing appropriate cache locations, invalidation strategies, and consistency guarantees while avoiding common pitfalls like cache stampedes and stale data.

## Key Concepts

- **Cache hierarchy**: Browser → CDN → Application → Database cache
- **Cache-aside (Lazy loading)**: Application manages cache explicitly
- **Write-through**: Write to cache and database simultaneously
- **Write-behind**: Write to cache first, database eventually
- **TTL (Time To Live)**: Automatic expiration after time period
- **Cache invalidation**: Removing or updating stale entries
- **Cache warming**: Pre-loading cache before traffic

## Keywords

caching, cache hierarchy, CDN, content delivery network, application cache, database cache, Redis, Memcached, cache-aside, lazy loading, write-through, write-behind, write-around, TTL, time to live, cache invalidation, cache eviction, LRU, LFU, FIFO, cache hit ratio, cache miss, cache warming, cache coherence, distributed cache, cache consistency, edge caching, browser cache, HTTP caching, cache headers, ETag, Cache-Control