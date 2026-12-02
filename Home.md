# AI-Native Browser Engines — Research Knowledge Base

> **Mission.** Understand, measure and eventually improve the browser engines that AI agents actually run on — the lightweight, agent-first alternatives to full Chromium — by combining *theory* (how engines are built and why so few exist), *experiments* (a reproducible, matrix-parallel test ladder on free CI) and *practice* (how industry deploys browsers for agents today).

![Pipeline comparison](images/fig-pipeline-compare.png)
<sub>Figure 0 — A desktop browser runs a 12-stage rendering pipeline; agent-native engines skip most of it. Stage list: [Chromium RenderingNG architecture](https://developer.chrome.com/docs/chromium/renderingng-architecture).</sub>

---

## The question behind everything

An LLM agent that "uses the web" needs a browser. For a human, a browser is a *display* system; for an agent it is mainly a *JavaScript runtime plus a DOM plus a network stack*. Full Chromium spends most of its memory and CPU on things an agent rarely needs — compositing, GPU rasterisation, a multi-process security model built for humans clicking on untrusted pages. A new generation of engines — [Lightpanda](Lightpanda), [Obscura](Obscura), [Moli](Moli), [Kitesurf](Kitesurf), [Navette](Navette), [servo-fetch and friends](Servo-Based-Agents) — drops those parts to gain speed and density. **What does that trade cost in correctness, compatibility and trust?** This knowledge base answers that with data.

## What we did

We built a deterministic test bench ([Experiment Design](Experiment-Design)) and ran it on free GitHub Actions runners across **10 engine configurations**: six workflows, ~100 purpose-built pages, a 1,000-page crawl corpus, 14 "ramp until it breaks" tests, a fingerprint-coherence probe and ~39 real-world sites.

![Experiment pipeline](images/fig-experiment-pipeline.png)

## What we found — verified against the result archives

| # | Finding | Evidence | Status |
|---|---|---|---|
| 1 | **Only 3 of 10 configurations produced a full local test run** (Chromium, Chromium-headed, Lightpanda). The other seven were blocked by *integration* problems — SSRF guards on loopback, install/start failures, MCP session semantics — not by engine quality. | [Reliability and Coverage](Results-Reliability-and-Coverage) | ✅ verified |
| 2 | **"Chromium is more reliable" is only partly true.** True for web-platform completeness on our local ladder; *not* supported on real-world pages, where Lightpanda matched it (32 vs 31 passes of 39) and Chromium's headless identity was refused by two sites. | [Real-World Pages](Results-Real-World-Pages) | ⚠️ qualified |
| 3 | **Lightpanda's edge is structural, and large:** ~17× lower median page latency, ~30× smaller memory footprint and ~25–30× cheaper session churn than headless Chromium on identical fixtures. | [Speed and Memory](Results-Speed-and-Memory) | ✅ verified |
| 4 | …**but it has hard limits:** 16 concurrent targets, no iframe/canvas/worker support, no captcha-widget execution. Past 10 workers correctness collapses. | [Scale and Breaking Points](Results-Scale-and-Breaking-Points) | ✅ verified |
| 5 | **Obscura's `-stealth` build matches Chrome's TLS cipher-suite fingerprint segment and HTTP/2 fingerprint**, while its default build and Lightpanda do not. | [Stealth and Fingerprints](Results-Stealth-and-Fingerprints) | ✅ verified |
| 6 | Several "failures" were **bugs in our own tests** (a Web Worker test that never messaged the worker, an off-by-one in a depth ramp, an `innerText` assumption about shadow DOM). We document them rather than hide them. | [Threats to Validity](Threats-to-Validity-and-Lessons) | ✅ verified |

## How this wiki is organised

| Part | What you'll learn | Start here |
|---|---|---|
| **I · The Study** | Objectives, hypotheses, design, setup, every result, what went wrong | [Goals and Objectives](Goals-and-Objectives) |
| **II · Foundations** | How browser engines work, who built which, why only a handful exist, why Chromium is the one everybody forks, how you would build an optimized engine | [Browser Engine Fundamentals](Browser-Engine-Fundamentals) |
| **III · AI-Native Engines** | Architecture, strengths and weaknesses of every engine we tested, plus tools we haven't tested yet | [Landscape and Taxonomy](AI-Native-Engines-Landscape) |
| **IV · Agents Meet Browsers** | Protocols, observation/action spaces, the research literature, frameworks, security, anti-bot theory | [Protocols](Protocols-CDP-BiDi-MCP) |
| **V · Practice & Future** | Industry deployments, what CI can and cannot simulate, open research problems, how to reproduce | [Industry Case Studies](Industry-Case-Studies) |

### Suggested reading paths

- **Researcher entering the field →** Foundations → Landscape → Research Landscape → Research Directions.
- **Engineer choosing an engine for production →** Results Overview → the engine page(s) you care about → Security and Trust → Industry Case Studies.
- **Someone extending the experiments →** Experiment Design → Threats to Validity → Reproducing and Extending.

> [!NOTE]
> Every chapter ends with **check-your-understanding questions** with collapsible answers, and a **References** list with clickable sources. Quantities labelled *vendor-reported* come from the projects' own documentation and have not been independently reproduced here.

> [!IMPORTANT]
> This is a living knowledge base. The engines are young (months old in several cases) and change flags, defaults and behaviour quickly. Always check the linked upstream documentation before relying on a detail.
