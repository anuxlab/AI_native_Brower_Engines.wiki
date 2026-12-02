# Lightpanda

> **One line.** A headless browser written from scratch in **Zig** around **V8**, for machines rather than people — no rendering pipeline, one process, CDP front end.
> **Repo:** <https://github.com/lightpanda-io/browser> · **Site:** <https://lightpanda.io>

![Lightpanda architecture](images/fig-lightpanda-arch.png)

## 1. Architecture

From the project README: Lightpanda is **not** a fork of Chromium, Blink or WebKit; it is written in **Zig** and uses **V8** for JavaScript, **libcurl** for networking and **html5ever** for HTML parsing, exposes a **CDP** server so Playwright, Puppeteer and chromedp can drive it, and is tested against Web Platform Tests ([README](https://github.com/lightpanda-io/browser)).

```mermaid
flowchart LR
    C[Puppeteer / Playwright / chromedp] -- CDP over WebSocket --> S[CDP server]
    S --> B[Browser · Targets · Contexts]
    B --> D[DOM + Web APIs in Zig]
    D <--> V[V8]
    D --> P[html5ever parser]
    B --> N[libcurl loader]
```

Design consequences (inferred from architecture, confirmed in our data):

| Choice | Consequence we measured |
|---|---|
| No style→layout→paint→raster pipeline, no GPU/compositor | ≈5× faster on tiny pages; 21 MB idle footprint |
| Single process, many "targets" | 1 process at idle (Chromium: 25); ≈1 MB marginal memory per worker |
| V8 as the JS engine | identical raw JS throughput (15 s busy loop: 15.0 s on both) |
| Own DOM/browsing-context model | no iframes, no canvas, no Workers in our tests |
| Honest identity | `Lightpanda/1.0` UA, non-Chrome TLS stack (JA4 differs) |
| Protocol-level cap | `Cannot have more than 16 targets at a time` |

## 2. What we measured

| Area | Result | Details |
|---|---|---|
| Boot | start 0.63 s; open session 4 ms; first page 2 ms | [Speed and Memory](Results-Speed-and-Memory) |
| Memory | 21 MB idle PSS; 34 → 48 MB from 1 to 50 workers | [Scale](Results-Scale-and-Breaking-Points) |
| Platform completeness | L1 100 %, L2 86 % (iframe, canvas, worker✱), L3 88 % (shadow✱), L4 91 % (lazy images stall), L6 76 % | [Reliability](Results-Reliability-and-Coverage) · ✱ = test bug |
| Limits | iframes break at depth 1; 16 targets; 200 k timers; 20 k-item scroll >40 s | [Scale](Results-Scale-and-Breaking-Points) |
| Identity | coherence 70 %; sannysoft 23/30; Turnstile/hCaptcha test widgets fail | [Stealth](Results-Stealth-and-Fingerprints) |
| Real web | 32/38 passes (0.84), CI 0.70–0.93; median ≈0.44 s extra load | [Real-World](Results-Real-World-Pages) |

## 3. Strengths

- **Density.** An order of magnitude more sessions per host (≈1 MB vs ≈50–80 MB marginal per worker).
- **Latency.** ≈20× faster per session; ideal for short tool calls in an agent loop.
- **Ecosystem fit.** Works with unmodified Puppeteer scripts in our harness — no integration failures across the 93-test ladder.
- **Transparency.** Declares itself; no spoofing.

## 4. Weaknesses and risks

- **Missing platform pieces** (iframes, canvas read-back, Workers, widget machinery) — a hard stop for login/payment flows with embedded widgets.
- **Concurrency cap per process** (16 targets) → run multiple processes.
- **Scroll/observer loops at scale** are slower than Chromium (5,000 items: 12.5 s vs 5.2 s).
- **Fast-moving nightly builds** — pin versions (we ran *nightly*, unrecorded in results).
- **Identity** is non-browser-shaped, so anti-bot heuristics keyed on Chrome-like TLS/UA may treat it as unknown.

## 5. When to use it

| Good fit | Poor fit |
|---|---|
| RAG ingestion, doc crawling, price/data extraction from server-rendered or lightly hydrated pages | CAPTCHA-gated or payment flows; canvas/WebGL apps |
| High-fan-out agent tool calls (cheap sessions) | pixel-accurate screenshots |
| Test suites for JS-light apps | pages relying on iframes/Workers |

## 6. Reproduce it

```bash
# nightly release binary (see README for current install paths)
curl -L -o lightpanda https://github.com/lightpanda-io/browser/releases/download/nightly/lightpanda-x86_64-linux && chmod +x lightpanda
./lightpanda serve --host 127.0.0.1 --port 9222
```
```js
import puppeteer from 'puppeteer-core';
const browser = await puppeteer.connect({ browserWSEndpoint: 'ws://127.0.0.1:9222' });
const page = await (await browser.createBrowserContext()).newPage();
await page.goto('https://example.com'); console.log(await page.title());
```

## 7. Check your understanding

<details><summary><b>Q1.</b> What is Lightpanda's real edge — a faster JavaScript engine?</summary>

No. Both Lightpanda and Chromium embed V8 (identical busy-loop time). The edge is removing per-session and per-page machinery: processes, rendering pipeline, GPU plumbing.
</details>

<details><summary><b>Q2.</b> How would you run 100 concurrent workers on Lightpanda?</summary>

Shard across ≥ 10 processes (≤ 10 workers each), because a single process rejects new targets beyond 16 — total memory stays well under 1 GB.
</details>

<details><summary><b>Q3.</b> Why might a site refuse Lightpanda yet serve it?</summary>

It presents a non-browser UA and TLS fingerprint; whether that is blocked or allowed depends entirely on the site's policy — our L7 run saw both outcomes.
</details>

## References
- Lightpanda README — <https://github.com/lightpanda-io/browser> · <https://lightpanda.io>
- Zig — <https://ziglang.org/> · V8 — <https://v8.dev/> · html5ever — <https://github.com/servo/html5ever> · libcurl — <https://curl.se/libcurl/>
- Playwright — <https://playwright.dev> · Puppeteer — <https://pptr.dev> · chromedp — <https://github.com/chromedp/chromedp>
- Our results: [Speed and Memory](Results-Speed-and-Memory), [Scale](Results-Scale-and-Breaking-Points), [Reliability](Results-Reliability-and-Coverage)
