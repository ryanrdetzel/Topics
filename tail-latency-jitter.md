# Tail Latency and Jitter

## Summary

Critical performance characteristics that affect user experience in distributed systems. Tail latency refers to the worst-case response times (P95, P99, P99.9), while jitter describes the variation in latency over time. Managing both is essential for consistent system performance, especially in microservices where the slowest service determines overall response time.

## Key Concepts

- **Tail latency**: High percentile response times (P95, P99, P99.9)
- **Jitter**: Variance in latency over time
- **Head-of-line blocking**: When slow requests block faster ones
- **Load skew**: Uneven distribution of work across servers
- **Fan-out patterns**: Parallel requests amplifying tail latency
- **Hedged requests**: Sending duplicate requests to reduce tail latency
- **Request deadlines**: Timeouts to prevent indefinite waiting

## Keywords

tail latency, P99, P95, P99.9, percentiles, jitter, variance, head-of-line blocking, HOL blocking, load skew, hot partition, fan-out, scatter-gather, hedged requests, backup requests, speculative execution, timeout, deadline, latency amplification, coordinated omission, latency spikes, outliers, long tail, performance consistency, service degradation, cascading latency, retry storms