# Django ORM Optimization

## Summary

Techniques for writing efficient database queries using Django's ORM, preventing common performance problems like N+1 queries. Understanding query execution, using select_related and prefetch_related effectively, and optimizing database access patterns for production workloads.

## Key Concepts

- **Query planning**: Understanding generated SQL
- **select_related**: Join-based eager loading for ForeignKey/OneToOne
- **prefetch_related**: Separate queries for ManyToMany/reverse FK
- **only() and defer()**: Limiting fields fetched
- **Indexes**: db_index, unique, and composite indexes
- **Query aggregation**: annotate(), aggregate()
- **Raw SQL**: When ORM isn't enough

## Keywords

Django ORM, QuerySet, select_related, prefetch_related, N+1 queries, eager loading, lazy loading, query optimization, database indexes, db_index, Meta indexes, explain, query planning, only, defer, values, values_list, annotate, aggregate, Count, Sum, Avg, F objects, Q objects, raw SQL, extra, RawSQL, database routing, connection pooling, persistent connections, query caching, cachalot