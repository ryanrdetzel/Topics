# Service Mesh

## Summary

Infrastructure layer for managing service-to-service communication in microservices architectures. Service meshes provide traffic management, security, and observability without requiring changes to application code, essential for complex distributed systems.

## Key Concepts

- **Data plane**: Proxies handling actual traffic (Envoy)
- **Control plane**: Management and configuration
- **mTLS**: Automatic mutual TLS between services
- **Traffic management**: Load balancing, circuit breaking
- **Observability**: Automatic metrics and tracing
- **Policy enforcement**: Authorization and rate limiting
- **Sidecar pattern**: Proxy deployed with each service

## Keywords

service mesh, Istio, Linkerd, Consul Connect, AWS App Mesh, Envoy proxy, sidecar proxy, data plane, control plane, mTLS, mutual TLS, service discovery, load balancing, circuit breaking, retry logic, timeout, traffic shifting, canary deployment, blue-green deployment, A/B testing, observability, distributed tracing, service graph, traffic policies, authorization policies, rate limiting, ingress gateway, egress gateway, virtual services, destination rules