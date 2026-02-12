# WebGPU, WebGL2, and GPU Computation

## Status: Research Planned

## Summary

WebGL2 (OpenGL ES 3.0) and WebGPU represent two generations of GPU access on the web.
WebGPU introduces compute shaders, a modern pipeline model, and better CPU/GPU
parallelism. This section explores both APIs and their performance characteristics.

## Key Areas to Explore

- WebGL2 capabilities and performance patterns
- WebGPU architecture: adapters, devices, pipelines, bind groups
- WGSL shading language
- Compute shaders for GPGPU workloads
- WebGPU for ML inference
- Browser implementation differences (Dawn vs wgpu)
- WebNN as a companion API

## Benchmarks Planned

1. Triangle throughput: WebGL2 vs WebGPU
2. Compute shader vs CPU for matrix multiplication
3. Texture upload and readback latency
4. Draw call batching strategies compared
5. WebGPU compute vs WASM SIMD for parallel workloads
