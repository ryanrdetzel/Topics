# PostgreSQL Replication and High Availability

## Summary

Strategies for achieving high availability and disaster recovery in PostgreSQL through replication. Understanding streaming replication, logical replication, and failover mechanisms to build resilient database architectures that meet availability SLOs.

## Key Concepts

- **Streaming replication**: Physical byte-level replication
- **Logical replication**: Table-level selective replication
- **Synchronous vs asynchronous**: Durability vs performance trade-offs
- **Replication slots**: Preventing WAL removal
- **Hot standby**: Read-only replica queries
- **Failover mechanisms**: Automatic and manual promotion
- **Point-in-time recovery (PITR)**: Restoring to specific time

## Keywords

replication, streaming replication, logical replication, WAL shipping, write-ahead log, primary, replica, standby, hot standby, warm standby, synchronous replication, asynchronous replication, replication slots, wal_keep_segments, max_wal_size, archive_command, restore_command, recovery.conf, standby.signal, pg_basebackup, pg_rewind, failover, switchover, promotion, high availability, HA, PITR, point-in-time recovery, backup, disaster recovery