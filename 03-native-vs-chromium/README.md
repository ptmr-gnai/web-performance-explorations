# Native macOS vs Chromium

## Status: Research Planned

## Summary

Native macOS applications use Metal, Core Animation, and AppKit/SwiftUI directly.
Chromium interposes Blink, Skia, and a multi-process architecture between the app
and the OS. This section quantifies the differences.

## Key Areas to Explore

- Rendering pipeline comparison (Metal direct vs Skia → ANGLE → Metal)
- Text rendering differences (Core Text vs Skia)
- Input latency: native event loop vs Chromium IPC
- Scrolling and animation performance
- Memory overhead from Chromium's multi-process model
- GPU process proxy overhead
- V8 JIT vs AOT-compiled Swift

## Benchmarks Planned

1. Input-to-pixel latency measurement
2. 60fps animation frame budget utilization
3. Memory footprint for equivalent native vs web app
4. Scroll jank comparison
5. Cold start and time-to-interactive
