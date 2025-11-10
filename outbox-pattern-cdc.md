# Outbox Pattern and Change Data Capture (CDC)

## Summary

Patterns for reliably publishing events as part of database transactions, solving the dual-write problem. The outbox pattern uses a database table to store events transactionally, while CDC captures database changes as events. Together they enable reliable event-driven architectures without distributed transactions.

## Key Concepts

- **Outbox pattern**: Events stored in database table atomically
- **Change Data Capture (CDC)**: Streaming database changes
- **Dual-write problem**: Inconsistency between database and message broker
- **Transactional outbox**: Atomic database update + event publish
- **Log-based CDC**: Reading database WAL/binlog
- **Debezium**: Popular open-source CDC platform
- **Event relay**: Service publishing outbox events

## Keywords

outbox pattern, transactional outbox, change data capture, CDC, dual write problem, atomic publish, event sourcing, Debezium, database replication log, WAL, write-ahead log, binlog, transaction log tailing, event relay, message relay, polling publisher, log-based CDC, trigger-based CDC, event-driven architecture, guaranteed delivery, at-least-once delivery, event ordering, event deduplication