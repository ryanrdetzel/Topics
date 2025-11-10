# Saga Pattern

## Summary

A pattern for managing distributed transactions across multiple services by breaking them into a series of local transactions with compensating actions for rollback. Sagas provide an alternative to distributed ACID transactions, trading strong consistency for eventual consistency with better availability and performance.

## Key Concepts

- **Orchestration saga**: Central coordinator manages workflow
- **Choreography saga**: Services coordinate via events
- **Compensating transactions**: Undo operations for rollback
- **Saga state machine**: Tracking transaction progress
- **Forward recovery**: Retry until success
- **Backward recovery**: Compensate and rollback
- **Pivot transaction**: Point of no return in saga

## Keywords

saga pattern, distributed transactions, orchestration, choreography, compensating transactions, saga orchestrator, event-driven saga, state machine, workflow engine, forward recovery, backward recovery, pivot transaction, saga execution coordinator, SEC, event choreography, command orchestration, eventual consistency, long-running transactions, microservices transactions, distributed workflows, compensation logic, idempotent operations, saga log