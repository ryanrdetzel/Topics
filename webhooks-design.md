# Webhooks Design

## Summary

Patterns for implementing HTTP callbacks that notify external systems of events in real-time. Webhooks enable event-driven integrations between services, requiring careful attention to security, reliability, and developer experience. Critical for building platforms that integrate with third-party systems.

## Key Concepts

- **Webhook registration**: Endpoint URL and event subscription
- **HMAC signatures**: Verifying webhook authenticity
- **Replay protection**: Timestamps and nonces
- **Idempotency**: Handling duplicate deliveries
- **Retry policies**: Exponential backoff for failures
- **Event types**: Granular vs coarse-grained events
- **Dead letter handling**: Managing failed deliveries

## Keywords

webhooks, HTTP callbacks, event notification, webhook security, HMAC, webhook signature, X-Hub-Signature, replay attack, nonce, timestamp validation, idempotency, retry policy, exponential backoff, circuit breaker, webhook registration, event subscription, payload, webhook endpoint, verification, secret rotation, dead letter queue, webhook testing, ngrok, webhook debugging, delivery status, event replay