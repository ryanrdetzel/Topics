# gRPC and Protocol Buffers

## Summary

High-performance, open-source RPC framework using Protocol Buffers for serialization. gRPC enables efficient communication between services with strongly-typed interfaces, streaming support, and built-in features like deadlines and cancellation. Ideal for internal microservices communication.

## Key Concepts

- **Protocol Buffers**: Binary serialization format
- **Service definition**: RPC methods in .proto files
- **Streaming**: Unary, server, client, and bidirectional streaming
- **Deadlines**: Timeout propagation across services
- **Interceptors**: Middleware for cross-cutting concerns
- **Load balancing**: Client-side and proxy-based options
- **Backward compatibility**: Field numbering and evolution rules

## Keywords

gRPC, Protocol Buffers, protobuf, RPC, remote procedure call, proto files, service definition, unary RPC, streaming RPC, server streaming, client streaming, bidirectional streaming, HTTP/2, binary protocol, code generation, protoc, deadlines, cancellation, metadata, interceptors, middleware, load balancing, service mesh, backward compatibility, forward compatibility, field numbers, proto3, gRPC-Web, gRPC gateway