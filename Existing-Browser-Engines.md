# Existing Browser Engines — Lineage and Architecture

> **Short version.** Three engines serve essentially all consumer browsing — **Blink**, **WebKit**, **Gecko** — and two newer ones (**Servo**, **Ladybird**) are the independent challengers. Everything in [Part III](AI-Native-Engines-Landscape) is either a *reduction* of one of these, a *recombination* of their open components, or a *from-scratch* implementation of the agent-relevant subset.

## 1. Family tree

```mermaid
flowchart TD
    KHTML["KHTML (KDE, 1998–)"] --> WebKit["WebKit (Apple, 2001–)<br/>WebCore + JavaScriptCore"]
    WebKit --> Blink["Blink (Google fork, 2013–)<br/>+ V8"]
    Netscape["Netscape Gecko (1998–)"] --> Gecko["Gecko (Mozilla)<br/>+ SpiderMonkey"]
    Presto["Presto (Opera) — retired 2013"] -. moved to .-> Blink
    EdgeHTML["Trident / EdgeHTML (Microsoft) — retired 2018–19"] -. moved to .-> Blink
    Servo["Servo (Mozilla Research, Rust, 2012–)"] -- "Stylo + WebRender ship in Firefox" --> Gecko
    Servo --> ServoEmb["servo-fetch · servo-agent · Browserr · Verso"]
    Serenity["SerenityOS LibWeb/LibJS"] --> Ladybird["Ladybird (from scratch)"]
    Blink --> Forks["Chrome · Edge · Brave · Opera · Electron · CEF · Android WebView · Comet · Atlas"]
    Blink --> HS["headless_shell · Browserbase-style cloud fleets"]
    NewGen["Agent-native engines"] --> LP["Lightpanda (Zig+V8, own DOM)"]
    NewGen --> OB["Obscura (Rust+V8)"]
    NewGen --> MO["Moli (Rust+V8+Stylo)"]
    NewGen --> KS["Kitesurf (Blitz+Stylo+Boa+V8 isolates)"]
```

