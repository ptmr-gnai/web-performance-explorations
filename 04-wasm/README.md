# WebAssembly (WASM)

## Status: Research In Progress

## What Is It

WASM is a portable binary instruction format — a compilation target, not a programming
language. You write code in a real language (Rust, C++, Go, etc.), compile it to `.wasm`,
and it runs in the browser at near-native speed.

It's a sandboxed stack-based virtual machine. It can do math, manipulate its own memory,
and call functions the host provides. It **cannot** touch the DOM, make network requests,
or access any Web API directly — everything goes through a JS bridge.

---

## What Compiles to WASM

### Tier 1: Production-Ready, Great Tooling

| Language | Toolchain | Binary Size | JS Interop | Notes |
|----------|-----------|-------------|------------|-------|
| **Rust** | `wasm-pack` + `wasm-bindgen` | Excellent (no GC, no runtime) | Best in class — auto-generated `.d.ts` types | The recommended choice for new WASM projects |
| **C/C++** | Emscripten | Variable (bundles libc) | Good — `ccall`/`cwrap` + Embind for C++ classes | What WASM was designed for. Photoshop, Figma, Google Earth. |
| **AssemblyScript** | `asc` (npm install) | Very small (tens of KB) | Excellent — it's a TypeScript subset | Lowest barrier for JS devs. ~50% faster than JS. |

### Tier 2: Production-Ready, Some Caveats

