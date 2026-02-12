# Web Performance Explorations — Research Plan

## Overview

This repository is a research hub for exploring web performance optimization techniques,
hardware-accelerated computation, and the boundaries between web and native execution.
Each topic area includes background research, benchmarks, and practical code explorations.

---

## 1. Web Workers

### 1.1 Fundamentals
- What Web Workers are: dedicated threads for off-main-thread JavaScript execution
- The messaging model (`postMessage`, `MessageChannel`, `BroadcastChannel`)
- Types: Dedicated Workers, Shared Workers, Service Workers
- Transferable objects vs structured cloning — performance implications
- Limitations: no DOM access, separate global scope (`WorkerGlobalScope`)

### 1.2 Performance Patterns
- Offloading CPU-heavy computation (parsing, image processing, crypto)
- Worker pools and task scheduling strategies
- `OffscreenCanvas` — rendering from a worker thread
- Comlink and other RPC-style abstractions over `postMessage`
- Memory sharing with `SharedArrayBuffer` and `Atomics`

### 1.3 Bleeding Edge
- **Module Workers** (`type: "module"`) — ES module support inside workers
- **Scheduler API** (`scheduler.postTask`) — priority-based task scheduling on the main thread and coordination with workers
- **`scheduler.yield()`** — cooperative yielding to keep the main thread responsive
- **Web Locks API** — cross-tab/cross-worker mutex/locking primitives
- **AudioWorklet / VideoFrame / WebCodecs** — specialized worker-like contexts for media processing
- **Wasm in Workers** — running WebAssembly modules inside worker threads
- **Shared Worker revival** — patterns emerging around shared state coordination

### 1.4 Research Questions
- [ ] What is the message-passing overhead for different payload sizes?
- [ ] How do worker pools compare to `scheduler.postTask` for chunked work?
- [ ] What are the real-world limits of `SharedArrayBuffer` + `Atomics`?
- [ ] How does `OffscreenCanvas` rendering performance compare to main-thread canvas?

---

## 2. WebGPU, WebGL2, and GPU-Accelerated Computation

### 2.1 Fundamentals
- **WebGL2**: OpenGL ES 3.0 on the web — shaders, framebuffers, texture formats
- **WebGPU**: the next-generation GPU API — compute shaders, modern pipeline model
- Key differences: WebGL2 is draw-call-oriented; WebGPU exposes compute pipelines directly

### 2.2 WebGL2 Deep Dive
- Capabilities over WebGL1: transform feedback, uniform buffer objects, 3D textures, MSAA render buffers
- GLSL ES 3.00 shader language
- Performance patterns: instanced rendering, VAOs, PBOs
- Known bottlenecks: draw call overhead, texture upload costs, state machine design

### 2.3 WebGPU Deep Dive
- Architecture: Adapters, Devices, Command Encoders, Bind Groups, Pipelines
- **Compute shaders** — GPGPU on the web without rendering
- **WGSL** (WebGPU Shading Language) vs SPIR-V debate
- Render pipeline vs compute pipeline
- Buffer mapping and data transfer patterns
- Current browser support status (Chrome stable, Firefox nightly, Safari preview)

### 2.4 Bleeding Edge
- **WebGPU Compute for ML inference** — running models directly on GPU via compute shaders
- **Subgroups / wave intrinsics** — proposals for SIMD-level GPU operations
- **Bindless resources** — reducing bind group switching overhead
- **Multi-draw indirect** — batching draw calls GPU-side
- **WebGPU + Web Workers** — offloading GPU command recording to workers
- **WebNN (Web Neural Network API)** — hardware-accelerated ML inference as a companion to WebGPU

### 2.5 Research Questions
- [ ] WebGPU compute shader throughput vs equivalent WebGL2 transform-feedback hacks
- [ ] Real overhead of JavaScript-to-GPU data transfer in both APIs
- [ ] WebGPU matmul performance vs WASM SIMD vs native CUDA/Metal
- [ ] Browser-specific implementation differences (Dawn in Chrome vs wgpu in Firefox)

---

## 3. Native (macOS) vs Chromium — Rendering and Performance Differences

