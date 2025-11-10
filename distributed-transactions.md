# Distributed Transactions

## Summary

Techniques for maintaining consistency across multiple services or databases in distributed systems. Traditional ACID transactions don't scale across network boundaries, requiring alternative approaches like two-phase commit (2PC), saga patterns, and event sourcing to achieve transactional semantics in distributed environments.

## Key Concepts

- **Two-Phase Commit (2PC)**: Coordinator-based atomic commit protocol
- **Three-Phase Commit (3PC)**: Non-blocking variant of 2PC
- **Saga pattern**: Long-running transactions as series of local transactions
- **Compensating transactions**: Undo operations for saga rollback
- **Event sourcing**: State changes as immutable event stream
- **Outbox pattern**: Reliable event publishing with transactions
- **XA transactions**: Standard for distributed transaction processing

## Keywords

distributed transactions, two-phase commit, 2PC, three-phase commit, 3PC, saga pattern, orchestration saga, choreography saga, compensating transactions, event sourcing, CQRS, outbox pattern, transactional outbox, dual writes, XA transactions, distributed consensus, atomic commit, coordinator, participant, voting phase, commit phase, blocking protocol, transaction log, write-ahead log, WAL, exactly-once delivery