| Language | Toolchain | Binary Size | Notes |
|----------|-----------|-------------|-------|
| **Go** | Standard Go compiler or **TinyGo** | Standard: 2+ MB (huge). TinyGo: ~86-300 KB. | TinyGo is the realistic choice for web. Standard Go bundles entire runtime. |
| **C# / .NET** | Blazor WebAssembly | Large (multi-MB .NET runtime) | AOT or interpreted IL. Enterprise-focused. |
| **Kotlin** | Kotlin/Wasm → WasmGC | Small (browser's GC, no bundled runtime) | Targets WasmGC directly — a significant advantage. |
| **Dart/Flutter** | `dart2wasm` → WasmGC | Efficient | Flutter Web now compiles to WASM instead of JS. |
| **Python** | Pyodide (CPython compiled to WASM) | Very large (10+ MB) | CPython *interpreter* running inside WASM. Not for perf — for running Python in browser. |

### Tier 3: Emerging / Experimental

| Language | Notes |
|----------|-------|
| **Zig** | Produces the smallest WASM binaries of any language. Pre-1.0 though. |
| **Java** | CheerpJ, TeaVM, JWebAssembly. Google Sheets uses a Java calc engine in WASM. |
| **Haskell** | GHC backend for WASM. Experimental, large binaries. |
| **Ruby** | ruby.wasm — CRuby compiled via WASI. Experimental. |
| **Swift** | SwiftWasm project. Active development. |

---

## How It Works

### The .wasm Binary

A `.wasm` file starts with magic bytes (`\0asm`) and contains sections:

| Section | What's in it |
|---------|-------------|
| **Type** | Function signatures (param types, return types) |
| **Import** | Functions/memory/globals the module needs from the host |
| **Export** | Functions/memory/globals the module exposes to the host |
| **Code** | Function bodies (stack-based bytecode) |
| **Memory** | Linear memory declaration (initial size, max size in 64KB pages) |
| **Data** | Initial values for linear memory |

Fundamental value types: `i32`, `i64`, `f32`, `f64`, and `v128` (SIMD).

### Linear Memory

WASM's memory is a **contiguous array of raw bytes**:

- Allocated in 64 KB pages
- Bounds-checked on every access (security feature — out-of-bounds traps)
- Always little-endian
- Sandboxed — a WASM module can't see anything outside its own memory
- Both JS and WASM can read/write the same buffer
- Max 4 GB with 32-bit addressing (16 GB with Memory64)

From JS, you access it as an `ArrayBuffer`:

```js
const memory = instance.exports.memory;
const view = new Uint8Array(memory.buffer);
// read/write WASM's memory directly
```

### Loading a WASM Module

```js
// 1. Fetch the binary
const response = await fetch('module.wasm');

// 2. Streaming compilation (compiles as bytes arrive — the fast path)
const module = await WebAssembly.compileStreaming(response);

// 3. Instantiate with imports (provide what the module needs)
const instance = await WebAssembly.instantiate(module, {
  env: {
    log: (ptr, len) => console.log(readString(ptr, len)),
  }
});

// 4. Call exported functions
const result = instance.exports.add(2, 3); // returns 5
```

### The Import/Export Boundary

This is the critical thing to understand:

- **Exports**: WASM functions JS can call — `instance.exports.myFunction()`
- **Imports**: JS functions WASM can call — you provide them at instantiation
- **Only numeric types cross natively** (`i32`, `i64`, `f32`, `f64`)
- Strings, arrays, objects → must be encoded into linear memory as bytes

To pass a string: write UTF-8 bytes into linear memory, pass the pointer (i32)
and length (i32) to the WASM function. Tools like `wasm-bindgen` automate this.

### What WASM Can / Cannot Do

| Can do | Cannot do (without JS bridge) |
|--------|------------------------------|
| Integer + float math at near-native speed | Access the DOM |
| SIMD operations (128-bit vectors) | Make fetch/XHR requests |
| Read/write its own linear memory | Use localStorage/IndexedDB |
| Call imported host functions | Access Canvas/WebGL/WebAudio |
| Multi-threading via SharedArrayBuffer | Spawn threads directly |
| Throw/catch exceptions (WASM 3.0) | Access `window`/`document` |

---

## Where WASM Beats JS (and Where It Doesn't)

### WASM Wins

| Task | Typical Speedup | Why |
|------|----------------|-----|
| Image processing (resize, filters) | **2-10x** | Tight loops, SIMD, no GC |
| Cryptography | **3-8x** | Integer math hot loops |
| Video/audio encoding | **5-20x** | SIMD + predictable performance |
| Physics simulation | **2-5x** | No GC pauses, dense memory layout |
| Scientific computation | **3-8x** | SIMD + tight loops |

Key advantage: **predictable, consistent performance**. No GC pauses, no JIT
deoptimizations, no hidden class transitions. WASM can't "fall off the fast path."

### JS Wins

| Task | Why JS is faster |
|------|-----------------|
| DOM manipulation | WASM has zero direct DOM access — every call crosses the boundary |
| String-heavy operations | UTF-8↔UTF-16 encoding/decoding at every boundary crossing |
| Tiny tasks (< 1ms) | Boundary crossing overhead dominates |
| Object-heavy patterns | V8 is extraordinarily optimized for property access, prototypes |
| Startup (small scripts) | JS loads faster than compiling + instantiating .wasm |

### Boundary Crossing Cost

| What you're passing | Cost |
|--------------------|------|
| Numbers (i32, f64) | Essentially free |
| Strings | Measurable (encode + copy + decode) |
| Complex objects | Significant (serialize/deserialize) |
| TypedArrays sharing same Memory | Zero-copy (the fast path) |

**Rules**:
1. **Batch operations.** Don't call WASM once per pixel — pass the entire image buffer.
2. **Keep hot loops inside WASM.** Never cross the boundary inside a tight loop.
3. **Use Transferable/SharedArrayBuffer** for large data.

---

## How to Use WASM in a Project

### Pattern: Thin WASM Kernel

This is what Figma, Photoshop, and Google Earth all do:

```
┌─────────────────────────────────┐
│    React / TypeScript UI        │  ← DOM, state, routing, styling
├─────────────────────────────────┤
│    Thin JS Bridge               │  ← async loading, typed wrappers
│    (wasm-bindgen / Emscripten)  │
├─────────────────────────────────┤
│    WASM Compute Kernel          │  ← Pure computation, no side effects
│    (Rust/C++: image proc,       │     Takes typed arrays in,
│     physics, crypto, codecs)    │     returns typed arrays out
└─────────────────────────────────┘
```

WASM does the math. JS does the UI. They meet at typed arrays.

### Vite + React

```ts
// vite.config.ts — WASM works out of the box in Vite
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
export default defineConfig({ plugins: [react()] });
```

```tsx
// React component
import init, { processImage } from '../wasm/image_processor';

function ImageEditor() {
  const [ready, setReady] = useState(false);

  useEffect(() => {
    init().then(() => setReady(true));  // loads + instantiates .wasm
  }, []);

  const handleProcess = (imageData: Uint8Array) => {
    if (!ready) return;
    const result = processImage(imageData);  // calls Rust function
    // result is back in JS-land
  };
}
```

### Rust → WASM Workflow

```bash
# 1. Create a Rust library
cargo new --lib my-wasm-lib
# 2. Add wasm-bindgen to Cargo.toml
# 3. Write Rust code with #[wasm_bindgen] annotations
# 4. Build
wasm-pack build --target web
# 5. Output: npm-publishable package with .wasm + JS glue + .d.ts types
# 6. Import it in your Vite/React project like any npm package
```

### WASM + Web Workers (the real power combo)

For heavy computation, run WASM **inside a Web Worker** to keep the main thread free:

```ts
// worker.ts
import init, { heavyCompute } from './wasm-package';
await init();

self.onmessage = (e) => {
  const result = heavyCompute(e.data);
  self.postMessage(result);
};
```

This is the architecture: React on main thread, WASM in a Worker, zero frame drops.

### Next.js

```js
// next.config.js
module.exports = {
  webpack: (config) => {
    config.experiments = { ...config.experiments, asyncWebAssembly: true };
    config.module.rules.push({ test: /\.wasm$/, type: 'webassembly/async' });
    return config;
  },
};
```

**Caveat**: WASM modules must load client-side only (`'use client'` or `dynamic(() => import(...), { ssr: false })`).

---

## npm Packages That Are WASM Under the Hood

You're probably already using WASM without knowing it:

| Package | What it does | Written in |
|---------|-------------|-----------|
| **Shiki** | Syntax highlighting | C (Oniguruma regex → WASM) |
| **esbuild-wasm** | JS bundler (WASM fallback) | Go |
| **@swc/wasm** | JS compiler (WASM fallback) | Rust |
| **lightningcss-wasm** | CSS parser/transformer | Rust |
| **sql.js** | SQLite in the browser | C (SQLite → Emscripten) |
| **ffmpeg.wasm** | Video/audio processing | C (FFmpeg → Emscripten) |
| **Photon** | Image processing (~100 functions) | Rust (~200 KB) |
| **jSquash** | Image codecs (AVIF, WebP, JPEG XL) | C/C++/Rust (from Squoosh) |
| **argon2-browser** | Password hashing | C |
| **tree-sitter** | Parser generator | C |
| **Prisma** (prisma-fmt) | Schema formatting | Rust |

---

## Real-World WASM in Production

| App | Language | What WASM does |
|-----|---------|---------------|
| **Figma** | C++ → Emscripten | Entire rendering engine. Load time improved 3x vs asm.js. |
| **Photoshop Web** | C++ → Emscripten | Decades-old C++ codebase. SIMD gives 3-4x speedup (up to 160x for some ops). |
| **Google Earth** | C++ → Emscripten | 3D globe rendering. Replaced Native Client. |
| **Google Sheets** | Java → WASM | Calculation engine. Same logic on web, Android, iOS, desktop. |
| **Google Meet** | WASM + SIMD | Real-time background blur/replacement. |
| **AutoCAD Web** | C++ → Emscripten | Full CAD application in the browser. |
| **1Password** | Rust → WASM | Crypto operations in the browser extension. |

---

## WASM Proposals and Bleeding Edge (2025-2026)

### Already Shipping (WASM 3.0)

| Feature | What | Browser Support |
|---------|------|----------------|
| **WasmGC** | Native GC types — browser manages memory for Kotlin/Dart/Java | Chrome 119+, Firefox 120+, Safari 18.2+ |
| **Exception Handling** | Native try/catch in WASM (`exnref`) | All major browsers |
| **Memory64** | 64-bit addressing for > 4GB heaps | All major browsers |
| **Relaxed SIMD** | Platform-specific SIMD for higher throughput | Shipping |
| **Tail Calls** | Proper tail call optimization | Shipping |

### WasmGC — The Big One for Managed Languages

Instead of compiling a language's garbage collector *into* WASM (huge binary, slow),
WasmGC lets languages declare struct layouts and use the **browser's built-in GC**:

- **Kotlin** → compiles directly to WasmGC
- **Dart/Flutter** → `dart2wasm` targets WasmGC
- **Java, Scala, OCaml** → emerging targets
- **.NET** → explicitly says current WasmGC spec lacks features they need. Still ships Mono runtime.

### In Progress

| Proposal | Phase | What it does |
|----------|-------|-------------|
| **Component Model** | Phase 1→2 | Language-neutral interfaces (WIT IDL) so Rust modules can call Python modules can call C libraries. The "LEGO bricks" vision. |
| **WASI** | Preview 2 (shipped), 0.3 (~Feb 2026) | Standardized syscall interface for non-browser WASM. File I/O, networking, HTTP. |
| **Stack Switching** | Active dev | Coroutines, async/await, green threads at the WASM level. |
| **Threads** | Phase 3 | True `thread.spawn` (beyond SharedArrayBuffer+Atomics). |

### WASI — the Non-Browser Story

WASI gives WASM a standard way to access OS capabilities (files, network, clocks) outside
the browser. Think "syscall interface for WASM."

- Browser WASM uses JS Web APIs for I/O
- Server/edge WASM uses WASI for I/O
- Same `.wasm` binary, different host interfaces

Runtimes: Wasmtime, Wasmer, WasmEdge. Akamai acquired Fermyon in 2025 — serious
enterprise signal.

> "If WASM+WASI existed in 2008, we wouldn't have needed to create Docker."
> — Solomon Hykes, Docker co-founder

---

## SIMD Support

128-bit fixed-width SIMD is **fully supported** across all modern browsers:
Chrome 91+, Firefox 89+, Safari 16.6+.

Impact: Photoshop Web reports **3-4x average speedup** from SIMD, with some operations
seeing **80-160x** improvement.

---

## Decision Framework

**Use WASM when:**
- Compute-intensive work (image/video/audio, crypto, physics, simulation)
- You need predictable performance without GC pauses
- You have an existing C++/Rust codebase to bring to the web
- You need sandboxed plugin execution

**Stick with JS when:**
- DOM-heavy, light computation
- String manipulation, JSON processing, API orchestration
- Tasks that complete in < 1ms
- Startup time matters more than peak throughput
- Your team doesn't have Rust/C++ expertise and the task doesn't justify learning it

**The sweet spot:** React for UI, TypeScript for business logic, WASM for compute-heavy
hot paths, Web Workers to keep everything off the main thread.

---

## Benchmarks Planned

1. Image processing: WASM SIMD (Rust) vs JS vs Photon
2. JSON parsing: WASM vs native JS engine
3. JS↔WASM call overhead at varying frequencies
4. Binary size comparison: Rust vs C++ vs AssemblyScript vs TinyGo
5. Matrix math: WASM SIMD vs WebGPU compute vs JS
6. Startup time: .wasm compile+instantiate vs equivalent JS parse+execute
