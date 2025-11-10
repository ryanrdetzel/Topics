# PostgreSQL JSONB

## Summary

PostgreSQL's binary JSON data type providing efficient storage and querying of semi-structured data. JSONB enables flexible schemas while maintaining ACID guarantees, making it ideal for hybrid relational-document database use cases.

## Key Concepts

- **JSONB vs JSON**: Binary storage vs text storage
- **Operators**: ->, ->>, @>, <@, ?, ?&, ?|
- **Path queries**: #>, #>>, jsonb_path_query
- **GIN indexes**: jsonb_ops vs jsonb_path_ops
- **Aggregation**: jsonb_agg, jsonb_object_agg
- **Updates**: jsonb_set, || concatenation
- **Performance**: Index strategies for JSONB queries

## Keywords

JSONB, JSON, binary JSON, document store, semi-structured data, JSONB operators, containment, existence, path operators, jsonb_path_query, SQL/JSON path, GIN index, jsonb_ops, jsonb_path_ops, jsonb_set, jsonb_insert, jsonb_strip_nulls, jsonb_agg, jsonb_object_agg, jsonb_array_elements, jsonb_each, hybrid schema, schema-less, NoSQL in PostgreSQL, document database