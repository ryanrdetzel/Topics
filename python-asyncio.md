# Python AsyncIO

## Summary

Python's native asynchronous programming framework for writing concurrent code using async/await syntax. Essential for building high-performance I/O-bound applications, handling many simultaneous connections, and integrating with modern async libraries and frameworks.

## Key Concepts

- **Event loop**: Core scheduler for async tasks
- **Coroutines**: Functions defined with async def
- **Tasks**: Scheduled coroutines (create_task)
- **Async context managers**: async with for resource management
- **Async iterators**: async for loops
- **Cancellation**: Graceful task termination
- **Sync boundaries**: Bridging sync and async code

## Keywords

asyncio, async, await, coroutine, event loop, task, future, async def, async with, async for, create_task, gather, wait, as_completed, run, get_event_loop, run_until_complete, cancellation, CancelledError, timeout, wait_for, shield, synchronization, Lock, Semaphore, Event, Queue, aiohttp, aiofiles, asyncpg, motor, sync to async, async to sync, blocking operations, GIL, concurrency