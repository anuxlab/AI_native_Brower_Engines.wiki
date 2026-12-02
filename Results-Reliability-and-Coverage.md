# Results: Reliability and Coverage

> **Claim under test.** *"In our experiments Chromium proved more reliable than the other engines."*
> **Verdict: partly true, mostly for the wrong reason.** Chromium was the only engine that completed every test *because it was the only one our harness could drive end-to-end* — and on real sites it was **not** more reliable than Lightpanda.

## 1. Three different meanings of "reliable"

| Meaning | Question | Chromium | Lightpanda | Others |
|---|---|---|---|---|
| **Integration reliability** | Did it start, connect and finish the run? | ✅ 100 % | ✅ 100 % | ❌ 7 of 7 blocked (see [Overview](Results-Overview)) |
| **Platform completeness** | Does it implement what the page needs? | ✅ highest | ⚠️ gaps (below) | ❓ unknown |
| **Operational stability** | Does it survive load without errors/hangs? | ✅ 0 errors up to 50 workers | ❌ errors >10 workers (16-target cap) | ❓ unknown |
| **Real-world robustness** | Does it return the page on real sites? | 31/37 (0.84) | 32/38 (0.84) | Obscura 28–29/36 · servo-fetch 28/37 |

So the statement is **supported** for integration reliability and platform completeness (locally), **supported** for stability under heavy parallelism, and **not supported** for real-world robustness.

## 2. Platform completeness: what Lightpanda lacks (verified)

From the full ladder, every non-pass result for Lightpanda, with the exact error text, and whether the cause is the engine or our test:

| Test | Lightpanda result | Chromium | Cause class |
|---|---|---|---|
| `js.iframe` — same-origin iframe access | ❌ timeout, page stays `pending` | ✅ | **Engine gap** (also `ramp.iframe-depth` fails at depth 1) |
| `js.canvas` — pixel read-back | ❌ `ERR:canvas:0,0,0,0` | ✅ | **Engine gap** — no raster canvas |
| `js.worker` — Web Worker | ❌ | ❌ | **Test bug** (worker was never sent a message) |
| `ui.shadow-text`, `ui.shadow-nested` | ❌ | ❌ | **Test bug** (`innerText` does not cross shadow roots) |
| `scroll.lazy-images` | ⚠️ scroll stalled (height stuck at 9740) | ✅ | Likely engine gap (images do not load, so `onload` never fires) |
| `captcha.turnstile-test-key` | ❌ widget never produced a token | ✅ | Likely engine gap (widgets depend on cross-origin iframes) |
| `captcha.hcaptcha-test-key` | ❌ `ERR:hcaptcha:challenge-error` | ✅ | Engine gap |
| `fp.webgl` | `null` | `null` (CI has no GPU) | Environment |
| `fp.ua-platform-os` | UA is `Lightpanda/1.0` → OS "unknown" | ✅ | Design choice (honest UA) |

What Lightpanda **does** pass is substantial: timers, `fetch`, XHR, ES modules and dynamic `import()`, WebSocket, SSE, Web Crypto, `IntersectionObserver`, `MutationObserver`, SPA routing with `pushState`, form validation with controlled inputs, native-event clicks, dialogs, and **layout metrics** (it returned the correct 200×100 box — it implements a layout approximation, not a renderer). That is a respectable platform subset for agent tasks.

## 3. Chromium's own "failures" — all but one are explained

| Test | Chromium result | Explanation |
|---|---|---|
| `ramp.redirects` | broke at 30 | **Expected**: Chromium aborts at 20 redirects (`ERR_TOO_MANY_REDIRECTS`) — a *feature*, and Lightpanda enforces the same limit. |
| `ramp.fetch-fanout` | broke at 2,000 | **Real**: Chromium refuses large bursts of concurrent requests (`Failed to fetch`). Lightpanda survived 5,000. |
| `ramp.session-churn` (headed only) | broke at 1,000 | Hit our **180 s step timeout** (≈190 ms per session) — a threshold, not a crash; the non-headed run passed. |
| `scroll.infinite-io-js` (headed) | one stall, one flaky | Real but intermittent: `IntersectionObserver` under Xvfb stalled at height 800; not reproduced in headless. |
| `js.worker`, `ui.shadow-*`, `ramp.dom-depth` | fail | **Our test bugs** — see [Threats to Validity](Threats-to-Validity-and-Lessons). |
| `fp.ua-not-headless` | fail | **Real**: headless Chromium announces `HeadlessChrome/159` (headed does not). |

## 4. Statistical view of the real-world comparison

![Real world](images/fig-realworld.png)

Per-page paired comparison against Chromium (pass vs not-pass):

| Engine | Pages only it passed | Pages only Chromium passed |
|---|---|---|
| Lightpanda | `apnews`, `hn`, `wikipedia-scrape` | `dailymotion`, `youtube` |
| Obscura-stealth | `hn`, `nytimes`, `wikipedia-scrape` | `airbnb`, `booking`, `duolingo`, `stackoverflow`, `youtube` |
| servo-fetch | `hn`, `wikipedia-scrape` | `dailymotion`, `duolingo`, `stackoverflow`, `svelte`, `youtube` |

Chromium *failed* Hacker News (85 characters of text) and Wikipedia ("Wikimedia Error", 448 chars) while every other engine got the page. The most plausible reading — consistent with the HeadlessChrome UA and the shared datacenter IP — is that those sites declined *headless Chrome from a CI IP*, which is a **target-side block**, not an engine defect (we did not test the cause directly).

## 5. What would make the Chromium-reliability claim airtight?

1. Fix the harness so the other seven engines run (see [Next Steps](Achievements-Gaps-and-Next-Steps)).
2. `repeat ≥ 5` per test to measure flakiness; today we have one run per cell.
3. Run L7 through a fixed residential proxy so site blocks stop confounding engine behaviour.
4. Report *task-level* reliability (can an agent finish a workflow?) — see [Research Landscape](Research-Landscape).

## 6. Check your understanding

<details><summary><b>Q1.</b> Why is "Chromium completed all tests" weak evidence of engine reliability?</summary>

Completion depends on the *harness* being able to drive the engine. Chromium is the reference CDP implementation every tool targets, so it is the path of least resistance. It measures ecosystem compatibility, not intrinsic robustness.
</details>

<details><summary><b>Q2.</b> Lightpanda passed the layout test yet cannot render canvas. How?</summary>

Layout (box geometry from style) is a computation over the DOM + CSS; rasterisation (painting pixels, canvas read-back) needs a graphics stack. An engine can implement the first without the second.
</details>

<details><summary><b>Q3.</b> Chromium broke at redirect depth 30 and Lightpanda also did. Is that a failure?</summary>

No. The Fetch standard caps redirects (20 in browsers); stopping is correct behaviour. A ramp reaching a *specified* limit is a confirmation, not a bug.
</details>

## References
- Chromium RenderingNG architecture — <https://developer.chrome.com/docs/chromium/renderingng-architecture>
- Lightpanda — <https://github.com/lightpanda-io/browser>
- Fetch Standard (redirect limit) — <https://fetch.spec.whatwg.org/#http-redirect-fetch>
- Wilson interval — <https://en.wikipedia.org/wiki/Binomial_proportion_confidence_interval#Wilson_score_interval>
