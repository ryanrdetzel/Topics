# Latency, Throughput, and Availability

## Summary

Core system design metrics that define the performance and reliability of distributed systems. Latency measures the time taken for a single operation, throughput measures the rate of operations, and availability measures the percentage of time a system is operational. Understanding the relationships and trade-offs between these metrics is fundamental to designing scalable systems.

## Key Concepts

- **Latency**: Response time for a single request (measured in milliseconds/seconds)
- **Throughput**: Number of operations per unit time (requests/second, transactions/second)
- **Availability**: Percentage of uptime (99.9% = three nines, 99.99% = four nines)
- **SLOs (Service Level Objectives)**: Internal performance targets
- **SLIs (Service Level Indicators)**: Metrics that measure SLOs
- **Percentiles**: P50 (median), P95, P99 for understanding distribution
- **Latency budgets**: Allocating time across service components

## Keywords

latency, throughput, availability, response time, requests per second, RPS, TPS, uptime, downtime, SLA, SLO, SLI, percentiles, P50, P95, P99, tail latency, latency budget, performance metrics, system reliability, high availability, fault tolerance, mean time to recovery, MTTR, mean time between failures, MTBF, error budget, service degradation, graceful degradation