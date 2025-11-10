# Serverless Architecture

## Summary

Cloud computing execution model where cloud providers dynamically manage infrastructure, automatically scaling from zero to handle demand. Serverless enables focus on business logic rather than infrastructure management, with pay-per-use pricing models ideal for variable workloads.

## Key Concepts

- **Functions as a Service (FaaS)**: Event-driven compute
- **Cold starts**: Initial invocation latency
- **Concurrency limits**: Maximum parallel executions
- **Event sources**: Triggers for function execution
- **Stateless design**: No persistent local state
- **Vendor lock-in**: Provider-specific implementations
- **Cost modeling**: Request-based vs time-based pricing

## Keywords

serverless, FaaS, Functions as a Service, AWS Lambda, Azure Functions, Google Cloud Functions, Cloudflare Workers, edge functions, cold start, warm start, provisioned concurrency, reserved concurrency, event-driven, triggers, API Gateway, event sources, DynamoDB streams, SQS, SNS, EventBridge, step functions, orchestration, state machines, serverless framework, SAM, Serverless Application Model, CDK, cost optimization, pay-per-use, auto-scaling