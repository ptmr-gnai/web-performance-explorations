# Table Stakes: React Web App Optimization in 2026

> What every React app should be doing today — focused on chat + canvas applications.

---

## The Short Version

If you're building a React app in 2026 and you're not doing these things, you're leaving
performance on the table. This isn't "nice to have" — this is the baseline.

| Layer | Table Stakes | Why It Matters |
|-------|-------------|----------------|
| Compiler | React Compiler v1.0 | Auto-memoizes at build time. Stop hand-writing `useMemo`/`useCallback`. |
| Architecture | Server Components (if using Next.js) | Zero-JS for non-interactive parts. 20-40% smaller bundles. |
| Rendering | `useTransition` / `useDeferredValue` | Keeps input at 60fps while expensive renders happen in background. |
| Threading | Web Workers + Comlink | Offload markdown parsing, search, image processing off main thread. |
| Canvas | OffscreenCanvas in a Worker | Canvas rendering loop never competes with React for the main thread. |
| Lists | Virtual scrolling (TanStack Virtual) | Render 100 DOM nodes instead of 10,000. |
| Bundling | Code splitting + tree shaking + lazy loading | Ship only what's needed for the current view. |
| Profiling | DevTools Performance panel | You can't optimize what you don't measure. |

---

## 1. React Compiler v1.0 — Auto-Memoization

**Status**: Stable since October 2025. Battle-tested at Meta (Quest Store).

The React Compiler is a build-time Babel plugin that automatically inserts memoization.
It understands data flow and mutability better than you do — it can memoize values after
early returns (impossible with manual `useMemo`).

### What it replaces
- `useMemo` — the compiler does this automatically
- `useCallback` — the compiler does this automatically
- `React.memo` — the compiler does this automatically

### What you still need
- `useMemo`/`useCallback` as **escape hatches** when the compiler can't analyze a pattern
- `'use memo'` / `'use no memo'` directives for fine-grained control

### Setup

```js
// vite.config.js
import react from '@vitejs/plugin-react';

export default {
  plugins: [
    react({
      babel: {
        plugins: ['babel-plugin-react-compiler'],
      },
    }),
  ],
};
```

```js
// next.config.js
module.exports = {
  experimental: {
    reactCompiler: true,
  },
};
```

### Results at Meta
- Initial loads improved up to **12%**
- Specific interactions became **2.5x faster**
- Memory usage stayed neutral

### Compatibility
Works with **React 17+**. Integrates with Vite, Next.js, Expo, Rsbuild.

**Bottom line**: enable it. Stop thinking about memoization.

---

## 2. Concurrent Rendering — The 60fps Primitives

React's concurrent features let you tell React: "this update is not urgent — don't
drop frames over it."

### `useTransition` — wrap the state update

```jsx
const [isPending, startTransition] = useTransition();

function handleSearch(query) {
  setInputValue(query);                    // Urgent: update input NOW
  startTransition(() => {
    setFilteredResults(expensiveFilter(query));  // Non-urgent: can be interrupted
  });
}

return (
  <>
    <input value={inputValue} onChange={e => handleSearch(e.target.value)} />
    {isPending ? <Spinner /> : <ResultsList results={filteredResults} />}
  </>
);
```

**How it works**: state updates inside `startTransition` are interruptible. If the user
types while React is rendering the filtered results, React **aborts** the in-progress
render and starts over with the new value. Input stays at 60fps.

### `useDeferredValue` — wrap a consumed value

```jsx
function SearchResults({ query }) {
  const deferredQuery = useDeferredValue(query);
  // deferredQuery lags behind `query` during rapid updates
  const results = useMemo(() => expensiveFilter(deferredQuery), [deferredQuery]);
  return <ResultsList results={results} />;
}
```

**When to use which**:
- `useTransition`: you control the state setter
- `useDeferredValue`: the value comes from a parent/prop you can't control

### Real results
Teams report render times dropping **45% to ~15ms average** after wrapping expensive
updates in `useTransition`.

**Caveat**: these are a **last resort**, not a first instinct. Prefer fixing the root
cause (virtualization, offloading to workers, pagination) before wrapping things in
transitions.

---

## 3. Web Workers — Off-Main-Thread Everything

This is the single biggest unlock most React apps are missing. JavaScript is
single-threaded, but your CPU has 8+ cores. Use them.

### The mental model

```
┌─────────────────────────────────┐
│          MAIN THREAD            │
│  React rendering                │
│  DOM updates                    │
│  Event handling                 │
│  CSS/layout/paint               │
│  ← MUST stay here               │
└──────────┬──────────────────────┘
           │ postMessage
           │ (or Comlink RPC)
           ▼
┌─────────────────────────────────┐     ┌─────────────────────────────────┐
│       COMPUTE WORKER            │     │       CANVAS WORKER             │
│  Markdown parsing               │     │  OffscreenCanvas rendering      │
│  Syntax highlighting            │     │  Hit testing (Flatbush/RBush)   │
│  Message search/filter          │     │  Spatial indexing               │
│  JSON serialization             │     │  requestAnimationFrame loop     │
│  Undo/redo state                │     │  Image processing               │
│  Encryption/compression         │     │                                 │
└─────────────────────────────────┘     └─────────────────────────────────┘
```

