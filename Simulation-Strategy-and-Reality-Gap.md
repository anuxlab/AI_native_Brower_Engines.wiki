# Simulation Strategy and the Reality Gap

> **Question.** What can a free GitHub Actions runner tell us about how agent browsers behave in real infrastructure — and where does the simulation stop being faithful?

## 1. Our strategy: *simulate the substrate, not the world*

We simulated the **browser substrate** with deterministic local fixtures and measured engine behaviour under controlled stress; we deliberately did **not** try to simulate the internet's adversarial or geographic properties. Three simulation modes:

| Mode | What it simulates | Fixtures / tests |
|---|---|---|
| **Synthetic fidelity** | web-platform behaviours agents rely on | ~100 pages: timers, fetch, modules, observers, shadow DOM, forms, SPA routing |
| **Synthetic load** | fleet pressure | crawl corpus (1,000 pages × 8 kinds) at 1–50 workers; 14 ramps; session churn |
| **Real-world probes** | the live web, lightly | 39 public pages; detector pages; official captcha test widgets |

## 2. What the runner can and cannot reproduce

| Dimension | Production reality | CI simulation | Fidelity (0–3) | Notes |
|---|---|---|:-:|---|
| Per-session CPU/memory behaviour | thousands of sessions per host | 1–100 sessions on 4 vCPU / ≈16 GB | **3** | PSS-per-tree is portable; absolute times are not |
| Engine feature coverage | real sites exercise odd APIs | purpose-built fixtures | **2** | misses long-tail Web APIs; includes our own test bugs |
| Concurrency limits | per-process target caps; OS limits | found Lightpanda 16-target cap, Chromium fetch cap | **3** | protocol-level limits reproduce exactly |
| Network realism | CDNs, TLS, latency, packet loss | loopback (no TLS), ~0 ms latency | **1** | fixtures hide network cost; external probes add some |
| Anti-bot / identity | residential/mobile IPs, vendor ML | datacenter IP, public test pages | **1** | IP reputation dominates; TLS/JS identity partly measurable |
| Authentication & state | long-lived logins, MFA, cookies | none | **0** | not simulated |
| Captchas & human hand-off | frequent | official test widgets only | **1** | execution tested, solving not |
| Observability/replay | core product feature | logs + JSON | **1** | no video/replay |
| Fleet orchestration | pools, autoscaling, regional placement | one engine per job | **0** | |
| Security/threat model | prompt injection, hostile pages | resource-exhaustion ramps; SSRF defaults observed | **1** | no injection testing |
| Hardware (GPU, display) | GPUs for screenshots/video | none (WebGL = null) | **0** | |
| Scale | 10⁶–10⁸ sessions/month | ≈10³ sessions per workflow | **1** | extrapolate with the memory/latency models |

A simple "reality gap" score with weights $w_i$ (importance to a production deployment, our judgement) and fidelity $f_i\in[0,1]$:

$$
G=\sum_i w_i\,(1-f_i),\qquad f_i=\frac{\text{score}_i}{3}.
$$

With equal weights over the twelve rows above, mean fidelity is $\bar f=\tfrac{1}{12}\sum \tfrac{s_i}{3}=\tfrac{14}{36}\approx0.39$, i.e. **roughly 40 % of production-relevant dimensions are meaningfully simulated**, and the strong ones are exactly those a *substrate* study needs (resource use, limits, feature coverage). (Scores are our judgement; a different weighting changes $G$, not the qualitative picture.)

## 3. How successful was the simulation — against our goals?

| Goal | Success | Why |
|---|---|---|
| Measure resource/latency models of engines | ✅ high | consistent, explained by architecture |
| Discover capability gaps and limits | ✅ high | explicit errors; Chromium as oracle |
| Compare *all* engines | ❌ low | integration failures (59 % of results) |
| Quantify anti-bot robustness | ❌ low | IP/captcha realities not reproducible |
| Predict production costs | 🟡 medium | usable per-worker memory/latency; no orchestration/network cost |

## 4. Bridging the gap — what would make it closer

```mermaid
flowchart LR
    S[Today: local fixtures + datacenter IP] --> P1[Public fixture origin<br/>TLS · real latency]
    P1 --> P2[Fixed residential proxy<br/>identity-controlled]
    P2 --> P3[Task-level agent harness<br/>BrowserGym-style]
    P3 --> P4[Fleet orchestration test<br/>pools · autoscaling · replay]
    P4 --> R[Production-like evaluation]
```

1. **Public fixtures** (static on GitHub Pages; dynamic on a Worker) remove the loopback artefact and enable remote engines (Cloudflare Browser Run, Kitesurf) and SSRF-guarded tools.
2. **Self-hosted runners** with GPUs or larger memory for screenshot/WebGL and 100+ worker tests.
3. **Record/replay of real sessions** (HAR-based) for deterministic-but-realistic pages.
4. **Agent-in-the-loop evaluation** ([BrowserGym](https://arxiv.org/abs/2412.05467)) to convert engine gaps into *task success deltas*.
5. **Observability**: video/trace capture comparable to commercial replay.

## 5. Connecting to reality: transferable vs non-transferable results

| Result | Transfers to production? | Condition |
|---|---|---|
| Lightpanda ≈30× lower memory per session | ✅ | similar page mix (simple pages) |
| 16-target cap per Lightpanda process | ✅ | until upstream changes; shard processes |
| Chromium ≈53–79 MB marginal per worker | ✅ approx | depends on page weight |
| Pass rates on 39 sites | ❌ | IP/site policies differ; single run |
| TLS fingerprint parity | ✅ (network layer is IP-independent) | engine version pinned |
| Challenge-wall outcomes | ❌ | strongly IP/vendor dependent |

## 6. Check your understanding

<details><summary><b>Q1.</b> Why does PSS-per-tree transfer to production but pass rates do not?</summary>

Memory is a property of the engine's architecture and the page weight; pass rates depend on site policies and IP reputation, which differ between CI and production.
</details>

<details><summary><b>Q2.</b> Which simulation gap most limits conclusions about anti-bot behaviour?</summary>

The datacenter IP with no residential/mobile identity: it dominates detection regardless of engine identity.
</details>

<details><summary><b>Q3.</b> What is the cheapest step that would most increase fidelity?</summary>

A public fixture origin (TLS + real latency, and access for remote/SSRF-guarded engines).
</details>

## References
- GitHub-hosted runners — <https://docs.github.com/en/actions/using-github-hosted-runners/using-github-hosted-runners/about-github-hosted-runners>
- BrowserGym — <https://arxiv.org/abs/2412.05467> · WebArena (self-hostable environments) — <https://arxiv.org/abs/2307.13854>
- Cloudflare Browser Run / Kitesurf — <https://developers.cloudflare.com/browser-run/kitesurf/>
- Browserbase (observability as a product feature) — <https://www.browserbase.com/customer-stories>
