# Message Queues and Delivery Semantics

## Summary

Asynchronous communication patterns using message brokers to decouple services. Understanding delivery guarantees (at-most-once, at-least-once, exactly-once) and queue semantics is crucial for building reliable distributed systems. Different message queue systems offer various trade-offs between ordering, durability, and performance.

## Key Concepts

- **At-most-once**: Messages may be lost but never duplicated
- **At-least-once**: Messages never lost but may duplicate
- **Exactly-once**: Ideal but hard to achieve (usually "effectively-once")
- **FIFO queues**: Strict message ordering
- **Priority queues**: Message processing by priority
- **Dead letter queues (DLQ)**: Failed message handling
- **Consumer groups**: Parallel consumption with load balancing

## Keywords

message queue, message broker, delivery semantics, at-most-once, at-least-once, exactly-once, effectively-once, FIFO, priority queue, dead letter queue, DLQ, poison pill, consumer groups, publish-subscribe, pub-sub, point-to-point, fan-out, message acknowledgment, redelivery, message ordering, partitioning, Kafka, RabbitMQ, SQS, ActiveMQ, AMQP, JMS, message durability, persistent messages, transient messages