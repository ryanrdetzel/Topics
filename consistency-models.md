# Consistency Models

## Summary

Different guarantees about how data appears to concurrent operations in distributed systems. From strongest to weakest: linearizability, sequential consistency, causal consistency, and eventual consistency. Understanding these models helps choose appropriate databases and design systems with clear consistency guarantees.

## Key Concepts

- **Strong consistency/Linearizability**: Operations appear instantaneous and ordered
- **Sequential consistency**: Operations appear in program order
- **Causal consistency**: Causally related operations ordered correctly
- **Read-your-writes**: Users see their own writes immediately
- **Monotonic reads**: Never see older values after seeing newer ones
- **Bounded staleness**: Maximum lag between write and read
- **Eventual consistency**: All nodes converge eventually

## Keywords

consistency models, linearizability, sequential consistency, causal consistency, eventual consistency, strong consistency, weak consistency, read-your-writes, monotonic reads, monotonic writes, bounded staleness, session consistency, processor consistency, PRAM consistency, release consistency, entry consistency, vector clocks, Lamport timestamps, happens-before, causality, convergence, replica consistency, quorum reads, quorum writes