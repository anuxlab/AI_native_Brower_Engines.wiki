# Threats to Validity and Lessons Learned

A result is only as good as the instrument that produced it. This chapter lists **every defect we found in our own experiment**, what it affected, and how to fix it. We consider this the most valuable chapter for anyone building a similar bench.

## 1. Taxonomy

```mermaid
mindmap
  root((Threats))
    Integration
      SSRF guard blocks loopback
      Install fallback picked wrong binary
      Readiness probe vs engine behaviour
      MCP session lifecycle
      Missing external binary
    Test design
      Worker never messaged
      innerText vs shadow DOM
      Off-by-one in depth ramp
      5 s token wait inflates latency
    Measurement
      Single run per cell
      Heuristic blocked classifier
      Constant 1.5 s settle in load time
      Versions not recorded
    Environment
      No GPU, 800x600 screen
      Datacenter IP
      4 shared vCPUs
```

## 2. Integration defects (they hid seven engines)

| # | Defect | Evidence (from the result files / logs) | Fix |
|---|---|---|---|
| I1 | **Obscura blocks `127.0.0.1` by default** (SSRF protection) | every local test → *"blocked: private/internal IP"*; same engine browsed the public web fine | Enable the documented private-network opt-in in the launch variant (see the [Obscura README](https://github.com/h4ckf0r0day/obscura)); keep it **off** for real-world runs |
| I2 | **servo-fetch exits 69 "address not allowed: 127.0.0.1"** | docs describe SSRF-style blocking of reserved addresses ([docs.rs](https://docs.rs/crate/servo-fetch-cli/latest)); no override found | Serve the fixtures from a **public origin** (GitHub Pages for static kinds; a tunnel or Worker for API routes) |
| I3 | **Moli: the install fallback installed the *snap launcher*, not the browser** | `moli serve` → *unknown command "serve", see 'snap help'* | Use the project's release installer / prebuilt binary instead of building + snap fallback ([Moli README](https://github.com/lexmount/moli)); assert `moli --version` in the install step |
| I4 | **Navette: log says "listening on 127.0.0.1:9222", yet readiness never succeeded** | our TCP probe timed out after 40 s; cause unresolved | Probe `GET /health` over HTTP; print `ss -ltnp`; verify the `--port` flag against `navette serve --help` (we saved help dumps as artifacts) |
| I5 | **Browserr needs `browser_start` before navigation** | MCP tool list contains lifecycle tools; our generic driver never called one | Add per-engine MCP *session adapters* (`start` / `stop` tool names) |
| I6 | **servo-agent needs a separate Servo shell binary** | selftest failed in install; tools fail at first call | Provide `servoshell` (build or download) or exclude from default matrix |
| I7 | **Kitesurf produced no result file** | only the start-variant line exists in the log; heavy Bazel/Wrangler build | Pre-build in the install job; raise timeouts; confirm local `wrangler dev` can reach loopback fixtures |

> [!IMPORTANT]
> **Answer to RQ5.** The integration surface — transport, session lifecycle, security defaults, install paths — was the largest source of failure in this study (59 % of 930 results). Uniform protocols (CDP, MCP) reduce but do not remove it. A benchmark for agent browsers must treat **"can I even drive it?"** as a first-class, scored dimension.

## 3. Test-design defects (they affected *all* engines)

| # | Defect | Symptom | Corrected test |
|---|---|---|---|
| T1 | **Web Worker never received a message.** The worker code only computes inside `onmessage`, and the page never calls `postMessage`. | `js.worker` ❌ for Chromium, headed Chromium *and* Lightpanda ("pending") | `w.postMessage(1)` after creating the worker |
| T2 | **`innerText` does not cross shadow roots.** We assumed rendered text includes shadow content. | `ui.shadow-text`, `ui.shadow-nested` ❌ for every engine; **12.5 % of crawl corpus** (shadow-DOM kind) "wrong" for every engine, adding a 5 s wait each | Use a **shadow-piercing text walker** (code below) or the accessibility tree |
| T3 | **Off-by-one in the DOM-depth ramp** (expected `n+1`, page reports `n`) | `ramp.dom-depth` "broke at 100" for everyone | Expect `OK:depth:${n}` |
| T4 | **5 s token wait contaminates latency/throughput** | p95 ≈ 5.0–5.2 s for *all* engines; pages/s at 1 worker capped near 1.6 | Wait only for kinds that are asynchronous; exclude the shadow kind or fix T2 |
| T5 | `blocked` classifier keyword-matches page text/titles | BrowserScan ("Robot Detection") flagged | Match challenge *structure* (known interstitial markers, HTTP 403/503, tiny body) not any mention of "robot" |
| T6 | `loadMs` includes our 1.5 s settle | all real-world load times shifted by a constant | Record navigation time before the settle |

Shadow-piercing text extraction that would have prevented T2:

```js
// Collect visible text including open shadow roots (and slotted light DOM)
function deepText(root = document.body) {
  const out = [];
  (function walk(n) {
    if (n.nodeType === Node.TEXT_NODE) { out.push(n.nodeValue); return; }
    if (n.nodeType !== Node.ELEMENT_NODE && n.nodeType !== Node.DOCUMENT_FRAGMENT_NODE) return;
    if (n.shadowRoot) walk(n.shadowRoot);
    for (const c of n.childNodes) walk(c);
  })(root);
  return out.join(' ').replace(/\s+/g, ' ').trim();
}
```

Why this matters beyond our bench: the **Mozilla/MDN compatibility table** that broke engines in the earlier public report lives in shadow DOM; an agent harness that reads `innerText` or raw HTML will miss it in *any* engine, including Chromium. The AX tree and deep walkers are the dependable path ([Observation and Action Spaces](Observation-and-Action-Spaces)).

## 4. Measurement and environment limits

| Threat | Effect | Mitigation |
|---|---|---|
| One run per cell | No variance; flaky tests undetected (only 1 `flaky` observed) | `repeat ≥ 5` + report medians/IQR |
| Shared 4-vCPU runners | Absolute latencies noisy; ratios robust | run twice at different times; report ratios |
| Datacenter IP | Dominates anti-bot and real-world outcomes | fixed residential proxy for all engines |
| No GPU, 800×600 default screen | WebGL = `null`; geometry checks fail everywhere | software GL (SwiftShader flags) or exclude from scoring |
| Versions unrecorded for Chromium/Lightpanda | Results cannot be re-attributed to a build | write `version` into every JSON (we only have it for Obscura, servo-fetch) |
| Headless UA | `HeadlessChrome` flags headless Chromium | add `--user-agent` normalisation *only if* testing UA-independent behaviour |

## 5. How the defects change the conclusions

| Conclusion | Robust? | Why |
|---|---|---|
| Lightpanda ≫ Chromium in per-session cost, memory | ✅ | measured on identical fixtures; no defect affects those metrics |
| Lightpanda lacks iframe/canvas/captcha support | ✅ | failures are specific, error text explicit, Chromium passes |
| Lightpanda caps at 16 targets | ✅ | explicit protocol error |
| "Chromium most reliable" | ⚠️ | confounded by I1–I7 and by site policy in L7 |
| Shadow-DOM support differs by engine | ❌ | **not tested** — T2 invalidated it for all |
| Crawl pages/s at 1 worker | ❌ | T4 |
| Ranking of the seven non-running engines | ❌ | no data |

## 6. Lessons — a short checklist for agent-browser benchmarks

1. **Smoke-test every engine with a trivial public page** *before* the ladder; separate "can't drive" from "can't render".
2. **Record the full identity** (engine version, UA, TLS fingerprint, platform) with every result.
3. **Make tests self-validating**: run each test first against a *reference implementation* (Chromium) and treat any reference failure as a *test bug until proven otherwise*. We would have caught T1–T3 immediately.
4. **Assert causes, not just outcomes**: store raw error strings and classify automatically (as done for SSRF and start errors).
5. **Throughput without correctness is noise.**
6. **Keep "blocked" separate from "failed"** and validate the classifier on known pages.

## 7. Check your understanding

<details><summary><b>Q1.</b> Chromium fails <code>js.worker</code>. What is your first hypothesis, and why?</summary>

A *test bug*, because Chromium is the reference implementation and Web Workers are a core feature. Reading the fixture revealed the worker only reacted to `onmessage`.
</details>

<details><summary><b>Q2.</b> Why does <code>innerText</code> miss shadow-DOM text but the accessibility tree does not?</summary>

`innerText` is defined over the *light-DOM render tree*; shadow trees are separate tree scopes. The accessibility tree is computed from the **flat tree** (shadow roots composed with slots), so it contains text a user can perceive.
</details>

<details><summary><b>Q3.</b> Which single change would most increase the study's validity?</summary>

Making the other seven engines runnable (I1–I7) and rerunning with `repeat ≥ 5` — it converts 59 % "non-data" into comparative evidence.
</details>

## References
- Obscura README — <https://github.com/h4ckf0r0day/obscura> · Moli README — <https://github.com/lexmount/moli> · servo-fetch — <https://docs.rs/crate/servo-fetch-cli/latest>
- HTML Standard — `innerText` — <https://html.spec.whatwg.org/multipage/dom.html#the-innertext-idl-attribute>
- DOM Standard — shadow trees & flat tree — <https://dom.spec.whatwg.org/#shadow-trees>
- OWASP SSRF — <https://owasp.org/www-community/attacks/Server_Side_Request_Forgery>
