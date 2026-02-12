# Building a VS Code Replacement: Tauri + React + WASM

> Rust backend. React + Tailwind 4 + shadcn frontend. WASM where it matters.
> VS Code without the debt.

---

## What VS Code's Debt Actually Is

Before designing the replacement, understand what you're escaping:

| Problem | Root Cause | Impact |
|---------|-----------|--------|
| **~600MB RAM idle** | Electron bundles Chromium + Node.js. ~17 processes on startup. | Your editor uses more memory than the app you're building. |
| **100-300MB installer** | Bundles an entire browser engine. | Slow downloads, wasted disk. |
| **1-2s startup** | Must boot Chromium, then Node.js, then VS Code's DI framework. | Friction on every launch. |
| **Extension Host bottleneck** | All extensions share one Node.js process. One slow extension blocks all others. | IntelliSense stutters when a linter runs. |
| **JSON-RPC IPC tax** | Every extension API call crosses a process boundary with full serialization. | Thousands of serialize/deserialize cycles per second. |
| **TypeScript performance ceiling** | Tried C++ text buffer via N-API — string conversion cost negated the gains. | Can't escape JS engine limits for core operations. |
| **Frozen API surface** | Can't break thousands of extensions. Every API addition is permanent. | Architectural improvements are impossible without breaking the ecosystem. |
| **Web/desktop split** | Maintaining Electron + vscode.dev creates divergent code paths. | Features work differently depending on context. |

### What Zed and Lapce Prove

Both are pure Rust editors that prove the alternative:

| | VS Code | Zed | Lapce |
|--|---------|-----|-------|
| **RAM** | ~600MB | ~90MB | ~90MB |
| **Disk** | 300MB+ | ~400MB | ~60MB |
| **Startup** | 1-2s | < 0.5s | < 0.5s |
| **Rendering** | DOM (Chromium) | Custom GPU (GPUI/Metal) | Custom GPU (Floem/wgpu) |
| **Text buffer** | Piece table (JS) | Rope/SumTree (Rust) | Rope (Rust) |
| **Syntax** | TextMate regex | Tree-sitter | Tree-sitter |
| **Extensions** | Node.js process | WASI (WebAssembly) | WASI (WebAssembly) |

Both chose: Rust, Rope, Tree-sitter, WASI, custom GPU rendering.

But both also chose to **build everything from scratch** — custom UI frameworks, custom
text rendering, custom input handling. That's years of engineering for IME support,
accessibility, RTL text, and a million edge cases that browsers solved decades ago.

---

## The Tauri Bet: Best of Both

The thesis: **use Rust for everything compute-heavy (text buffer, file system, LSP,
terminal, search, tree-sitter). Use the browser for everything display-heavy (layout,
text rendering, input handling, accessibility, CSS, the entire React ecosystem).**

You get Zed-class backend performance with browser-class UI polish, at the cost of
an IPC boundary between them.

