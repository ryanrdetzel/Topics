# PostgreSQL Indexes

## Summary

Advanced indexing strategies in PostgreSQL for optimizing query performance. Understanding different index types, when to use each, and how to design indexes that support your query patterns while minimizing maintenance overhead. Critical for database performance at scale.

## Key Concepts

- **B-tree indexes**: Default, sorted data, range queries
- **GIN indexes**: Generalized Inverted Index for arrays, JSONB, full-text
- **GiST indexes**: Generalized Search Tree for geometric data
- **BRIN indexes**: Block Range Index for large sorted tables
- **Partial indexes**: Indexing subset of rows
- **Covering indexes**: INCLUDE clause for index-only scans
- **Expression indexes**: Indexing computed values

## Keywords

PostgreSQL indexes, B-tree, GIN, GiST, BRIN, Hash index, partial index, covering index, expression index, functional index, multicolumn index, composite index, index selectivity, index scan, bitmap scan, index-only scan, INCLUDE, WHERE clause, CREATE INDEX CONCURRENTLY, REINDEX, index bloat, index maintenance, pg_stat_user_indexes, EXPLAIN ANALYZE, query planner, cost estimation, index statistics