### What to offload (for a chat + canvas app)

| Task | Why offload | Expected savings |
|------|------------|-----------------|
| Markdown → HTML | Parsing + syntax highlighting can take 5-50ms per message | Frees main thread entirely |
| Search across messages | Filtering 10K+ messages blocks React render | Keep corpus in worker, query it |
| Image thumbnails | Resize/crop can take 50-500ms | Use `createImageBitmap()` in worker |
| Canvas rendering | rAF loop competes with React | OffscreenCanvas runs independently |
| Hit testing | Spatial queries on complex scenes | Flatbush index in worker |
| Undo/redo snapshots | Deep cloning large state | Worker owns history stack |
| Save/load serialization | Large document JSON encode/decode | Transfer ArrayBuffer back |

### Comlink — make workers feel like async functions

```js
// worker.js
import { expose } from 'comlink';

const api = {
  parseMarkdown(source) {
    // expensive work
    return htmlResult;
  },
  searchMessages(corpus, query) {
    // expensive work
    return matchingIds;
  },
};

expose(api);
```

```jsx
// React component
import { wrap } from 'comlink';
import { useEffect, useRef } from 'react';

function useComputeWorker() {
  const workerRef = useRef(null);
  const apiRef = useRef(null);

  useEffect(() => {
    const worker = new Worker(
      new URL('./worker.js', import.meta.url),
      { type: 'module' }
    );
    workerRef.current = worker;
    apiRef.current = wrap(worker);
    return () => worker.terminate();
  }, []);

  return apiRef;
}

// Usage
function ChatMessage({ markdown }) {
  const api = useComputeWorker();
  const [html, setHtml] = useState('');

  useEffect(() => {
    api.current?.parseMarkdown(markdown).then(setHtml);
  }, [markdown]);

  return <div dangerouslySetInnerHTML={{ __html: html }} />;
}
```

### postMessage overhead — know the numbers

| Payload | Time (Chrome) | Verdict |
|---------|--------------|---------|
| < 100 KB | < 3ms | Safe for 60fps |
| 100 KB – 1 MB | 3-15ms | Borderline |
| 1-10 MB | 15-150ms | Use Transferable objects |
| 32 MB structured clone | ~302ms | Unacceptable |
| 32 MB Transferable | ~6.6ms | Fine (zero-copy) |

**Rule of thumb**: under 100KB, just `postMessage`. Over that, use `Transferable`
objects (ArrayBuffer, ImageBitmap) for zero-copy transfer.

```js
// Transferable — zero copy, sender loses access
const buffer = new ArrayBuffer(1024 * 1024);
worker.postMessage({ buffer }, [buffer]);
// buffer.byteLength === 0 now (neutered)
```

---

## 4. OffscreenCanvas — Canvas That Never Blocks React

**Browser support**: all modern browsers since 2023 (Chrome 69+, Firefox 106+, Safari 16.4+).

This is the architecture for your canvas app:

### Main thread (React)

```jsx
function CanvasApp() {
  const canvasRef = useRef(null);
  const workerRef = useRef(null);

  useEffect(() => {
    const offscreen = canvasRef.current.transferControlToOffscreen();
    const worker = new Worker(
      new URL('./canvas-worker.js', import.meta.url),
      { type: 'module' }
    );
    worker.postMessage({ canvas: offscreen }, [offscreen]);
    workerRef.current = worker;

    return () => worker.terminate();
  }, []);

  // Forward pointer events to worker
  const handlePointerMove = useCallback((e) => {
    workerRef.current?.postMessage({
      type: 'pointermove',
      x: e.nativeEvent.offsetX,
      y: e.nativeEvent.offsetY,
    });
  }, []);

  return (
    <canvas
      ref={canvasRef}
      width={1920}
      height={1080}
      onPointerMove={handlePointerMove}
      onPointerDown={handlePointerDown}
      onPointerUp={handlePointerUp}
    />
  );
}
```

### Canvas worker

```js
// canvas-worker.js
let ctx;

self.onmessage = (e) => {
  if (e.data.canvas) {
    const canvas = e.data.canvas;
    ctx = canvas.getContext('2d');
    requestAnimationFrame(render);
    return;
  }

  // Handle forwarded events
  if (e.data.type === 'pointermove') {
    handlePointerMove(e.data.x, e.data.y);
  }
};

function render() {
  // This runs at 60fps INDEPENDENTLY of React
  ctx.clearRect(0, 0, ctx.canvas.width, ctx.canvas.height);
  drawScene(ctx);
  requestAnimationFrame(render);
}
```

