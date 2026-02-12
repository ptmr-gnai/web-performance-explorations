# WebAssembly (WASM)

## Status: Research Planned

## Summary

WebAssembly is a portable binary format that runs at near-native speed. It enables
languages like C++, Rust, Go, and Zig to target the web. This section explores
WASM's performance characteristics, its evolving feature set, and its interplay
with JavaScript.

## Key Areas to Explore

- Compilation pipelines: Emscripten, wasm-pack, TinyGo, AssemblyScript
- SIMD support (wasm-simd128, relaxed SIMD)
- JS ↔ WASM interop overhead
- WASM GC proposal and implications for managed languages
- Threads proposal and SharedArrayBuffer integration
- Component Model and WASI
- Memory64 for large heaps
- WASM + WebGPU integration

## Benchmarks Planned

1. Image processing: WASM SIMD vs JS vs native
2. JSON parsing: WASM vs native JS engine
3. JS↔WASM call overhead at varying frequencies
4. Binary size comparison across languages (Rust, C++, AssemblyScript)
5. Matrix math: WASM SIMD vs WebGPU compute vs JS
