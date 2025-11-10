# Linearizability vs Serializability

## Summary

Two distinct correctness criteria for concurrent systems often confused with each other. Linearizability is a real-time guarantee about single operations appearing atomic and instantaneous. Serializability is about transaction isolation, ensuring concurrent transactions produce results equivalent to some serial execution. Systems can be linearizable without being serializable and vice versa.

## Key Concepts

- **Linearizability**: Single-operation, real-time ordering guarantee
- **Serializability**: Multi-operation transaction isolation guarantee
- **Strict serializability**: Both serializable and linearizable
- **Clock skew impact**: Affects linearizability in distributed systems
- **External consistency**: Transactions reflect real-time ordering
- **Snapshot isolation**: Common weaker alternative to serializability
- **Conflict equivalence**: Transactions have same conflicts as serial execution

## Keywords

linearizability, serializability, strict serializability, external consistency, atomic operations, transaction isolation, real-time ordering, clock skew, clock synchronization, NTP, TrueTime, Spanner, snapshot isolation, conflict serializability, view serializability, dependency graphs, precedence graphs, two-phase locking, 2PL, optimistic concurrency control, OCC, timestamp ordering, distributed transactions, consistency guarantees