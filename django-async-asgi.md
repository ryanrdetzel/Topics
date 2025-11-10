# Django Async and ASGI

## Summary

Django's asynchronous capabilities using ASGI (Asynchronous Server Gateway Interface) for handling concurrent requests efficiently. Enables async views, middleware, and ORM operations, allowing Django to handle WebSockets, long-polling, and high-concurrency workloads.

## Key Concepts

- **ASGI**: Async alternative to WSGI
- **Async views**: async def view functions
- **Async middleware**: Async request/response processing
- **Async ORM**: Database operations with async/await
- **Channels**: WebSocket and background tasks
- **Sync to async**: sync_to_async() bridge
- **Async to sync**: async_to_sync() bridge

## Keywords

ASGI, Django async, async views, async middleware, Django Channels, WebSockets, Daphne, Uvicorn, Hypercorn, async def, await, sync_to_async, async_to_sync, database_sync_to_async, AsyncTestCase, async ORM, streaming responses, Server-Sent Events, SSE, long polling, concurrent requests, event loop, asyncio, ASGI server, ASGI middleware, async context, thread safety