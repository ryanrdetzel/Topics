# Event-Driven Architecture

## Summary

Architectural pattern where services communicate through events rather than direct calls, enabling loose coupling and scalability. Events represent state changes or significant occurrences, allowing services to react asynchronously. Critical for building responsive, scalable microservices systems.

## Key Concepts

- **Event producers**: Services that publish events
- **Event consumers**: Services that subscribe to events
- **Event broker**: Infrastructure for event routing (Kafka, EventBridge)
- **Event sourcing**: Storing state as sequence of events
- **Event streaming**: Continuous flow of events
- **CQRS**: Command Query Responsibility Segregation
- **Event schema**: Contract between producers and consumers

## Keywords

event-driven architecture, EDA, event sourcing, CQRS, event streaming, event broker, publish-subscribe, event bus, event store, domain events, integration events, event schema, schema registry, event ordering, event replay, event projection, materialized views, eventual consistency, choreography, event-driven microservices, reactive systems, event notification, event-carried state transfer, Kafka, EventBridge, CloudEvents