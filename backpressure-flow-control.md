# Backpressure and Flow Control

## Summary

Mechanisms for preventing system overload by controlling the rate of work admission and propagating capacity signals upstream. Essential for maintaining stability when downstream services are overwhelmed, preventing cascading failures, and ensuring graceful degradation under load.

## Key Concepts

- **Backpressure**: Signaling upstream to slow down
- **Admission control**: Rejecting requests at entry point
- **Queue limits**: Bounded queues to prevent unbounded growth
- **Load shedding**: Dropping low-priority work
- **Token bucket**: Rate limiting algorithm with burst capacity
- **Leaky bucket**: Smooth rate limiting without bursts
- **Concurrency limits**: Bounding parallel operations

## Keywords

backpressure, flow control, admission control, load shedding, queue limits, bounded queues, rate limiting, token bucket, leaky bucket, sliding window, concurrency limits, semaphores, thread pool saturation, reactive streams, TCP flow control, congestion control, overload protection, graceful degradation, priority queues, work stealing, adaptive concurrency, Little's Law, queue theory, saturation, throttling