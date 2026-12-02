# Browser Engine Fundamentals

*Prerequisite for everything that follows: what a browser engine actually does, stage by stage, and which stages an AI agent can live without.*

## 1. From URL to pixels

A browser engine turns bytes into an interactive document. For a human, the last step (pixels) is the point; for an agent, the *document state* is.

```mermaid
flowchart LR
    U[URL] --> N[Network<br/>DNS · TLS · HTTP]
    N --> P[HTML parser<br/>tokenizer + tree builder]
    P --> D[DOM]
    N --> C[CSS parser] --> S[Style engine<br/>cascade → computed style]
    D --> S
    D --> J[JavaScript engine<br/>+ Web APIs]
    J -->|mutates| D
    S --> L[Layout<br/>box tree & geometry]
    L --> PA[Paint<br/>display lists]
    PA --> CO[Composite · raster · GPU]
    CO --> PX[(Pixels)]
    D -. agent reads .-> AG[(Agent: HTML · AX tree · Markdown)]
    J -. agent acts .-> AG
```

The dotted lines are the whole point of this wiki: *an agent consumes the DOM/JS side and mostly ignores the layout → paint → composite side.* Our measurements ([Speed and Memory](Results-Speed-and-Memory)) show what removing the right-hand half is worth.

Google's four-part walkthrough [*Inside look at modern web browser*](https://developer.chrome.com/blog/inside-browser-part1) is the standard accessible reference for the browser-process / renderer-process split and the navigation path ([part 2](https://developer.chrome.com/blog/inside-browser-part2), [part 3](https://developer.chrome.com/blog/inside-browser-part3), [part 4](https://developer.chrome.com/blog/inside-browser-part4)).

## 2. Stage by stage

### 2.1 Network
DNS → TCP/QUIC → TLS → HTTP/1.1, 2 or 3. For agents this layer matters twice: **correctness** (redirects, cookies, content-encoding, charsets — our L1 tests) and **identity** (the TLS ClientHello and HTTP/2 settings are fingerprintable — [Anti-Bot](Anti-Bot-and-Fingerprinting)).