```
┌────────────────────────────────────────────────────────────────────────────┐
│                        SYSTEM WEBVIEW                                      │
│                                                                            │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                     React + Tailwind 4 + shadcn                      │  │
│  │                                                                      │  │
│  │  ┌─────────────┐  ┌────────────────────┐  ┌──────────────────────┐  │  │
│  │  │ File Tree    │  │  CodeMirror 6      │  │  Panel (Terminal,    │  │  │
│  │  │ (virtualized │  │  Editor Surface    │  │   Output, Problems)  │  │  │
│  │  │  tree view)  │  │                    │  │                      │  │  │
│  │  │              │  │  - Syntax via       │  │  xterm.js            │  │  │
│  │  │              │  │    highlights from  │  │  (WebGL renderer)    │  │  │
│  │  │              │  │    Rust backend     │  │                      │  │  │
│  │  │              │  │  - LSP results via  │  │                      │  │  │
│  │  │              │  │    Tauri events     │  │                      │  │  │
│  │  └─────────────┘  └────────────────────┘  └──────────────────────┘  │  │
│  │                                                                      │  │
│  │  Command Palette (shadcn) │ Tabs │ Status Bar │ Breadcrumbs          │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                                                            │
│  macOS: WKWebView (WebKit/JSC)                                             │
│  Windows: WebView2 (Chromium/V8)                                           │
│  Linux: WebKitGTK (WebKit/JSC)                                             │
└────────────────────┬────────────────────────┬──────────────────────────────┘
                     │ Tauri IPC              │ Tauri Events
                     │ (invoke → JSON/raw)    │ (emit → push)
                     ▼                        ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                        RUST BACKEND (Tauri)                                │
│                                                                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Text Engine   │  │ File System  │  │ LSP Manager  │  │ Terminal     │  │
│  │              │  │              │  │              │  │              │  │
│  │ Ropey buffer │  │ ignore crate │  │ Spawns LSP   │  │ portable-pty │  │
│  │ Undo/redo    │  │ notify watch │  │ servers via  │  │ One thread   │  │
│  │ Multi-cursor │  │ memmap2 for  │  │ stdio        │  │ per PTY      │  │
│  │ Selections   │  │ large files  │  │ lsp-types    │  │              │  │
│  │              │  │ .gitignore   │  │ tower-lsp    │  │ Writes to    │  │
│  │ Tree-sitter  │  │ aware        │  │              │  │ xterm.js via │  │
│  │ parsing      │  │              │  │ Forwards     │  │ Tauri events │  │
│  │ (native, not │  │ Project      │  │ diagnostics, │  │              │  │
│  │  WASM)       │  │ indexing via │  │ completions, │  │              │  │
│  │              │  │ rayon        │  │ hover etc.   │  │              │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘  │
│                                                                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Search       │  │ Git          │  │ Extension    │  │ Settings /   │  │
│  │              │  │              │  │ Host         │  │ Config       │  │
│  │ ripgrep-     │  │ git2-rs      │  │              │  │              │  │
│  │ style regex  │  │ libgit2      │  │ WASI runtime │  │ TOML/JSON    │  │
│  │ search       │  │ bindings     │  │ (wasmtime)   │  │ config files │  │
│  │              │  │              │  │              │  │              │  │
│  │ Parallel via │  │ Blame, diff, │  │ Sandboxed    │  │ File-based   │  │
│  │ rayon        │  │ status, log  │  │ extensions   │  │ settings     │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘  │
│                                                                            │
│  tokio async runtime │ rayon for CPU-parallel work │ Multi-threaded        │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Key Architecture Decisions

### 1. CodeMirror 6 for the Editor, Not Monaco

| | Monaco | CodeMirror 6 |
|--|--------|-------------|
| **Bundle** | 5-10MB | ~300KB |
| **Architecture** | Global state, monolithic | Immutable state, facet-based extensions |
| **Mobile** | Poor | First-class |
| **Extensibility** | Limited | Everything is an extension |
| **VS Code coupling** | Extracts VS Code's editor, brings baggage | Independent, designed as a library |
| **Multiple instances** | Problematic (global config) | Clean (each instance is independent) |

CodeMirror 6's facet system is ideal: syntax highlighting, keybindings, themes, LSP
integration are all composable extensions. Sourcegraph switched from Monaco to CodeMirror
and cut JS bundle by 43%. Replit switched and improved mobile retention by 70%.

**You don't use CodeMirror's built-in parser.** The Rust backend runs tree-sitter natively
and pushes syntax highlighting spans to the frontend. CodeMirror just applies them.

### 2. Tree-sitter in Rust, Not WASM

Tree-sitter is a C library with excellent Rust bindings. In a Tauri app, you run it
**natively in the Rust backend**, not compiled to WASM in the WebView. Benefits:

- Full native performance (no WASM overhead)
- Background thread parsing via cheap rope snapshots
- Incremental re-parse on every keystroke (microseconds)
- 200+ language grammars available
- Enables: syntax highlighting, code folding, structural navigation, text objects

**Flow:**
1. User types → CodeMirror sends edit to Rust backend via `invoke`
2. Rust applies edit to Ropey buffer
3. Tree-sitter incrementally re-parses (takes microseconds)
4. Rust computes highlight spans for visible viewport
5. Rust pushes spans to frontend via Tauri event
6. CodeMirror applies highlight decorations

### 3. Ropey for the Text Buffer

The Rust text buffer ecosystem has converged:

| Crate | Speed | Features | Used by |
|-------|-------|----------|---------|
| **Ropey** | 1.8M insertions/sec | Unicode-correct, line indexing, UTF-16 conversion, rope slices | Helix, many editors |
| **JumpRope** | ~3x faster than Ropey | Skip list + gap buffers | Diamond types CRDT |
| **SumTree** (Zed) | Custom, highly optimized | Multi-dimensional indexing, Arc snapshots | Zed only |

**Ropey** is the right choice — mature, well-documented, handles all the Unicode edge
cases (grapheme clusters, CRLF, UTF-16 for LSP interop), provides zero-copy rope slices
for read access. Ropey 2.0 is in beta.

**Why not a piece table (like VS Code)?** Piece tables require O(n) line lookup unless
augmented with a balanced tree — which VS Code did, making it effectively a rope with
extra complexity. Ropes are the simpler, faster choice in Rust.

### 4. LSP Management in Rust

```
React (CodeMirror 6)
    │
    │  invoke("lsp_completion", { file, line, col })
    │  invoke("lsp_hover", { file, line, col })
    │  listen("lsp://diagnostics")
    │  listen("lsp://progress")
    │
    ▼
