# Web Workers

## Status: Research Planned

## Summary

Web Workers provide true multi-threading for JavaScript by running scripts in background
threads separate from the main UI thread. They communicate via message passing.

## Key Areas to Explore

- Dedicated vs Shared vs Service Workers
- `postMessage` overhead and `Transferable` objects
- `SharedArrayBuffer` + `Atomics` for shared memory
- `OffscreenCanvas` for off-main-thread rendering
- Module Workers (`type: "module"`)
- Worker pool patterns and libraries (Comlink, workerpool)
- `scheduler.postTask()` and `scheduler.yield()` integration

## Benchmarks Planned

1. Message passing throughput at varying payload sizes
2. Structured clone vs Transferable performance
3. Worker pool vs sequential execution for CPU-bound tasks
4. OffscreenCanvas vs main-thread Canvas rendering
5. SharedArrayBuffer concurrent read/write patterns