Sources for lineage: [WebKit](https://en.wikipedia.org/wiki/WebKit) and [Blink](https://en.wikipedia.org/wiki/Blink_(browser_engine)) histories; Microsoft's [announcement](https://blogs.windows.com/windowsexperience/2018/12/06/microsoft-edge-making-the-web-better-through-more-open-source-collaboration/) that Edge would move to Chromium; the [Ladybird project](https://github.com/LadybirdBrowser/ladybird); [Servo](https://servo.org/).

## 2. Engine-by-engine

### 2.1 Blink (Chromium)
*Rendering:* the **RenderingNG** pipeline — a 12-stage path from animation to draw split over the renderer's main thread, its compositor threads and the **Viz** (GPU) process ([architecture doc](https://developer.chrome.com/docs/chromium/renderingng-architecture)). *JS:* V8 (Ignition + TurboFan). *Graphics:* Skia over GPU APIs. *Security:* a multi-process model with **Site Isolation** — cross-site frames live in different renderer processes ([Reis et al., USENIX Security 2019](https://www.usenix.org/conference/usenixsecurity19/presentation/reis)). *Automation:* the **Chrome DevTools Protocol** ([spec](https://chromedevtools.github.io/devtools-protocol/)).

![Chromium process model](images/fig-chromium-process-model.png)
<sub>Figure 10 — Chromium's process architecture (roles per the RenderingNG docs). In our headless CI run an idle instance already had ≈25 processes and ≈0.7 GB PSS.</sub>

### 2.2 WebKit
Apple's fork of KHTML; **WebCore** (layout/DOM) + **JavaScriptCore** (four-tier JIT: LLInt, Baseline, DFG, FTL — see [*Speculation in JavaScriptCore*](https://webkit.org/blog/10308/speculation-in-javascriptcore/)). WebKit2 splits UI, Web content, Network and GPU into separate processes. Embeddable via `WKWebView` (Apple) and **WebKitGTK/WPE** (Linux) — the engine Navette drives through the OS WebView ([Navette](Navette)).

### 2.3 Gecko (Firefox)
Mozilla's engine with **SpiderMonkey**. Project Quantum brought Servo components in: **Stylo** (parallel CSS) and **WebRender** (GPU-first renderer) — [Stylo](https://hacks.mozilla.org/2017/08/inside-a-super-fast-css-engine-quantum-css-aka-stylo/), [WebRender](https://hacks.mozilla.org/2017/10/the-whole-web-at-maximum-fps-how-webrender-gets-rid-of-jank/). **Fission** added per-site process isolation ([Mozilla Hacks](https://hacks.mozilla.org/2021/05/introducing-firefox-new-site-isolation-security-architecture/)).

### 2.4 Servo
A Rust engine started at Mozilla Research to explore **parallelism** and memory safety; its components (html5ever, Stylo, WebRender, `url`) are reused everywhere. Today it is community-driven and embeddable ([servo.org](https://servo.org/)); agent tools such as servo-fetch, servo-agent and Browserr wrap it ([Servo-Based Agents](Servo-Based-Agents)).

### 2.5 Ladybird
A **from-scratch** engine (LibWeb, LibJS, LibGfx…) that grew out of SerenityOS; presented to the W3C as "a new, independent browser engine" ([W3C talk](https://www.w3.org/events/meetings/8e1ca708-fdbf-4264-a79b-4c953fa85248); [repo](https://github.com/LadybirdBrowser/ladybird)). Not yet an agent runtime.

### 2.6 Agent-native engines (this wiki's subject)
Reductions or recombinations aimed at *driving* pages, not *showing* them — see [Landscape and Taxonomy](AI-Native-Engines-Landscape).

## 3. Side-by-side

| | Blink | WebKit | Gecko | Servo | Ladybird |
|---|---|---|---|---|---|
| Language | C++ | C++ (+Swift/Obj-C glue) | C++ / Rust | **Rust** | C++ (Swift/Rust adoption in progress) |
| JS engine | V8 | JavaScriptCore | SpiderMonkey | SpiderMonkey | LibJS (own) |
| Style engine | Blink style | WebCore style | **Stylo** (Rust, parallel) | **Stylo** | own |
| Graphics | Skia · GPU (Viz) | CoreGraphics / GPU process | **WebRender** | WebRender | Skia (via LibGfx) |
| Process model | multi-process + Site Isolation | multi-process (WebKit2) | multi-process + Fission | embedder-defined | multi-process |
| Embedding | content layer · CEF · Electron · WebView | WKWebView · WebKitGTK · WPE | GeckoView | Servo embedding API | own browser UI |
| Automation | **CDP** (native) | WebDriver / WebKit inspector | WebDriver + BiDi | WebDriver | WebDriver (early) |

<sub>Facts in this table are summarised from the engines' own documentation; treat individual cells (especially Ladybird's, which change rapidly) as dated.</sub>

## 4. Architectural patterns that recur

1. **Multi-process for security and stability.** Isolation boundaries follow *sites* (Chromium, Firefox) — excellent for humans visiting untrusted pages; costly for agents opening thousands of sessions.
2. **Pipeline stages on separate threads** (main, compositor, raster) to keep scrolling smooth.
3. **A separate GPU process** to contain driver bugs and share rendering across tabs.
4. **A protocol for tooling** (CDP, WebDriver/BiDi) — the hook that agents exploit ([Protocols](Protocols-CDP-BiDi-MCP)).

Agent-native engines *keep (4), simplify (3), (2) and often (1)*.

## 5. Check your understanding

<details><summary><b>Q1.</b> Why do so many browsers share Blink?</summary>

Chromium is open-source, well-maintained, embeddable (content layer, CEF, Electron) and defines the de-facto web-compatibility target, so reusing it is cheaper than building an engine. See [Why Chromium Gets Forked](Why-Chromium-Gets-Forked).
</details>

<details><summary><b>Q2.</b> Which Servo-born components run inside Firefox?</summary>

Stylo (parallel CSS engine) and WebRender (GPU renderer), shipped via Project Quantum.
</details>

<details><summary><b>Q3.</b> What is Site Isolation, and why is it expensive for agent fleets?</summary>

Each site gets its own renderer process so a compromised page cannot read another site's memory. Each isolated session therefore spawns several OS processes — the origin of Chromium's ≈53–79 MB marginal cost per worker in our crawl.
</details>

## References
- Chrome — RenderingNG architecture — <https://developer.chrome.com/docs/chromium/renderingng-architecture>
- Reis et al., *Site Isolation: Process Separation for Web Sites within the Browser*, USENIX Security 2019 — <https://www.usenix.org/conference/usenixsecurity19/presentation/reis>
- WebKit blog — *Speculation in JavaScriptCore* — <https://webkit.org/blog/10308/speculation-in-javascriptcore/>
- Mozilla Hacks — Stylo, WebRender, Fission (links above)
- Servo — <https://servo.org/> · Ladybird — <https://github.com/LadybirdBrowser/ladybird> · W3C talk — <https://www.w3.org/events/meetings/8e1ca708-fdbf-4264-a79b-4c953fa85248>
- Microsoft, *Microsoft Edge: Making the web better through more open source collaboration* (2018) — <https://blogs.windows.com/windowsexperience/2018/12/06/microsoft-edge-making-the-web-better-through-more-open-source-collaboration/>
