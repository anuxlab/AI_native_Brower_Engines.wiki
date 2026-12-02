# Building an Optimized Engine — Strategies, Steps, Tools

*How would you make an agent-optimized browser using what already exists? This chapter lays out five strategies, a decision procedure, the concrete steps and tools, and a **working toy engine** we built and measured against our own fixtures.*

## 1. Five strategies, from cheap to ambitious

```mermaid
flowchart TD
    Q{What is the bottleneck?}
    Q -->|startup / memory per session| A[A. Tune and pool Chromium]
    Q -->|identity / fingerprint surface| B[B. Fork Chromium or Firefox<br/>shallow patches]
    Q -->|per-session cost AND real rendering| C[C. Embed an existing alternative engine<br/>Servo · OS WebView]
    Q -->|10x density, JS+DOM only| D[D. Assemble an agent-native engine<br/>from open components]
    Q -->|research / independence| E[E. From scratch]
    A --> A1[headless shell · warm pools · context reuse]
    B --> B1[embedder-level patches; rebase monthly]
    C --> C1[servo-fetch · Browserr · Navette pattern]
    D --> D1[Lightpanda · Obscura · Moli · Kitesurf pattern]
```

| | Strategy | Typical gain | Engineering effort | Main risk |
|---|---|---|---|---|
| **A** | Tune & pool Chromium | modest density gain | days | still ≈50–80 MB marginal per worker (our data) |
| **B** | Fork Chromium/Firefox, shallow patches | identity / features | weeks + permanent rebase | maintenance ([cost model](Why-Chromium-Gets-Forked)) |
| **C** | Embed Servo or the OS WebView | lighter than Chromium | weeks | engine maturity; sandbox model |
| **D** | Assemble from components (parser + V8 + Stylo/Taffy + CDP) | ≈30× memory (Lightpanda, measured) | months, small team | Web API long tail ([Why So Few](Why-So-Few-Engines)) |
| **E** | From scratch | independence | years | everything |

## 2. Strategy A in practice: squeeze Chromium first

Before building anything, capture the cheap wins — they set the baseline any new engine must beat.

```bash
# Standard Chromium switches
chromium --headless=new --disable-gpu --no-first-run --no-default-browser-check \
         --disable-dev-shm-usage --remote-debugging-port=9222 about:blank
```

