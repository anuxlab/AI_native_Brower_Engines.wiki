# Kitesurf (Cloudflare)

> **One line.** A stateless, agent-first browser that runs **entirely on Cloudflare Workers** — page scripts execute inside **V8 isolates**, parsing/CSS come from **Blitz and Stylo** compiled to WebAssembly, and clients connect over **CDP**.
> **Announcement:** <https://blog.cloudflare.com/kitesurf> · **Docs:** <https://developers.cloudflare.com/browser-run/kitesurf/> · **Open-source notice:** <https://developers.cloudflare.com/changelog/post/2026-11-12-kitesurf-open-source/> · **Repo:** <https://github.com/cloudflare/kitesurf>

![Kitesurf architecture](images/fig-kitesurf-arch.png)
<sub>Figure 12 — Components as described in the announcement.</sub>

## 1. Why Cloudflare built it

The announcement argues that Chromium "was built for humans": agents do not need tabs, themes, extensions or pixel-perfect 60 fps scrolling; they need token-efficient structured content, scalability and low cost, and they face a different **threat model** (prompt injection, tool safety). Memory and compute make a dedicated Chromium per agent too expensive. The post credits [Obscura](Obscura) as an inspiration and describes iterating against the Web Platform Tests ([blog](https://blog.cloudflare.com/kitesurf)).

## 2. Architecture

```mermaid
flowchart LR
    CL[Puppeteer · Playwright · chrome-devtools-mcp] -- "CDP WebSocket / REST" --> EN[Engine Worker<br/>public face · session state]
    EN -- RPC --> PS[PageScript isolate<br/>one per page / OOPIF<br/>Blitz + Stylo parse · page JS & Wasm in V8]
    PS -. "eval()" .-> BO[Boa JS in Wasm]
    EN -- "renderFrame() RPC" --> PR[PageRenderer Worker<br/>blitz-paint · Parley → PNG/PDF]
    EN --> SO[SandboxOutbound]
    PS --> SO
    SO -- "only network exit" --> WEB[(Origins)]
```

| Component | Role (per the announcement) |
|---|---|
| **Engine** | The only public-facing component: CDP WebSocket + HTTP REST, a test landing page, and **the only stateful part** (session state). |
| **PageScript** | A long-lived **Dynamic Worker isolate per page or out-of-process iframe**, with a clean `globalThis` and DOM; HTML/CSS parsed with parts of **Blitz** and **Stylo**; every `<script>` and `.wasm` runs in the same isolate. `eval` is unavailable in Workers, so **Boa JS** (a Rust ECMAScript engine) handles occasional evals. |
| **PageRenderer** | Stateless; fetches the scene from PageScript, loads fonts/images from static assets, rasterises with **blitz-paint** (text shaping via Parley) and returns PNG/JPEG/PDF over Workers RPC. Killable and retryable. |
| **SandboxOutbound** | The *only* component allowed to touch the network (enforced by Dynamic Workers): enforces CORS, injects browser-shaped headers, filters responses, keeps **one cookie jar per page**; policy failures return 403. |

**Design rules stated up front:** tests first (WPT as goalposts plus multi-step Puppeteer comparisons against Chromium with rendering diffs); native Rust compiled directly to Wasm via wasm-bindgen; *any failure degrades to a blank frame, never a dead session*; every page load is untrusted input and every session starts fresh; stateless wherever possible.

## 3. Vendor-reported numbers (not reproduced by us)

- **215,000+ WPT tests passing** at announcement, growing by hundreds weekly; strong coverage of the agent-relevant areas (CSS, DOM, HTML, selection, SVG, XHR).
- Medians of five Browser Run quick-action runs over a 14-URL corpus, against a **warm-pool Chromium**:

| Metric | Kitesurf | Chromium | Relative |
|---|---:|---:|---|
| CPU — screenshot | 380 ms | 1,173 ms | 3.1× less |
| CPU — HTML extraction | 229 ms | 877 ms | 3.8× less |
| Memory — screenshot | 57.8 MiB | 271.0 MiB | 4.7× less |
| Memory — HTML extraction | 39.4 MiB | 273.7 MiB | 7.0× less |
| Wall time — screenshot | 1,148 ms | 637 ms | **1.8× slower** |
| Wall time — HTML extraction | 820 ms | 472 ms | **1.7× slower** |

The authors are explicit that Chromium wins the stopwatch (a warm JIT beats a cold software renderer) while Kitesurf wins **CPU and memory — "the things that actually drive your bill"** by 3–7×. That is the *same trade* we measured for Lightpanda, now from a serverless angle.

## 4. What it cannot do (per Cloudflare)

Video playback, **WebGL**, bot-challenge handshakes that require **real TLS fingerprints**, and long authenticated sessions that need persistent state — use Chromium-backed Browser Run for those. Rendering fidelity for screenshots/PDF and CDP coverage are listed as ongoing work (a *subset* of CDP is implemented).

## 5. Using it

On Cloudflare, the announcement describes selecting Kitesurf with a `browser=kitesurf` parameter on the Browser Run CDP endpoint or Quick Actions URL — e.g. via `chrome-devtools-mcp` with a `--wsEndpoint` (check the docs for current availability and pricing). Locally the repository documents a `wrangler dev` workflow; the changelog notes that running on Cloudflare uses Dynamic Workers and that local development is possible ([changelog](https://developers.cloudflare.com/changelog/post/2026-11-12-kitesurf-open-source/)).

## 6. What happened in our experiment

The `kitesurf` job started the variant `pnpm run dev` and then **produced no results file** (the log has only the start line). Likely contributors: a long Bazel/Wasm build inside a single 60-minute job and the dependence on Workers local-dev features. We therefore report **no measurements** for Kitesurf. Because it runs on Workers it is also a prime candidate for the **public-fixtures** approach ([Next Steps](Achievements-Gaps-and-Next-Steps)): Browser Run could drive it against hosted pages without any local build.

## 7. Why it matters beyond Cloudflare

1. It shows the **assembly strategy at scale**: borrowed Blitz/Stylo/Boa + new isolation and RPC architecture ([Building an Optimized Engine](Building-an-Optimized-Engine)).
2. It reframes **per-session isolation** as an *infrastructure* feature (Workers isolates) instead of an OS-process feature (Chromium Site Isolation).
3. It is built to a **security-first threat model**, anticipating prompt injection ([Security and Trust](Security-and-Trust)).

## 8. Check your understanding

<details><summary><b>Q1.</b> Why does Kitesurf need Boa if page scripts already run in V8?</summary>

Workers do not allow native `eval`/`new Function` for security reasons, and a separate isolate would not share `globalThis`; Boa (an ECMAScript engine compiled to Wasm) runs the occasional `eval` inside the same isolate.
</details>

<details><summary><b>Q2.</b> Why can the PageRenderer be killed and retried freely?</summary>

It is stateless (only a disposable cache); the Engine can relaunch it on any failed or stuck RPC, making each render request self-contained.
</details>

<details><summary><b>Q3.</b> Kitesurf is 1.7–1.8× <i>slower</i> in wall time yet "cheaper". Explain.</summary>

Cost scales with CPU-seconds and memory-seconds, not elapsed time; at 3–7× less CPU/memory per task, more sessions fit per unit of infrastructure, even if each takes longer.
</details>

## References
- Cloudflare Blog — *Introducing Kitesurf* — <https://blog.cloudflare.com/kitesurf>
- Cloudflare Docs — Kitesurf — <https://developers.cloudflare.com/browser-run/kitesurf/> · changelog — <https://developers.cloudflare.com/changelog/post/2026-11-12-kitesurf-open-source/> · repo — <https://github.com/cloudflare/kitesurf>
- Blitz — <https://github.com/DioxusLabs/blitz> · Stylo — <https://github.com/servo/stylo> · Boa — <https://github.com/boa-dev/boa>
- Web Platform Tests — <https://github.com/web-platform-tests/wpt>
- Cloudflare Workers security model (isolation) — <https://developers.cloudflare.com/workers/reference/security-model/>