### Why this matters
- React can re-render the chat panel, run `useTransition`, do whatever it wants
- Canvas keeps painting at 60fps because it's on a different thread
- Even if React takes 50ms to render a big message list, canvas doesn't skip a frame

### Libraries with OffscreenCanvas support

| Library | Support | Best for |
|---------|---------|----------|
| **PixiJS v8** | Built-in `WebWorkerAdapter` | High-perf 2D (sprites, particles) |
| **Three.js** | Works with `react-three-offscreen` | 3D scenes |
| **Konva.js** | Manual setup (monkeypatch) | 2D interactive editors |
| Raw Canvas 2D | Native | Full control |

---

## 5. Virtual Scrolling — Don't Render What You Can't See

A chat app with 10,000 messages should render ~20 DOM nodes, not 10,000.

### TanStack Virtual (recommended)

```jsx
import { useVirtualizer } from '@tanstack/react-virtual';

function MessageList({ messages }) {
  const parentRef = useRef(null);

  const virtualizer = useVirtualizer({
    count: messages.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 80,  // estimated row height
    overscan: 5,             // render 5 extra above/below viewport
  });

  return (
    <div ref={parentRef} style={{ height: '100vh', overflow: 'auto' }}>
      <div style={{ height: virtualizer.getTotalSize(), position: 'relative' }}>
        {virtualizer.getVirtualItems().map((virtualItem) => (
          <div
            key={virtualItem.key}
            style={{
              position: 'absolute',
              top: 0,
              transform: `translateY(${virtualItem.start}px)`,
              width: '100%',
            }}
            ref={virtualizer.measureElement}  // dynamic height measurement
          >
            <ChatMessage message={messages[virtualItem.index]} />
          </div>
        ))}
      </div>
    </div>
  );
}
```

### Why TanStack Virtual over alternatives
- **Headless** — you own the markup and styles
- **Dynamic heights** — `measureElement` ref handles variable message sizes
- **~10-15KB** gzipped
- **Multi-framework** — works in Vue, Solid, Svelte too

### Alternatives
- **react-window**: simpler API, smaller bundle, but less flexible for dynamic heights
- **React Virtuoso**: automatic dynamic heights, built-in infinite scroll, zero config

---

## 6. Bundle Optimization — Ship Less JavaScript

### The bundler (2026)

| Bundler | When to use |
|---------|------------|
| **Vite** | Greenfield React projects. < 50ms HMR. Uses Rollup (moving to Rolldown) for production. |
| **Turbopack** | Next.js projects. 5-10x faster than Webpack. |
| **Rspack** | Migrating from Webpack. Drop-in replacement, 5-10x faster. |
| **Webpack** | Already working? Don't rewrite. But know it's the slow path. |

### Code splitting (table stakes)

```jsx
// Route-level splitting
const ChatView = React.lazy(() => import('./ChatView'));
const CanvasView = React.lazy(() => import('./CanvasView'));

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <Routes>
        <Route path="/chat" element={<ChatView />} />
        <Route path="/canvas" element={<CanvasView />} />
      </Routes>
    </Suspense>
  );
}
```

### Tree shaking (table stakes)
- Use ES module imports: `import { debounce } from 'lodash-es'` not `import _ from 'lodash'`
- Set `"sideEffects": false` in `package.json`
- Regularly run bundle analysis (`rollup-plugin-visualizer` for Vite, `webpack-bundle-analyzer`)

### Lazy loading (table stakes)
- Images: `<img loading="lazy" />`
- Heavy components: `React.lazy()`
- Below-fold content: Intersection Observer

---

## 7. Profiling — The Non-Negotiable

You can't optimize what you don't measure.

### Chrome DevTools Performance Panel
1. Record a session during typical use (typing in chat, drawing on canvas)
2. Look at the flame chart — any yellow block > 16ms is a dropped frame
3. Identify the expensive functions
4. Fix the top offender. Repeat.

### React DevTools Profiler
1. Record a commit session
2. Look at which components re-render and how long each takes
3. Flamegraph view shows the render tree with timing

### Key metrics to track

| Metric | Target | Tool |
|--------|--------|------|
| INP (Interaction to Next Paint) | < 200ms | Lighthouse, web-vitals |
| Long tasks (> 50ms) | 0 during interaction | Performance panel |
| Frame rate during canvas interaction | 60fps | `performance.mark/measure`, rAF timing |
| JS heap size | Stable (no leaks) | Memory panel |
| Total bundle size | < 200KB initial JS | Bundle analyzer |

### performance.measure for custom metrics

```js
performance.mark('search-start');
const results = await worker.search(query);
performance.mark('search-end');
performance.measure('search-duration', 'search-start', 'search-end');
```

