# GraphQL Design

## Summary

Query language and runtime for APIs that allows clients to request exactly what data they need. GraphQL provides a complete description of API data, enables powerful developer tools, and solves common REST API problems like over-fetching and under-fetching.

## Key Concepts

- **Schema definition**: Types, queries, mutations, subscriptions
- **Resolvers**: Functions that fetch data for fields
- **N+1 problem**: DataLoader pattern for batching
- **Query complexity**: Preventing expensive queries
- **Subscriptions**: Real-time updates via WebSockets
- **Federation**: Composing multiple GraphQL services
- **Caching strategies**: Field-level vs query-level caching

## Keywords

GraphQL, schema, SDL, schema definition language, types, queries, mutations, subscriptions, resolvers, DataLoader, N+1 problem, batching, query complexity, query depth, rate limiting, introspection, GraphQL federation, Apollo, Relay, schema stitching, directives, fragments, variables, aliases, unions, interfaces, enums, input types, scalar types, custom scalars, GraphQL caching, persisted queries