# Web Workers

## Status: Research In Progress

## Summary

Web Workers provide true multi-threading for JavaScript by running scripts in background
threads separate from the main UI thread. They communicate via message passing.

## Types of Workers

| Type | Scope | Use Case |
|------|-------|----------|
| **Dedicated Worker** | 1:1 with creating script | Heavy compute, canvas rendering |
| **Shared Worker** | Shared across same-origin tabs | Cross-tab state (limited Safari support) |
| **Service Worker** | Proxy between app and network | Caching, offline, push notifications |

## Key Libraries

| Library | Pattern | Best For |
|---------|---------|----------|
| **Comlink** (Google) | RPC over postMessage | Any worker — makes it feel like async functions |
| **Threads.js** | Thread pools | Bulk parallel tasks (image batch, parallel search) |
| **Partytown** | 3rd-party script isolation | Moving analytics/ads off main thread |

## postMessage Performance

| Payload Size | Approx. Time (Chrome) | Verdict |
|---|---|---|
| < 1 KB | < 0.1ms | Negligible |
| 1-10 KB | ~0.1-0.5ms | Negligible |
| 10-100 KB | ~0.5-3ms | Safe for 60fps |
| 100 KB - 1 MB | ~3-15ms | Borderline |
| 1-10 MB | ~15-150ms | **Use Transferable objects** |
| 32 MB (structured clone) | ~302ms | Unacceptable |
| 32 MB (Transferable) | ~6.6ms | Fine (zero-copy) |

## Transferable Objects

Zero-copy transfer — ownership moves from sender to receiver:

- **ArrayBuffer** — the primary transferable. ~45x faster than structured clone at 32MB.
- **OffscreenCanvas** — transferred once from main thread to worker.
- **ImageBitmap** — ideal for sending processed images back.
- **MessagePort** — for direct worker-to-worker channels.

**Pitfall**: transferring many small transferable objects (hundreds of thousands of tiny
ArrayBuffers) degrades performance exponentially in Chromium. Pack into a single buffer.

## SharedArrayBuffer + Atomics

True shared memory between threads:
- Both threads read/write the same memory — no serialization after initial setup
- Requires `Atomics` for synchronization (prevent data races)
- **Security requirement**: Cross-Origin Isolation headers required
  (`Cross-Origin-Opener-Policy: same-origin`, `Cross-Origin-Embedder-Policy: require-corp`)

## OffscreenCanvas

Transfer a `<canvas>` to a worker and render there. The worker gets its own
`requestAnimationFrame` — runs at 60fps independently of the main thread.

**Browser support**: all modern browsers since 2023 (Baseline Widely Available).

## Browser Scheduling APIs

| API | Chrome | Firefox | Safari | Use |
|-----|--------|---------|--------|-----|
| `scheduler.postTask()` | 94+ | 142+ | No | Priority-based task scheduling |
| `scheduler.yield()` | 129+ | 142+ | No | Cooperative main-thread yielding |

`scheduler.yield()` replaces the deprecated `isInputPending()`. Continuations get
priority inheritance (unlike `setTimeout(0)` which goes to back of queue).

## Benchmarks Planned

1. Message passing throughput at varying payload sizes
2. Structured clone vs Transferable performance
3. Worker pool vs sequential execution for CPU-bound tasks
4. OffscreenCanvas vs main-thread Canvas rendering
5. SharedArrayBuffer concurrent read/write patterns
6. Comlink overhead vs raw postMessage