---

## 8. The Architecture for Chat + Canvas at 60fps

Putting it all together:

```
┌──────────────────────────────────────────────────────────────────────┐
│                         MAIN THREAD                                  │
│                                                                      │
│  ┌──────────────────┐  ┌────────────────────────────────────────┐   │
│  │   React Tree      │  │   <canvas> element                     │   │
│  │                    │  │   (transferred to worker on mount)     │   │
│  │  ┌──────────────┐ │  │                                        │   │
│  │  │ Chat Panel    │ │  │   Forwards pointer/keyboard events    │   │
│  │  │ (virtualized) │ │  │   to canvas worker via postMessage    │   │
│  │  │              │ │  │                                        │   │
│  │  │ useTransition │ │  │                                        │   │
│  │  │ for search    │ │  │                                        │   │
│  │  └──────────────┘ │  └────────────────────────────────────────┘   │
│  │                    │                                              │
│  │  ┌──────────────┐ │                                              │
│  │  │ Toolbar/UI    │ │                                              │
│  │  └──────────────┘ │                                              │
│  └──────────────────┘                                                │
│                                                                      │
│  Only: DOM, React renders, event capture, CSS/layout/paint           │
└──────────────┬──────────────────────────────┬────────────────────────┘
               │                              │
               │ Comlink RPC                  │ postMessage (events)
               ▼                              ▼
┌──────────────────────────┐   ┌──────────────────────────────────────┐
│     COMPUTE WORKER       │   │         CANVAS WORKER                │
│                          │   │                                      │
│  • Markdown → HTML       │   │  • OffscreenCanvas rendering         │
│  • Syntax highlighting   │   │  • Own requestAnimationFrame loop    │
│  • Message search index  │   │  • Flatbush spatial index            │
│  • Undo/redo history     │   │  • Hit testing                       │
│  • Document serialize    │   │  • Shape transforms                  │
│  • Image thumbnails      │   │  • Viewport management               │
│                          │   │                                      │
│  Keeps message corpus    │   │  Renders at 60fps independently      │
│  in memory — queries     │   │  of React                            │
│  return result IDs only  │   │                                      │
└──────────────────────────┘   └──────────────────────────────────────┘
```

### Key principles
1. **Main thread is a thin coordinator** — captures events, renders React UI, forwards work
2. **Canvas worker owns the render loop** — 60fps guaranteed regardless of React activity
3. **Compute worker owns heavy processing** — markdown, search, serialization never touch main thread
4. **Communication is async** — Comlink makes it feel synchronous but it's always `postMessage` underneath
5. **React Compiler handles memoization** — you don't think about it
6. **`useTransition` handles render priority** — search results update without blocking typing
7. **Virtual scrolling handles long lists** — 10K messages render as 20 DOM nodes

### This is not Figma-level complexity
Figma uses WASM (C++ compiled via Emscripten), a custom rendering engine, and heavy
SharedArrayBuffer usage. But for a chat + canvas app that isn't a full vector editor,
the Web Workers + OffscreenCanvas architecture above gets you very far with standard
web APIs.

When you hit limits:
- **WASM** for compute-heavy algorithms (image filters, compression, path operations)
- **WebGPU compute shaders** for massively parallel work (ML inference, physics)
- **SharedArrayBuffer** for zero-copy shared state between threads (advanced)

---

## Checklist

### Immediate (do today)
- [ ] Enable React Compiler (`babel-plugin-react-compiler`)
- [ ] Add virtual scrolling to message lists
- [ ] Set up code splitting for routes
- [ ] Run bundle analyzer — find and fix the big imports

### Next (this sprint)
- [ ] Create a compute worker for markdown/syntax highlighting
- [ ] Move canvas rendering to OffscreenCanvas in a worker
- [ ] Wrap expensive search/filter in `useTransition`
- [ ] Set up `performance.mark/measure` for key operations

### Later (when you need it)
- [ ] Add spatial indexing (Flatbush) in canvas worker for hit testing
- [ ] Move undo/redo state management to a worker
- [ ] Explore WASM for specific compute bottlenecks
- [ ] Investigate WebGPU for GPU-accelerated operations

---

## Key Numbers to Remember

| Thing | Number |
|-------|--------|
| Frame budget at 60fps | **16.67ms** |
| Frame budget at 120fps | **8.33ms** |
| Target JS execution per frame | **< 10ms** |
| `postMessage` safe up to | **~100 KB** |
| `Transferable` 32MB transfer | **~6.6ms** (vs 302ms for structured clone) |
| React Compiler performance gain (Meta) | **up to 2.5x** on interactions |
| OffscreenCanvas support | **All browsers since 2023** |
| `scheduler.yield()` support | Chrome 129+, Firefox 142+, **no Safari** |