### 3.1 Rendering Stack Comparison
- **Native macOS**: Metal → Core Animation → AppKit/SwiftUI compositing
- **Chromium on macOS**: Blink → Skia → (ANGLE → Metal) / (Skia Graphite → Metal)
- Layers of abstraction: Chromium adds Blink layout, Skia rasterization, compositor thread, GPU process sandboxing

### 3.2 Key Difference Areas
- **Text rendering**: Core Text (native) vs Skia text shaping/rasterization — subpixel AA, font hinting
- **Scrolling**: native inertial scroll (backed by CADisplayLink) vs Chromium compositor-driven scroll
- **Animation**: Core Animation implicit animations vs CSS/JS animation on compositor thread
- **Input latency**: native event loop vs Chromium's multi-process message passing
- **Memory**: single-process native app vs Chromium's multi-process model (browser, renderer, GPU processes)
- **GPU access**: direct Metal API vs Chromium's command buffer abstraction and GPU process proxy

### 3.3 Where Chromium Adds Overhead
- IPC between renderer process and GPU process for every GL/Metal call
- Blink's style/layout/paint pipeline before anything reaches the GPU
- V8 JIT overhead for JavaScript-driven logic vs AOT-compiled Swift/ObjC
- Security sandboxing (renderer process is sandboxed, limiting direct hardware access)

### 3.4 Where Chromium Can Be Competitive
- Compositor thread handles scroll and some animations without main-thread involvement
- Skia is a highly optimized rasterizer with GPU acceleration
- V8's TurboFan JIT produces competitive code for hot loops
- SharedArrayBuffer + Workers can approach multi-threaded native patterns

### 3.5 Research Questions
- [ ] Quantify input-to-pixel latency: native macOS app vs equivalent Chromium app
- [ ] Measure frame budget utilization for identical 60fps animations (native vs web)
- [ ] Compare memory footprint: native app vs Electron/Chromium for same functionality
- [ ] GPU utilization differences for identical rendering workloads

---

## 4. WebAssembly (WASM)

### 4.1 Fundamentals
- What WASM is: portable binary instruction format, stack-based virtual machine
- Compilation targets: C/C++ (via Emscripten), Rust (wasm-pack / wasm-bindgen), Go, Zig, AssemblyScript
- Execution model: linear memory, imported/exported functions, sandboxed by default
- JS interop: calling WASM from JS and JS from WASM — the glue layer cost

### 4.2 Performance Characteristics
- Near-native speed for compute-heavy code (no GC pauses, predictable memory layout)
- SIMD support (`wasm-simd128`) — 128-bit SIMD operations
- Where WASM wins: tight loops, integer math, memory-intensive algorithms, codecs
- Where WASM loses: frequent JS↔WASM boundary crossings, DOM manipulation, string-heavy operations

### 4.3 Bleeding Edge
- **WASM GC** — garbage-collected types in WASM, enabling Java/Kotlin/Dart compilation without bundling a GC
- **Component Model** — high-level, language-agnostic interface types for composing WASM modules
- **WASI (WebAssembly System Interface)** — standardized system call interface for non-browser environments
- **Exception Handling proposal** — native try/catch in WASM (zero-cost exceptions)
- **Threads proposal** — `SharedArrayBuffer`-backed threading with `atomic` operations
- **Tail calls** — proper tail call optimization in WASM
- **Relaxed SIMD** — platform-specific SIMD operations for higher throughput
- **Memory64** — 64-bit memory addressing for >4GB heaps
- **Stack switching** — coroutine/async support at the WASM level
- **WASM + WebGPU** — calling WebGPU APIs from WASM modules

### 4.4 Research Questions
- [ ] Benchmark: WASM SIMD vs JS for image processing, JSON parsing, matrix math
- [ ] Measure JS↔WASM boundary crossing cost at various call frequencies
- [ ] Compare binary sizes: Rust vs C++ vs AssemblyScript for equivalent functionality
- [ ] WASM GC performance vs hand-managed WASM memory for a Kotlin-compiled app

---

## 5. Desktop Web Apps (Tauri, Electron) vs Pure Web

