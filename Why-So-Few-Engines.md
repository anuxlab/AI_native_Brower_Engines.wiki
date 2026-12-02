# Why So Few Browser Engines Exist

## 1. The observation

Dozens of rendering engines existed in the 2000s (Trident, Gecko, KHTML/WebKit, Presto, Tasman, NetFront…). Today almost all consumer browsing runs on three: **Blink, WebKit, Gecko**. Two engines (Presto 2013, EdgeHTML 2018–19) were *retired by well-resourced companies* in favour of Blink ([Microsoft's announcement](https://blogs.windows.com/windowsexperience/2018/12/06/microsoft-edge-making-the-web-better-through-more-open-source-collaboration/)). That is the strongest evidence that maintaining an engine is hard even with a large budget.

## 2. Scale: a sense of the code

![Engine size](images/fig-engine-size.png)
<sub>Figure 11 — Lines of code and files per engine as of 1 Sep 2024, from a slide in the Ladybird presentation to the W3C ([source](https://www.w3.org/events/meetings/8e1ca708-fdbf-4264-a79b-4c953fa85248)). Chromium ≈ 14.9 M lines in ≈ 63.8 k files; Ladybird ≈ 0.31 M. Servo's figure counts Rust files only.</sub>

Counting lines is crude, yet the order of magnitude is stable: a full engine is **millions** of lines. By contrast, the agent-native engines in this wiki are small *because they do less* (and reuse shared components): Navette is a Rust binary of well under a few megabytes — the title of its [write-up](https://dev.to/slabb/594-kb-to-orbit-a-browser-for-ai-agents-with-no-chromium-attached-1odg) cites 594 KB — because it delegates rendering to the OS WebView.

## 3. Why it is so hard — the nine barriers

| # | Barrier | Why it bites | Typical mitigation |
|---|---|---|---|
| 1 | **Specification surface** | HTML, DOM, CSS (dozens of modules), ECMAScript, Fetch, WebSockets, WebRTC, WebGPU, WebAssembly, Service Workers… all evolving. The [Web Platform Tests](https://wpt.fyi) suite tracks hundreds of thousands of assertions. | scope to a subset; use WPT as oracle |
| 2 | **Bug-for-bug compatibility** | Sites depend on quirks, not just standards; engines must reproduce *de facto* behaviour. | long-tail triage by traffic |
| 3 | **JIT engineering** | High-performance JavaScript needs tiered compilers, GC and sandboxing: a team-decades problem. | embed V8/SpiderMonkey/JSC; or interpret (QuickJS, Boa) |
| 4 | **Text, fonts, i18n, accessibility** | Bidi, shaping (HarfBuzz), complex scripts, IME, screen readers. | reuse libraries |
| 5 | **Graphics across platforms** | GPU drivers, colour management, compositing, video. | Skia/WebRender; or software raster |
| 6 | **Security** | Sandboxing, Site Isolation ([paper](https://www.usenix.org/conference/usenixsecurity19/presentation/reis)), constant vulnerability response — a continuous operational commitment. | reuse hardened engines; restrict threat model |
| 7 | **Media & legal** | Codecs, DRM (EME), patent licensing. | omit |
| 8 | **Ecosystem** | DevTools, extensions, enterprise policy, auto-update, crash reporting. | CDP compat instead of own tools |
| 9 | **Economics** | A browser must be funded for decades; revenue (search defaults, platform control) rarely accrues to an engine alone. | non-profit/foundation or product-driven |

## 4. A simple model of the "compatibility long tail"

Let $C(E)$ be the share of real-world page behaviour an engine reproduces as a function of engineering effort $E$. Empirically, the first features pay off quickly and the last ones very slowly — a **power-law tail**. An illustrative (not fitted) form:

$$
C(E)=1-\Bigl(1+\frac{E}{E_0}\Bigr)^{-\alpha},\qquad 0<\alpha<1,
$$

so the marginal return $dC/dE=\frac{\alpha}{E_0}\bigl(1+E/E_0\bigr)^{-\alpha-1}$ decays slowly: to go from 90 % to 99 % compatibility costs more than reaching 90 % did. A human-facing engine must pay the whole tail; an agent-native engine can **stop earlier on the curve** because its target is a *task-relevant subset* (our L2/L3 ladder, not all of WPT). That is the economic reason these engines can exist at all.

## 5. What changed: the assembly strategy

New engines are not 15-million-line efforts because the web platform now has **reusable parts**:

```mermaid
flowchart LR
    subgraph Reusable[Open, reusable components]
      H[html5ever · parse5<br/>HTML parsing]
      V[V8 via rusty_v8 / deno_core · Boa · QuickJS]
      S[Stylo · lightningcss<br/>CSS]
      T[Taffy · Blitz<br/>layout]
      G[Vello · Skia<br/>raster]
      N[libcurl · hyper · reqwest]
      W[WPT<br/>conformance oracle]
    end
    Reusable --> E[New agent-native engine<br/>+ CDP / MCP front end]
```

[Lightpanda](https://github.com/lightpanda-io/browser) names V8, libcurl and html5ever; [Kitesurf](https://blog.cloudflare.com/kitesurf) uses Blitz, Stylo and Boa; [Moli](https://github.com/lexmount/moli) combines V8 with Servo's Stylo. The expensive parts (parsing, JS, style) are borrowed; the new work is the **DOM binding layer, Web API coverage, and the protocol front end**.

## 6. Why the survivors are the survivors

| Engine | Sustained by |
|---|---|
| Blink | Google (Chrome), plus Microsoft, Samsung, Intel and others contributing |
| WebKit | Apple (Safari, platform control) |
| Gecko | Mozilla (largely search-partnership revenue) |
| Servo | community / foundation; components reused by Firefox |
| Ladybird | non-profit donations (see the [project](https://ladybird.org/)) |

(Funding statements are summarised from public project descriptions; consult each project for current details.)

## 7. Implications for AI-native engines

1. **Target subset, declare it, measure it.** A subset engine is honest only if its unsupported features are documented and tested (we found Lightpanda's gaps in minutes with a ladder).
2. **Reuse CDP.** Re-implementing DevTools tooling is unaffordable; speaking CDP gives Puppeteer/Playwright for free.
3. **Expect a compat tax.** Sites target Chrome; every deviation (UA string, TLS stack, missing API) risks refusals — see [Anti-Bot](Anti-Bot-and-Fingerprinting).

## 8. Check your understanding

<details><summary><b>Q1.</b> Why did Microsoft retire EdgeHTML despite its resources?</summary>

Per Microsoft's own announcement the goal was better web compatibility for customers and less fragmentation for developers; sites were being built and tested against Chromium's behaviour, so tracking the de-facto standard cost more than it returned.
</details>

<details><summary><b>Q2.</b> What does the power-law tail imply for agent engines?</summary>

They can reach "good enough for tasks" far earlier on the curve than a general browser; the cost is a hard cap on the sites they handle (iframes, canvas, workers in Lightpanda's case).
</details>

<details><summary><b>Q3.</b> Name three components a new engine can borrow instead of writing.</summary>

An HTML parser (html5ever), a JavaScript engine (V8/Boa/QuickJS) and a CSS engine (Stylo); also layout (Taffy/Blitz) and rasterisation (Vello/Skia).
</details>

## References
- Ladybird talk, W3C — <https://www.w3.org/events/meetings/8e1ca708-fdbf-4264-a79b-4c953fa85248>
- Microsoft Edge/Chromium announcement — <https://blogs.windows.com/windowsexperience/2018/12/06/microsoft-edge-making-the-web-better-through-more-open-source-collaboration/>
- Web Platform Tests dashboard — <https://wpt.fyi>
- Reis et al. (Site Isolation) — <https://www.usenix.org/conference/usenixsecurity19/presentation/reis>
- Cloudflare — *Introducing Kitesurf* — <https://blog.cloudflare.com/kitesurf>
- Lightpanda — <https://github.com/lightpanda-io/browser> · Moli — <https://github.com/lexmount/moli> · Navette write-up — <https://dev.to/slabb/594-kb-to-orbit-a-browser-for-ai-agents-with-no-chromium-attached-1odg>