### 2.2 HTML parsing
The [HTML Standard's parsing chapter](https://html.spec.whatwg.org/multipage/parsing.html) defines a state-machine **tokenizer** and a **tree construction** algorithm so that *every* input, however malformed, yields the same DOM in every conforming engine. That determinism is why independent engines can share parsers: Servo's [`html5ever`](https://github.com/servo/html5ever) is reused by Lightpanda and Moli-class engines, while [`parse5`](https://github.com/inikulin/parse5) serves JavaScript tooling such as jsdom.

### 2.3 DOM
The [DOM Standard](https://dom.spec.whatwg.org/) specifies node trees, events, mutation observation and **shadow trees**. Shadow DOM matters for agents: `element.innerText` follows the light tree, so text inside shadow roots needs a deep walker or the accessibility tree — the bug that invalidated several of our own tests ([Threats to Validity](Threats-to-Validity-and-Lessons)).

### 2.4 Style
For each element the engine resolves the **cascade** (origin, importance, specificity $(a,b,c)$, order) into *computed style*. Mozilla's **Stylo** (from Servo) made this parallel with work-stealing ([Mozilla Hacks](https://hacks.mozilla.org/2017/08/inside-a-super-fast-css-engine-quantum-css-aka-stylo/)); it is now reused outside Firefox — Moli and Kitesurf both build on it ([Moli](Moli), [Kitesurf](Kitesurf)).

### 2.5 Layout
Layout computes geometry. For a block-level, non-replaced element in normal flow, CSS 2.2 requires ([§10.3.3](https://www.w3.org/TR/CSS22/visudet.html#blockwidth)):

$$
m_l+b_l+p_l+w+p_r+b_r+m_r \;=\; W_{\text{containing block}}
$$

with margins $m$, borders $b$, paddings $p$ and content width $w$; if over-constrained, `margin-right` is adjusted. Flexbox and grid add iterative constraint resolution on top. Layout is the first stage an agent *can* skip — until it needs `getBoundingClientRect`, hit-testing for clicks, or `IntersectionObserver` (which needs geometry). This is exactly Moli's *"layout on demand"* design ([Moli](Moli)).

### 2.6 Paint, raster, composite
Paint records draw commands; raster turns them into pixels (GPU or CPU); the compositor assembles layers and handles scrolling/animation off the main thread. In Chromium this is the long tail of [RenderingNG's 12 stages](https://developer.chrome.com/docs/chromium/renderingng-architecture) and a separate GPU (*Viz*) process. **None of it is needed to read a page.**

### 2.7 JavaScript engine
Modern engines tier their execution. V8 interprets bytecode with *Ignition* and optimises hot code with *TurboFan* ([V8 blog](https://v8.dev/blog/launching-ignition-and-turbofan)); JavaScriptCore uses four tiers; SpiderMonkey uses baseline + Warp. The engine is **not** the browser: Web APIs (`fetch`, `setTimeout`, DOM, `Worker`, `crypto.subtle`) are *host objects* each embedder must implement. Our busy-loop ramp (1.0× between Chromium and Lightpanda) shows that two engines sharing V8 have the same raw compute speed; everything that differs lives in the embedder.

### 2.8 The event loop
The [HTML event-loop model](https://html.spec.whatwg.org/multipage/webappapis.html#event-loops) runs one **task** at a time, drains **microtasks** (promises) after each task, and only then may run a *rendering opportunity*. Our L2 fixture verifies it:

```js
const order = [];
setTimeout(() => order.push('macro'), 0);        // task queue
Promise.resolve().then(() => order.push('micro')); // microtask queue
order.push('sync');
// → ['sync', 'micro', 'macro']
```

Engines that get this order wrong break frameworks silently (React batching, Vue's `nextTick`).

## 3. A cost model for page load

$$
T_{\text{page}}=T_{\text{net}}+T_{\text{parse}}+T_{\text{script}}+\underbrace{T_{\text{style}}+T_{\text{layout}}+T_{\text{paint}}+T_{\text{raster}}}_{\text{skippable for pure agent reading}}+T_{\text{session}}
$$

where $T_{\text{session}}$ is per-session set-up (process, context, IPC). An agent-native engine sets the underbraced term to ≈ 0 and shrinks $T_{\text{session}}$. In our data: $T_{\text{session}}$ dominates small pages (190 ms vs 7 ms per Chromium/Lightpanda session) while $T_{\text{script}}$ is identical (busy loop 1.0×).

## 4. What an agent needs vs. what a human needs

| Capability | Human | Agent | Needs layout? | Needs GPU? |
|---|:-:|:-:|:-:|:-:|
| Read text, links, forms | ✅ | ✅ | no | no |
| Run page JavaScript | ✅ | ✅ | no | no |
| Click an element | ✅ | ✅ | **yes** (hit-test) *or* synthetic `el.click()` | no |
| Infinite scroll | ✅ | ✅ | **yes** (observers need geometry) | no |
| Screenshot for a vision model | ✅ | sometimes | yes | optional (CPU raster) |
| Video, WebGL, canvas pixels | ✅ | rarely | yes | often |
| Accessibility tree | assistive tech | ✅ ideal observation | partially | no |

## 5. Hands-on: build a DOM in ten lines

```python
from html.parser import HTMLParser          # stdlib; not spec-compliant, but shows the idea

class Dom(HTMLParser):
    def __init__(self): super().__init__(); self.stack=[("#root",[])]
    def handle_starttag(self, tag, attrs): self.stack.append((tag,[]))
    def handle_data(self, d):
        if d.strip(): self.stack[-1][1].append(d.strip())
    def handle_endtag(self, tag):
        node = self.stack.pop(); self.stack[-1][1].append(node)

d = Dom(); d.feed("<h1>Arena</h1><p>Hello <b>agent</b></p>"); print(d.stack[0][1])
# [('h1', ['Arena']), ('p', ['Hello', ('b', ['agent'])])]
```

A conforming parser such as `html5ever` additionally implements the spec's error recovery (e.g. implied `<tbody>`, foster parenting) — which is why you reuse one rather than write one ([Building an Optimized Engine](Building-an-Optimized-Engine)).

## 6. Check your understanding

<details><summary><b>Q1.</b> Which rendering stages can an agent-native engine skip, and which agent actions force one of them back?</summary>

It can skip paint, raster and compositing, and defer layout. Actions needing geometry — native clicks (hit testing), `IntersectionObserver`-driven infinite scroll, element screenshots, `getBoundingClientRect` — force layout (Moli computes it *on demand*; Lightpanda approximates it).
</details>

<details><summary><b>Q2.</b> Why does `Promise.then` run before `setTimeout(0)`?</summary>

Microtasks are drained at the end of the current task, before the next task is taken from the queue.
</details>

<details><summary><b>Q3.</b> Two engines both embed V8. List three things that can still differ.</summary>

Web API coverage (`Worker`, `fetch` limits, canvas), the networking and TLS stack, and the rendering/layout pipeline. V8 supplies only ECMAScript plus a hooks API.
</details>

<details><summary><b>Q4.</b> Why is a shared HTML parser realistic but a shared layout engine harder?</summary>

Parsing is a closed, deterministic algorithm with a conformance suite; layout depends on style, fonts, text shaping and many interacting specs, and is entangled with the engine's data structures.
</details>

## References
- Mariko Kosaka, *Inside look at modern web browser (parts 1–4)* — <https://developer.chrome.com/blog/inside-browser-part1>
- Chrome for Developers, *RenderingNG architecture* — <https://developer.chrome.com/docs/chromium/renderingng-architecture>
- WHATWG HTML Standard — <https://html.spec.whatwg.org/> · DOM Standard — <https://dom.spec.whatwg.org/>
- W3C CSS 2.2, *Visual formatting model details* — <https://www.w3.org/TR/CSS22/visudet.html>
- V8 — *Launching Ignition and TurboFan* — <https://v8.dev/blog/launching-ignition-and-turbofan>
- Mozilla Hacks — *Inside a super fast CSS engine: Quantum CSS (Stylo)* — <https://hacks.mozilla.org/2017/08/inside-a-super-fast-css-engine-quantum-css-aka-stylo/>
- html5ever — <https://github.com/servo/html5ever> · parse5 — <https://github.com/inikulin/parse5>