### 5.1 Architecture Comparison
- **Electron**: bundles Chromium + Node.js — full Chrome feature set, large binary
- **Tauri**: uses system WebView (WebKit on macOS, WebView2/Edge on Windows, WebKitGTK on Linux) + Rust backend
- **Pure web**: runs in user's browser — no bundled runtime, subject to browser sandbox

### 5.2 Key Differences: Desktop Web vs Pure Web

| Area | Pure Web (Browser) | Electron | Tauri |
|---|---|---|---|
| **Rendering engine** | Browser's engine | Chromium (bundled) | System WebView |
| **JS engine** | Browser's V8/JSC/SpiderMonkey | V8 (bundled) | System (JSC on macOS, V8 on Windows) |
| **Filesystem access** | File System Access API (limited) | Full Node.js `fs` | Rust backend (full access) |
| **Native APIs** | Limited (notifications, clipboard) | Node.js + native modules | Rust plugins, system APIs |
| **Threading** | Web Workers only | Web Workers + Node worker_threads | Web Workers + Rust threads |
| **GPU access** | WebGL2 / WebGPU | WebGL2 / WebGPU | WebGL2 / WebGPU (via system WebView) |
| **Binary size** | 0 (runs in browser) | ~150-300MB | ~5-15MB |
| **Memory overhead** | Browser tab (~50-200MB) | Full Chromium (~200-500MB) | System WebView (~80-200MB) |
| **Startup time** | Instant (if cached) | 1-3s cold start | <1s cold start |

### 5.3 Performance-Relevant Differences
- **Tauri on macOS uses WebKit/JSC, not Chromium/V8** — different JIT, different rendering pipeline, different WebGPU/WebGL support timeline
- **Tauri on Windows uses WebView2 (Edge/Chromium)** — essentially Chromium behavior, but shared with other apps
- **Electron guarantees a specific Chromium version** — consistent behavior, but bundles everything
- **IPC overhead**: Electron (Node↔Renderer) vs Tauri (Rust↔WebView) — Tauri's Rust IPC can be faster
- **Native computation**: Tauri can offload heavy work to Rust; Electron uses native Node modules or NAPI
- **WebGPU support varies**: Electron ships with Chrome's WebGPU; Tauri depends on system WebView (Safari's WebGPU on macOS, Chrome's on Windows)

### 5.4 Tauri-Specific Considerations
- System WebView means **no control over engine version** — must handle cross-platform rendering differences
- WebKit on macOS may lag behind Chrome in WebGPU / WASM feature support
- Rust backend enables truly native performance for compute-heavy tasks without WASM
- Plugin system allows native OS integration (tray, notifications, updater, deep links)

### 5.5 Research Questions
- [ ] Benchmark identical app in Electron vs Tauri vs browser: startup, memory, rendering
- [ ] Measure IPC latency: Electron (contextBridge) vs Tauri (invoke) vs pure web (postMessage to worker)
- [ ] WebGPU feature parity: Chrome (Electron) vs WebKit (Tauri on macOS) vs Firefox
- [ ] Heavy compute: Tauri Rust backend vs Electron NAPI addon vs WASM in browser

---

## Repository Structure

```
web-performance-explorations/
├── RESEARCH_PLAN.md              # This file
├── 01-web-workers/
│   ├── README.md                 # Notes and findings
│   ├── benchmarks/               # Performance benchmarks
│   └── examples/                 # Code explorations
├── 02-webgpu-webgl/
│   ├── README.md
│   ├── benchmarks/
│   └── examples/
├── 03-native-vs-chromium/
│   ├── README.md
│   ├── benchmarks/
│   └── examples/
├── 04-wasm/
│   ├── README.md
│   ├── benchmarks/
│   └── examples/
└── 05-desktop-web-apps/
    ├── README.md
    ├── benchmarks/
    └── examples/
```

## Research Methodology

For each topic area:
1. **Document** — capture findings, API surfaces, and browser support status
2. **Benchmark** — write minimal, reproducible benchmarks isolating specific behaviors
3. **Compare** — measure against alternatives (e.g., WASM vs JS, WebGPU vs WebGL2)
4. **Profile** — use browser DevTools, `performance.mark/measure`, and OS-level tools
5. **Record** — document results with hardware/software specs for reproducibility