- **Reuse browser contexts** instead of launching processes per task.
- **Pool and recycle**: keep N warm browsers; recycle after M pages to bound leaks (our 1,000-session churn: ≈190 ms per fresh context).
- **Block heavy subresources** (images, fonts, media) at the network layer.
- Prefer the **headless shell** when you do not need headed behaviour ([docs](https://developer.chrome.com/blog/chrome-headless-shell)).

## 3. Strategy B in practice: building a Chromium fork

```bash
# Outline only — follow the official checkout & build docs for your platform
fetch --nohooks chromium && cd src && gclient sync
gn gen out/Agent --args='is_debug=false is_component_build=false symbol_level=0'
autoninja -C out/Agent headless_shell
```

Official guidance: [get the code](https://www.chromium.org/developers/how-tos/get-the-code/) and [design documents](https://www.chromium.org/developers/design-documents/). Keep patches **behind the content/embedder layer** and attach a test (WPT + this ladder) to each.

## 4. Strategy D in practice: assemble an agent-native engine

### 4.1 Component map

| Need | Pick (examples) | Notes |
|---|---|---|
| HTTP/TLS | libcurl, hyper/reqwest | **TLS stack = network fingerprint** ([Anti-Bot](Anti-Bot-and-Fingerprinting)) |
| HTML parse | [html5ever](https://github.com/servo/html5ever), [parse5](https://github.com/inikulin/parse5) | spec-conformant |
| DOM | own arena-allocated tree or jsdom-style | the *binding layer* is the real work |
| JS | V8 ([rusty_v8](https://github.com/denoland/rusty_v8) / [deno_core](https://github.com/denoland/deno_core)), [Boa](https://github.com/boa-dev/boa), QuickJS | V8 = JIT speed; Boa = portability (Wasm) |
| CSS | [Stylo](https://github.com/servo/stylo), lightningcss | needed if scripts read computed style |
| Layout | [Taffy](https://github.com/DioxusLabs/taffy), [Blitz](https://github.com/DioxusLabs/blitz) | *on demand* (Moli's approach) |
| Raster | [Vello](https://github.com/linebender/vello) | screenshots only |
| Protocol | CDP (WebSocket + JSON), optional MCP | [Protocols](Protocols-CDP-BiDi-MCP) |
| Oracle | [WPT](https://wpt.fyi) + this ladder | measure honestly |

### 4.2 Milestones with acceptance gates (reuse this wiki's ladder)

| Milestone | Deliverable | Gate |
|---|---|---|
| M0 | fetch + parse + serialise HTML | L1 100 % |
| M1 | JS runtime + timers + `fetch`/XHR + modules | L2 ≥ 90 % |
| M2 | DOM events, forms, history API, observers | L3 ≥ 85 % |
| M3 | CDP front end compatible with Puppeteer/Playwright | boots under both drivers |
| M4 | shadow DOM, iframes, workers, canvas (or documented absence) | explicit support matrix |
| M5 | on-demand layout + screenshots | element geometry, hit-testing |
| M6 | hardening: limits, SSRF guard, crash isolation | L6 ramps, no hangs |
| M7 | identity: UA/TLS coherence policy | L5 probe, documented stance |

## 5. A working toy: 48 lines of "engine"

To make the architecture tangible we built a minimal agent-native engine: **fetch → HTML5 parse → DOM → run page scripts → answer a CDP-shaped protocol**, using jsdom (parse5 plus a JavaScript DOM) as the component box. No layout, no paint, one process.

```js
// toy-engine.mjs — a ~60-line "agent-native engine": fetch → parse (HTML5) → DOM → run page JS → answer CDP.
// No layout, no paint, no compositor, one process. Educational, not production.
import { WebSocketServer } from 'ws';
import jsdom from 'jsdom';
const { JSDOM } = jsdom;

const wss = new WebSocketServer({ port: 9333 });
const targets = new Map();                     // targetId -> JSDOM instance
let nextId = 1;

wss.on('connection', (ws) => {
  ws.on('message', async (raw) => {
    const { id, method, params = {} } = JSON.parse(raw);
    const reply = (result = {}) => ws.send(JSON.stringify({ id, result }));
    const fail = (message) => ws.send(JSON.stringify({ id, error: { code: -32000, message } }));
    try {
      switch (method) {
        case 'Browser.getVersion':
          return reply({ product: 'ToyEngine/0.1', userAgent: 'ToyEngine/0.1', protocolVersion: '1.3' });
        case 'Target.createTarget': {
          const targetId = `T${nextId++}`;
          targets.set(targetId, null);
          return reply({ targetId });
        }
        case 'Page.navigate': {                // params: { targetId, url }  (flattened for brevity)
          const dom = await JSDOM.fromURL(params.url, {
            runScripts: 'dangerously', resources: 'usable', pretendToBeVisual: true });
          await new Promise((r) => dom.window.addEventListener('load', r));   // DOMContentLoaded + subresources
          targets.set(params.targetId, dom);
          return reply({ frameId: params.targetId });
        }
        case 'Runtime.evaluate': {             // params: { targetId, expression }
          const dom = targets.get(params.targetId);
          const value = dom.window.eval(params.expression);
          return reply({ result: { type: typeof value, value } });
        }
        case 'DOM.getOuterHTML': {
          const dom = targets.get(params.targetId);
          return reply({ outerHTML: dom.window.document.documentElement.outerHTML });
        }
        case 'Target.closeTarget':
          targets.get(params.targetId)?.window.close(); targets.delete(params.targetId); return reply({ success: true });
        default: return fail(`'${method}' wasn't found`);
      }
    } catch (e) { fail(String(e.message)); }
  });
});
console.log('ToyEngine CDP on ws://127.0.0.1:9333');
```

We drove it with a short client against the *same fixture pages used in the experiments* (sandbox run, 16 pages):

| Fixture page | Toy-engine result |
|---|---|
| `/static/basic`, `/js/inline`, `/js/timer`, `/js/xhr` | ✅ pass |
| `/js/storage`, `/js/iframe`, `/js/microtask`, `/js/websocket` | ✅ pass |
| `/js/fetch`, `/js/module` | ❌ pending — jsdom has no `fetch`; ES modules not executed |
| `/js/crypto` | ❌ pending — no `crypto.subtle` |
| `/js/worker` | ❌ `Worker is not defined` |
| `/js/canvas` | ❌ no 2D context without a native canvas package |
| `/js/layout` | ❌ `0×0` — **no layout** |
| `/js/encoding-apis` | ❌ `structuredClone is not defined` |
| `/ui/shadow-open` | ❌ pending |

**8 of 16 pass**, and the failure pattern is the pattern of the real engines: *DOM, timers, XHR, storage work; layout, canvas, workers and newer Web APIs do not.* That is the "long tail" made visible — and the exact list a real project closes milestone by milestone. (Navigation itself took ≈85 ms; the ≈0.5 s per page in the log is the client's fixed settle delay.)

> [!TIP]
> Run it: `npm i jsdom ws && node toy-engine.mjs`, connect any WebSocket client, send `Target.createTarget`, then `Page.navigate` with `{"targetId":"T1","url":"http://127.0.0.1:4173/js/inline"}`. Real CDP clients such as Puppeteer need far more of the protocol — sessions, flattened targets, lifecycle events — which is why production engines spend most of their protocol effort there.

## 6. Rust sketch of the same idea (not compiled here)

```rust
// Cargo.toml: html5ever, markup5ever_rcdom, v8 (rusty_v8), tokio, tokio-tungstenite, reqwest
// 1. reqwest::get(url) -> bytes            (network)
// 2. html5ever::parse_document(...)        (HTML5 tokenizer + tree builder -> DOM)
// 3. v8::Isolate::new(..); install host objects: document, window, console, setTimeout, fetch
// 4. for each <script>: compile + run      (page behaviour)
// 5. drain microtasks; run timers until idle or deadline   (event-loop semantics!)
// 6. serialise DOM -> HTML / Markdown / AX-like JSON        (agent observation)
// 7. tokio-tungstenite: speak CDP (Target.*, Page.*, Runtime.*, DOM.*, Input.*)
```

Step 5 is where subtle bugs live (microtask vs timer ordering, idle detection); step 7 is where Puppeteer/Playwright compatibility is won or lost.

## 7. Testing and measuring an engine you build

1. **Conformance:** run relevant [WPT](https://web-platform-tests.org/running-tests/) directories (`dom/`, `html/webappapis/`, `fetch/`, `shadow-dom/`). Cloudflare reports **215,000+ passing WPT tests** for Kitesurf ([blog](https://blog.cloudflare.com/kitesurf)).
2. **Behavioural ladder:** this project's L0–L6 as the *agent-relevance* suite.
3. **Differential testing:** run every page in Chromium and in your engine; diff the *post-load DOM* (not pixels).
4. **Profiling:** `perf`, `heaptrack` for memory, [Perfetto](https://perfetto.dev/) for tracing; sample PSS over the process tree as our harness does.
5. **Fuzzing & safety:** the engine ingests hostile input — fuzz the parser and bindings; keep an SSRF guard ([Security and Trust](Security-and-Trust)).

## 8. Decision checklist

- Need **iframes, canvas, workers, WebGL, video**? → stay on Chromium/Servo/WebView (A–C).
- Cost dominated by **per-session overhead**, pages DOM/JS-light? → D.
- Need **TLS/identity parity with Chrome**? → A or B; D engines need explicit work ([JA4 results](Results-Stealth-and-Fingerprints)).
- **Serverless/edge** deployment (no process spawning)? → Kitesurf-style isolate design.

## 9. Check your understanding

<details><summary><b>Q1.</b> Why does the toy engine pass iframe tests that Lightpanda fails?</summary>

jsdom implements same-origin iframes inside its DOM implementation; Lightpanda's own DOM/browsing-context model does not (yet). "Supported features" is an implementation decision, not a law of the architecture.
</details>

<details><summary><b>Q2.</b> What is the hardest part of making an engine Puppeteer-compatible?</summary>

Faithfully implementing CDP *session and target semantics* and *event ordering* (`Target.attachedToTarget`, lifecycle events), more than individual commands.
</details>

<details><summary><b>Q3.</b> Which strategy for a 10,000-sessions/hour fetch-and-extract service on server-rendered sites?</summary>

D (or an existing D-class engine): per-session overhead dominates and pages are simple; keep Chromium as a fallback for pages the light engine fails on.
</details>

<details><summary><b>Q4.</b> Why make identity (UA/TLS) an explicit design decision?</summary>

Network and JS identity are observable by every site; an honest engine (`Lightpanda/1.0`) and one imitating Chrome make different transparency/compatibility trade-offs.
</details>

## References
- Chromium — get the code — <https://www.chromium.org/developers/how-tos/get-the-code/> · design documents — <https://www.chromium.org/developers/design-documents/>
- Chrome headless shell — <https://developer.chrome.com/blog/chrome-headless-shell>
- html5ever — <https://github.com/servo/html5ever> · rusty_v8 — <https://github.com/denoland/rusty_v8> · deno_core — <https://github.com/denoland/deno_core> · Boa — <https://github.com/boa-dev/boa>
- Stylo — <https://github.com/servo/stylo> · Taffy — <https://github.com/DioxusLabs/taffy> · Blitz — <https://github.com/DioxusLabs/blitz> · Vello — <https://github.com/linebender/vello>
- Web Platform Tests — <https://web-platform-tests.org/running-tests/> · <https://wpt.fyi>
- Cloudflare — Kitesurf — <https://blog.cloudflare.com/kitesurf> · jsdom — <https://github.com/jsdom/jsdom>