Rust Backend
    │
    │  Maintains document state (syncs with Ropey buffer)
    │  Translates requests to LSP JSON-RPC
    │  Manages language server lifecycle
    │
    │  stdio (JSON-RPC with Content-Length framing)
    │
    ▼
Language Server Process (rust-analyzer, typescript-language-server, pyright, etc.)
```

Key crates:
- **`lsp-types`** — Rust type definitions for all LSP messages
- **`tower-lsp`** — if you ever need to *implement* an LSP server
- **`tokio::process::Command`** — spawning language servers
- Tauri **sidecar** feature — bundle LSP binaries with the app

### 5. Terminal via portable-pty + xterm.js

```
xterm.js (WebGL renderer) in WebView
    │
    │  invoke("pty_write", { data })     ← user types
    │  listen("pty://output")            ← shell output
    │
    ▼
Rust Backend
    │
    │  portable-pty (from WezTerm project)
    │  One tokio::spawn_blocking thread per PTY
    │
    ▼
System Shell (bash, zsh, PowerShell, etc.)
```

The `tauri-plugin-pty` plugin (v0.1.1, 2025) wraps this pattern. xterm.js with
the WebGL addon handles rendering. Performance-critical path: shell output can be
high-throughput — batch/throttle data sent over IPC.

### 6. File System — All in Rust

| Operation | How |
|-----------|-----|
| **Project scanning** | `ignore::WalkBuilder` (from ripgrep). Respects `.gitignore` automatically. Orders of magnitude faster than Node.js `fs.readdir`. |
| **File watching** | `notify` crate + `notify-debouncer-full`. Debounces event floods. |
| **Large file reading** | `memmap2` — memory-mapped files, no RAM allocation for multi-GB files. |
| **Search** | Ripgrep-style parallel regex search via `grep` crate + `rayon`. |
| **Git** | `git2-rs` (libgit2 bindings) — blame, diff, status, log without shelling out. |

**Never send file contents through Tauri IPC if you can avoid it.** The Rust backend
reads files, applies tree-sitter parsing, extracts viewport data, and sends only what
the frontend needs to display.

### 7. Where WASM Fits (and Where It Doesn't)

In a Tauri app, you already have a Rust backend. So WASM's role is narrow:

| Need | Use WASM? | Use Rust backend? | Why |
|------|-----------|-------------------|-----|
| Syntax highlighting | No | **Yes** — native tree-sitter | Native is ~1.75-2.5x faster than WASM, no bundle bloat |
| Text buffer operations | No | **Yes** — Ropey in Rust | Full native Rust performance + multi-threading |
| File search | No | **Yes** — ripgrep in Rust | Parallel, memory-mapped, fast |
| Image preview processing | Maybe | Maybe | Either works, Rust backend avoids IPC for result |
| Extensions/plugins | **Yes** — WASI sandbox | No | Sandboxed execution of untrusted code |
| Web-only fallback | **Yes** | N/A | If you ever ship a browser-only version |
| Markdown rendering | **Yes** — in Web Worker | Possible | Keeps rendering close to display, avoids IPC round-trip |
| Compute in Web Worker | **Yes** | Alternative | When result is only used in the frontend |

**The main WASM use case: extensions via WASI.**

Both Zed and Lapce chose WASI for their extension model. You embed a WASM runtime
(Wasmtime) in the Rust backend. Extensions are compiled to `.wasm` from any language.
They run sandboxed — can't crash the editor, can't access arbitrary files, can't
phone home without explicit permission. This is the architectural upgrade over VS Code's
"extensions are just Node.js code with full system access."

**The secondary WASM use case: web deployment.**

If you want the editor to also run in a browser (no Tauri), compile the core Rust
logic to WASM and run it in a Web Worker. This gives you a single codebase that works
as both a desktop app and a web app. The Typst Studio project demonstrates this pattern.

---

## The Tech Stack

### Frontend

| Layer | Choice | Why |
|-------|--------|-----|
| **Framework** | React 19 + TypeScript | Ecosystem, tooling, hiring. React Compiler auto-memoizes. |
| **Styling** | Tailwind CSS 4 | CSS-first config (`@theme`), Oxide engine (5x faster builds), zero JS runtime. |
| **Components** | shadcn/ui | Copy-paste, you own the code. Built on Radix (accessible). No hidden deps. |
| **Editor** | CodeMirror 6 | 300KB, immutable state, facet extensions, mobile-ready. |
| **Terminal** | xterm.js + WebGL addon | Battle-tested (VS Code uses it), GPU-accelerated rendering. |
| **Bundler** | Vite | < 50ms HMR, native Tauri integration, WASM support built in. |
| **State** | Zustand or Jotai | Lightweight, no boilerplate. Zustand for global, Jotai for atomic. |
| **Virtualization** | TanStack Virtual | File tree, search results, output panels — all virtualized. |

### Backend (Rust)

| Layer | Choice | Why |
|-------|--------|-----|
| **Framework** | Tauri 2.x | System WebView, 5-10MB binary, ~30MB RAM, ACL security. |
| **Async runtime** | Tokio | Async I/O for IPC, file watching, LSP communication. |
| **Parallelism** | Rayon | CPU-parallel file scanning, search, indexing. |
| **Text buffer** | Ropey | Unicode-correct, line-indexed, rope slices, LSP-ready. |
| **Syntax** | tree-sitter (Rust bindings) | Incremental, error-tolerant, 200+ grammars. |
| **LSP** | lsp-types + tokio::process | Spawn servers via stdio, manage lifecycle. |
| **Terminal** | portable-pty | Cross-platform PTY from WezTerm project. |
| **File watching** | notify + notify-debouncer-full | Cross-platform, debounced, reliable. |
| **File walking** | ignore crate (WalkBuilder) | .gitignore-aware, parallel, from ripgrep. |
| **Search** | grep crate + regex | Ripgrep's core, parallel regex search. |
| **Git** | git2-rs | libgit2 bindings — blame, diff, status, log. |
| **Extensions** | wasmtime (WASI) | Sandboxed extension execution. |
| **Config** | serde + toml/json | File-based settings. |
| **IPC typing** | taurpc | Auto-generates TypeScript types from Rust API definitions. |

### Tailwind 4 + shadcn/ui Notes

**Tailwind 4** (released Jan 2025) is a complete rewrite:
- Oxide engine: 5x faster full builds, 100x faster incremental
- CSS-first config — `tailwind.config.js` is replaced by `@theme` in CSS
- OKLCH colors by default
- No IE11, requires modern CSS (`@property`, `color-mix()`, cascade layers)
- **Tauri concern**: Linux WebKitGTK may lag on modern CSS features. Test on target distros.

**shadcn/ui** is not a library — it's copy-paste components you own:
```bash
npx shadcn@latest init          # wires up project
npx shadcn@latest add button    # copies button.tsx into your project
npx shadcn@latest add dialog    # copies dialog.tsx
npx shadcn@latest add command   # copies command palette component
```
Built on Radix UI (accessible, keyboard-navigable). Full Tailwind v4 support since
Feb 2025. Perfect for an editor — command palette, dialogs, dropdown menus, tabs,
tooltips, context menus are all available as owned components you can customize completely.

---

## Tauri IPC — The Trade-off You're Making

This is the honest part. The IPC boundary is where this architecture pays its tax.

### Measured Performance

| Payload | macOS | Windows |
|---------|-------|---------|
| Small (< 1KB) | Sub-ms | Sub-ms |
| 10MB binary | ~5ms | ~200ms |
| Default serialization | JSON (serde) | JSON (serde) |

### How to Minimize the Tax

1. **Send only viewport data.** Don't send the entire file to the frontend. The Rust
   backend knows what lines are visible. Send highlighted spans for those lines only.

2. **Use Tauri Channels for streaming.** `tauri::ipc::Channel<T>` pushes data from Rust
   to JS with guaranteed ordering — ideal for LSP diagnostics, terminal output, search results.

3. **Use raw payloads for binary data.** Bypass JSON for anything large. Tauri v2
   supports raw bytes and custom serialization (protobuf, etc.).

4. **Batch operations.** Don't invoke once per keystroke. Debounce edits and send batched
   changes.

5. **Use `taurpc` for type safety.** Generates TypeScript types from your Rust API — no
   manual type maintenance, catches mismatches at compile time.

6. **Keep the hot path in Rust.** Typing → buffer update → tree-sitter re-parse →
   highlight computation: all happen in Rust without crossing IPC. Only the final
   "here are the new highlight spans for lines 45-85" message crosses to the frontend.

---

## WebView Differences — The Other Trade-off

| | macOS (WKWebView) | Windows (WebView2) | Linux (WebKitGTK) |
|--|-------------------|--------------------|--------------------|
| **JS engine** | JavaScriptCore | V8 (Chromium) | JavaScriptCore |
| **Updates** | Tied to macOS version | Evergreen (auto) | Tied to distro packages |
| **WebGPU** | macOS 26+ (Tahoe) | Yes (Chromium) | Not enabled by default |
| **WebGL 2** | Yes | Yes | Yes (varies with GPU drivers) |
| **Modern CSS** | Safari 16.4+ | Always current | Depends on distro version |
| **Consistency** | Good (Apple controls) | Good (MS controls) | Unpredictable |

**The Linux problem is real.** Tauri maintainers have acknowledged they "can't 100%
recommend Tauri for Linux" in some cases. WebKitGTK versions vary wildly across distros.
They're exploring Servo and CEF alternatives.

**For an editor, this mostly doesn't matter** — you're rendering text, not pushing CSS
boundaries. CodeMirror 6 + shadcn/ui are battle-tested across WebKit and Chromium.
The risk area is if you want WebGPU for fancy canvas rendering.

---

## What You'd Build vs What Exists

### Scope Comparison

| Feature | VS Code | Zed | This Architecture |
|---------|---------|-----|-------------------|
| Text editing | Piece table (JS) | Rope/SumTree (Rust/GPU) | Ropey (Rust) + CodeMirror 6 (Web) |
| Syntax | TextMate regex | Tree-sitter (native) | Tree-sitter (native Rust) |
| LSP | Extension Host (Node.js) | Built-in (Rust) | Built-in (Rust) |
| Terminal | xterm.js + node-pty | Built-in (native) | xterm.js + portable-pty |
| Extensions | Node.js process | WASI | WASI (wasmtime) |
| UI | DOM (Chromium) | GPU (Metal/DX11) | DOM (system WebView) |
| Git | Extension (JS) | Built-in (Rust) | Built-in (git2-rs) |
| Search | ripgrep (sidecar) | Custom (Rust) | ripgrep crates (Rust) |
| RAM | ~600MB | ~90MB | ~120-180MB (est: 30MB Tauri + WebView) |
| Binary | 300MB+ | ~400MB | ~10-15MB |
| Startup | 1-2s | < 0.5s | < 0.5s |

### What You Get for Free from the Browser

This is the underrated advantage of the Tauri approach:

- **Text rendering**: subpixel antialiasing, ligatures, RTL, CJK, emoji — all free
- **Input handling**: IME composition, dead keys, accessibility — all free
- **Layout**: CSS flexbox/grid for the entire workbench — trivial to implement
- **Animations**: CSS transitions for panels, overlays, notifications
- **DevTools**: inspect your editor UI with Chrome/Safari DevTools during development
- **The entire React ecosystem**: every npm package, every component library

Zed had to build all of this from scratch. Text shaping alone took months. IME support
is still evolving. You skip all of that.

### What You Give Up

- **Input latency**: ~1-5ms additional from WebView IPC vs native rendering
- **Pixel-perfect control**: browser text rendering differs across platforms
- **120fps**: achievable in Zed's custom renderer, harder through a WebView
- **Consistency**: WebView differences across macOS/Windows/Linux

For a code editor (not a game), the 60fps that WebView provides is more than sufficient.
The trade-off is worth it.

---

## Scaffolding the Project

```bash
# Create Tauri + React + TypeScript project
npm create tauri-app@latest my-editor -- --template react-ts

