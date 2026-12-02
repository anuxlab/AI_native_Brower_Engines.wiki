# Achievements, Gaps and Next Steps

## 1. What we set out to do vs. what we achieved

| Objective | Status | Evidence |
|---|---|---|
| Build a reproducible, matrix-parallel bench on free runners | ✅ **Achieved** | Six workflows ran end-to-end; archives contain per-job logs and raw JSON |
| Climb a difficulty ladder (L0→L7) with capability discovery | ✅ Achieved for 3 of 10 configs | [Coverage heatmap](Results-Overview) |
| Quantify Lightpanda vs Chromium (latency, memory, churn) | ✅ **Achieved**, with decomposition by workload | [Speed and Memory](Results-Speed-and-Memory) |
| Find breaking points | ✅ Achieved (42 ramp executions) | [Scale and Breaking Points](Results-Scale-and-Breaking-Points) |
| Measure identity coherence + TLS parity | 🟡 Partly: TLS parity for 5 configs; JS-level coherence for 3 | [Stealth](Results-Stealth-and-Fingerprints) |
| Real-world comparison | 🟡 Achieved for 5 engines, single run, site-block confounds | [Real-World](Results-Real-World-Pages) |
| Compare **all** AI-native engines (Obscura, Moli, Kitesurf, Navette, Browserr, servo-agent) locally | ❌ **Not achieved** | integration failures I1–I7 |
| Large-scale anti-bot conditions | ❌ Not possible on CI | datacenter IP, no residential proxy |
| Statistical rigor (repeats, variance) | ❌ Not yet | `repeat=1` |

## 2. What the experiment already taught us (even with the gaps)

1. **Engine speed claims are real but workload-specific.** Fixed-overhead savings of 13–33×; JS compute unchanged (1.0×) ([why](Results-Speed-and-Memory)).
2. **The ecosystem is a Chromium monoculture even for "alternatives":** the tools, protocols and defaults assume Chrome, so *non-Chromium engines pay an integration tax* (SSRF defaults, session semantics, missing capabilities). See [Why Chromium Gets Forked](Why-Chromium-Gets-Forked).
3. **Resource profile determines architecture of the fleet:** Chromium → scale up machines; Lightpanda-class → shard processes under a 16-target cap.
4. **Identity coherence is multi-layer**; TLS parity alone is not enough ([Anti-Bot](Anti-Bot-and-Fingerprinting)).
5. **A benchmark must validate itself.** Five of our headline "failures" were bugs in our tests.

## 3. Could we have done better? A prioritised improvement plan

| Priority | Improvement | Effort | What it unlocks |
|:-:|---|:-:|---|
| **P0** | Smoke-test each engine on a public page first; fix I1 (Obscura opt-in), I3 (Moli installer), I5 (Browserr `browser_start`), I4 (Navette health probe) | S–M | 4 more engines in the ladder |
| **P0** | Fix test bugs T1–T4 (worker, shadow-piercing text, depth, token wait) | S | clean shadow-DOM comparison; valid throughput |
| **P0** | Add **global `unhandledRejection` / `uncaughtException` handlers** and always write results in `finally` | S | the workflow runs that "failed" would still emit data |
| **P1** | `repeat ≥ 5`, report median + IQR; record engine versions | S | variance, flakiness |
| **P1** | Public fixture origin (GitHub Pages static + a Worker for APIs) | M | servo-fetch (SSRF-guarded) and **remote engines** (Cloudflare Browser Run/Kitesurf) become testable |
| **P1** | Fixed residential proxy secret for every engine | M ($) | real-world & anti-bot results attributable to engines |
| **P2** | Task-level evaluation with an agent loop (e.g. [BrowserGym](https://arxiv.org/abs/2412.05467)-style) | L | links engine behaviour to *agent success* |
| **P2** | Add [Playwright MCP](https://github.com/microsoft/playwright-mcp) and [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) as drivers | M | measure *protocol* overhead and observation token cost |
| **P3** | Differential testing against [Web Platform Tests](https://wpt.fyi) subsets | L | principled completeness score |

Example of the P0 robustness patch:

```js
// harness/run.mjs and harness/crawl.mjs — never lose a run to a driver exception
let fatal = null;
for (const ev of ['unhandledRejection', 'uncaughtException']) {
  process.on(ev, (e) => { fatal ??= String(e?.stack || e); console.error(`[${ev}]`, fatal); });
}
try { await main(); }
finally {
  if (fatal) result.engineInfo.fatal = fatal;
  await finish();           // always write JSON, even after a crash
  process.exitCode = 0;     // let the report job aggregate partial data
}
```

Example of the Obscura opt-in (verify the exact switch against the README of the version you install):

```js
// engines/registry.mjs
launch({ port }) {
  const bin = rt('obscura', 'obscura');
  return [{ cmd: bin, args: ['serve', '--port', String(port)],
            env: { /* documented private-network opt-in for loopback fixtures */ }, port,
            endpoint: ws(port, '/devtools/browser') }];
}
```

## 4. Tools we could experiment with next

| Tool | Why | Chapter |
|---|---|---|
| **Playwright MCP / chrome-devtools-mcp** | the de-facto agent↔Chromium bridges; measure observation size | [Agent Frameworks](Agent-Frameworks) |
| **Browser Use · Stagehand** | full agent frameworks; plug in each engine via CDP | [Agent Frameworks](Agent-Frameworks) |
| **Camoufox · Patchright · nodriver** | identity-focused Firefox/Chromium variants as stealth *reference points* | [More Tools](More-Tools-to-Experiment-With) |
| **Steel · Browserless** | self-hostable browser fleets; test the orchestration layer | [More Tools](More-Tools-to-Experiment-With) |
| **Ladybird · Verso (Servo)** | independent engines; track agent-readiness | [More Tools](More-Tools-to-Experiment-With) |
| **Cloudflare Browser Run (Kitesurf mode)** | managed engine; needs public fixtures | [Kitesurf](Kitesurf) |
| **WebMCP-enabled fixtures** | test pages that expose tools to agents instead of DOM scraping | [Research Directions](Research-Directions) |

## 5. Check your understanding

<details><summary><b>Q1.</b> Why is "Add global crash handlers" priority P0 if the engines didn't crash?</summary>

The failed workflow runs show *jobs* can fail from harness-level exceptions or timeouts even when engines behave. Always emitting a (possibly partial) JSON turns a lost job into data and keeps the report job meaningful.
</details>

<details><summary><b>Q2.</b> What is the benefit of a public fixture origin?</summary>

It removes the loopback assumption: SSRF-guarded engines (servo-fetch) and remote/managed engines (Cloudflare Browser Run) can reach the pages, and results become closer to real network conditions.
</details>

## References
- BrowserGym — <https://arxiv.org/abs/2412.05467>
- Playwright MCP — <https://github.com/microsoft/playwright-mcp>
- chrome-devtools-mcp — <https://github.com/ChromeDevTools/chrome-devtools-mcp>
- Web Platform Tests — <https://wpt.fyi>
