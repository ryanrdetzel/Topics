# Amdahl's Law and Gustafson's Law

## Summary

Fundamental laws governing parallel computing and system scalability. Amdahl's Law describes the theoretical speedup limitation when improving a single component of a system, emphasizing that serial portions limit overall speedup. Gustafson's Law provides a more optimistic view for parallel systems, showing that larger problems can achieve better speedup with more processors.

## Key Concepts

- **Amdahl's Law**: Speedup = 1 / (S + P/N), where S is serial portion, P is parallel portion
- **Gustafson's Law**: Speedup = N + (1-N)S, focuses on scaled speedup
- **Serial bottleneck**: Non-parallelizable portion that limits speedup
- **Parallel efficiency**: Ratio of actual to ideal speedup
- **Strong scaling**: Fixed problem size, more processors
- **Weak scaling**: Problem size grows with processors

## Keywords

Amdahl's Law, Gustafson's Law, parallel computing, speedup, scalability, serial bottleneck, parallel efficiency, strong scaling, weak scaling, parallelization, concurrency, multiprocessing, distributed computing, horizontal scaling, vertical scaling, performance optimization, bottleneck identification, system optimization, parallel overhead, synchronization cost, communication overhead, load balancing, parallel fraction, serial fraction, theoretical speedup