# API Pagination and Filtering

## Summary

Techniques for efficiently returning large datasets through APIs by breaking them into manageable chunks and allowing clients to request specific subsets. Essential for performance, usability, and preventing resource exhaustion in APIs that return collections.

## Key Concepts

- **Offset pagination**: Simple page-based navigation
- **Cursor pagination**: Stable pagination using opaque cursors
- **Keyset pagination**: Using unique keys for consistent results
- **Page size limits**: Preventing resource exhaustion
- **Filtering syntax**: Query parameters for field filtering
- **Sorting**: Multi-field sorting with direction
- **Field selection**: Sparse fieldsets to reduce payload

## Keywords

pagination, cursor pagination, offset pagination, keyset pagination, page tokens, cursors, limit offset, page size, filtering, query parameters, sorting, field selection, sparse fieldsets, GraphQL, OData, REST pagination, infinite scroll, load more, total count, has_more, next_page, previous_page, stable pagination, pagination consistency, deep pagination, elasticsearch scroll, seek method