# Add Tailwind 4
cd my-editor
npm install tailwindcss @tailwindcss/vite

# Add shadcn/ui
npx shadcn@latest init
npx shadcn@latest add command dialog tabs context-menu tooltip

# Add editor dependencies
npm install @codemirror/state @codemirror/view @codemirror/language
npm install @xterm/xterm @xterm/addon-webgl

# Rust-side dependencies (in src-tauri/Cargo.toml):
# ropey, tree-sitter, lsp-types, portable-pty, notify,
# ignore, git2, serde, tokio, rayon, wasmtime
```

### Project Structure

```
my-editor/
├── src/                          # React frontend
│   ├── components/
│   │   ├── ui/                   # shadcn components
│   │   ├── editor/               # CodeMirror wrapper + extensions
│   │   ├── terminal/             # xterm.js wrapper
│   │   ├── file-tree/            # Virtualized file tree
│   │   ├── panels/               # Problems, Output, Search results
│   │   └── command-palette/      # shadcn Command component
│   ├── hooks/
│   │   ├── use-tauri-invoke.ts   # Typed IPC wrapper
│   │   ├── use-tauri-event.ts    # Event listener hooks
│   │   └── use-editor-state.ts   # Editor state management
│   ├── stores/                   # Zustand stores
│   ├── lib/
│   │   ├── codemirror/           # CM6 extensions (highlights, LSP, etc.)
│   │   └── ipc/                  # Tauri IPC type definitions
│   ├── app.css                   # Tailwind 4 config via @theme
│   └── App.tsx
├── src-tauri/                    # Rust backend
│   ├── src/
│   │   ├── main.rs
│   │   ├── commands/             # Tauri invoke handlers
│   │   │   ├── editor.rs         # Buffer operations
│   │   │   ├── lsp.rs            # LSP management
│   │   │   ├── terminal.rs       # PTY management
│   │   │   ├── filesystem.rs     # File operations
│   │   │   ├── search.rs         # Project search
│   │   │   └── git.rs            # Git operations
│   │   ├── engine/
│   │   │   ├── buffer.rs         # Ropey text buffer
│   │   │   ├── syntax.rs         # Tree-sitter integration
│   │   │   ├── workspace.rs      # Multi-file state
│   │   │   └── lsp_client.rs     # LSP client implementation
│   │   └── extensions/
│   │       └── wasi_host.rs      # WASI extension runtime
│   ├── Cargo.toml
│   ├── capabilities/             # Tauri ACL permissions
│   └── tauri.conf.json
└── package.json
```

---

## The Roadmap (If You Were to Build This)

### Phase 1: Core Editor
- [ ] Tauri + React + Tailwind 4 + shadcn scaffold
- [ ] CodeMirror 6 editor surface
- [ ] Ropey text buffer in Rust backend
- [ ] Tree-sitter syntax highlighting (push to frontend)
- [ ] File open/save via Rust backend
- [ ] Basic file tree (virtualized)

### Phase 2: Intelligence
- [ ] LSP client in Rust — completions, diagnostics, hover, go-to-definition
- [ ] Forward LSP results to CodeMirror via Tauri events
- [ ] Multi-file workspace state
- [ ] Project-wide search (ripgrep crates)

### Phase 3: Terminal + Git
- [ ] xterm.js + portable-pty integration
- [ ] Git status, diff, blame via git2-rs
- [ ] File watching via notify

### Phase 4: Extensions
- [ ] WASI runtime (wasmtime) in Rust backend
- [ ] Extension API surface (define what extensions can do)
- [ ] Extension marketplace / registry

### Phase 5: Polish
- [ ] Command palette
- [ ] Settings UI
- [ ] Themes (CodeMirror + Tailwind CSS variables)
- [ ] Auto-updater (Tauri updater plugin)
- [ ] Multi-window support

---

## Honest Assessment

**This architecture makes sense when:**
- You want 80% of Zed's performance with 20% of the engineering effort
- You value the React/web ecosystem (npm packages, CSS, DevTools, hiring)
- You want a desktop app that could also work as a web app
- You're comfortable with Rust for the backend
- 60fps is good enough (it is for a code editor)

**This architecture is wrong when:**
- You need 120fps rendering (game-level)
- You need pixel-perfect rendering consistency across all platforms
- You're targeting Linux primarily (WebKitGTK issues)
- You want to match Zed's keystroke-to-pixel latency exactly

**The realistic comparison:**
- VS Code: ~600MB RAM, 1-2s startup, extension ecosystem
- This: ~120-180MB RAM, < 0.5s startup, WASI extension model, 10MB binary
- Zed: ~90MB RAM, < 0.5s startup, custom everything, 400MB binary

You're trading ~30-90MB of RAM overhead (vs Zed) for the entire web platform. That's
a good trade for most teams.
