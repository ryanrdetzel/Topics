# Python Concurrency Patterns

## Summary

Strategies for concurrent and parallel execution in Python despite the Global Interpreter Lock (GIL). Understanding when to use threads, processes, or async I/O, and how to coordinate concurrent operations safely. Essential for building scalable Python applications.

## Key Concepts

- **GIL (Global Interpreter Lock)**: Python's execution serialization
- **Threading**: I/O-bound concurrency with threads
- **Multiprocessing**: CPU-bound parallelism with processes
- **Thread pools**: concurrent.futures.ThreadPoolExecutor
- **Process pools**: concurrent.futures.ProcessPoolExecutor
- **Shared memory**: multiprocessing shared memory
- **Subinterpreters**: Per-interpreter GIL (PEP 554)

## Keywords

GIL, Global Interpreter Lock, threading, multiprocessing, concurrent.futures, ThreadPoolExecutor, ProcessPoolExecutor, thread safety, race conditions, locks, semaphores, condition variables, barriers, thread-local storage, queue.Queue, multiprocessing.Queue, shared memory, shared arrays, Manager, Pool, map, starmap, apply_async, subinterpreters, nogil, free-threading, CPU-bound, I/O-bound, parallelism, concurrency