# Desktop Web Apps (Tauri, Electron) vs Pure Web

## Status: Research In Progress

## Deep Dive

See [TAURI_EDITOR_ARCHITECTURE.md](./TAURI_EDITOR_ARCHITECTURE.md) for a detailed
architecture study of building a VS Code replacement with Tauri + React + WASM.

## Summary

Desktop frameworks like Electron and Tauri wrap web content in a native shell.
Electron bundles Chromium; Tauri uses the system WebView. This creates meaningful
differences in rendering engine, feature support, performance, and native API access
compared to running the same code in a browser tab.

## Key Areas to Explore

- Electron architecture (Chromium + Node.js, multi-process)
- Tauri architecture (system WebView + Rust backend)
- WebView engine differences across platforms (WebKit on macOS, WebView2 on Windows)
- IPC performance: Electron contextBridge vs Tauri invoke
- Native computation: Rust backend vs Node native modules vs WASM
- WebGPU/WebGL support across system WebViews
- Binary size and memory overhead

## Benchmarks Planned

1. Startup time: Electron vs Tauri vs browser
2. Idle memory consumption
3. IPC round-trip latency
4. Heavy compute: Rust (Tauri) vs NAPI (Electron) vs WASM (browser)
5. Rendering consistency: same UI across all three platforms
