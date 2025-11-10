# PostgreSQL Partitioning

## Summary

Strategies for dividing large tables into smaller, more manageable pieces while maintaining a single logical table interface. Partitioning improves query performance, maintenance operations, and data lifecycle management for large datasets.

## Key Concepts

- **Range partitioning**: Dividing by value ranges (dates, numbers)
- **List partitioning**: Dividing by specific values
- **Hash partitioning**: Even distribution across partitions
- **Partition pruning**: Eliminating partitions from queries
- **Constraint exclusion**: Legacy partition elimination
- **Local vs global indexes**: Index strategies for partitions
- **Partition maintenance**: Adding, dropping, detaching partitions

## Keywords

table partitioning, declarative partitioning, range partition, list partition, hash partition, partition key, partition bounds, partition pruning, constraint exclusion, partition-wise join, partition-wise aggregate, local indexes, global indexes, default partition, partition maintenance, ATTACH PARTITION, DETACH PARTITION, partition triggers, inheritance partitioning, pg_partman, time-series data, data archival, partition constraints