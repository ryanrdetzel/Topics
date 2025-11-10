# Database Anomalies

## Summary

Undesirable phenomena that can occur when multiple transactions execute concurrently without proper isolation. Understanding these anomalies is crucial for choosing appropriate isolation levels and designing correct concurrent systems. Common anomalies include dirty reads, lost updates, write skew, and phantom reads.

## Key Concepts

- **Dirty read**: Reading uncommitted changes from another transaction
- **Lost update**: Concurrent updates where one overwrites the other
- **Non-repeatable read**: Same query returns different results
- **Phantom read**: New rows appear between queries
- **Write skew**: Transactions make decisions based on outdated reads
- **Read skew**: Inconsistent view of related data
- **Serialization anomaly**: Result differs from serial execution

## Keywords

database anomalies, dirty read, lost update, write skew, read skew, phantom read, non-repeatable read, serialization anomaly, isolation levels, ACID properties, transaction isolation, concurrent transactions, race conditions, optimistic locking, pessimistic locking, MVCC, multi-version concurrency control, snapshot isolation, serializability, conflict serializability, read committed, read uncommitted, repeatable read, serializable