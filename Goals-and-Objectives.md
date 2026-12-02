# Goals and Objectives

## 1. Why this study exists

LLM agents increasingly act through browsers: they read documentation, fill forms, scrape data, run QA flows and operate SaaS tools that expose no API. Production agent fleets run **thousands of browser sessions in parallel**, so per-session cost, start-up latency and failure behaviour dominate the economics. Full Chromium — the reference implementation — is accurate but heavy (our headless runs used ≈0.7–1.0 GB per instance; see [Speed and Memory](Results-Speed-and-Memory)). A wave of agent-first engines claims order-of-magnitude savings ([Lightpanda](https://github.com/lightpanda-io/browser), [Obscura](https://github.com/h4ckf0r0day/obscura), [Moli](https://github.com/lexmount/moli), [Kitesurf](https://blog.cloudflare.com/kitesurf), [Navette](https://github.com/slabbdev/navette), [servo-fetch](https://docs.rs/crate/servo-fetch-cli/latest)).

Those claims are usually benchmarked on speed. What decides whether an agent works in production is **failure behaviour**: silent empty pages, shadow-DOM content that vanishes, scrolls that never trigger loading, a hang that wedges a worker. This study makes those behaviours measurable.

## 2. Research questions

| ID | Research question | Where answered |
|---|---|---|
| **RQ1** | Do lightweight engines implement the *subset of the web platform that agents depend on* (timers, `fetch`, modules, observers, shadow DOM, input events)? | [Reliability and Coverage](Results-Reliability-and-Coverage) |
| **RQ2** | How large is the latency and memory advantage over headless Chromium, on identical workloads? | [Speed and Memory](Results-Speed-and-Memory) |
| **RQ3** | *Where* do they break — and does breaking mean a wrong answer, a hang, or a crash? | [Scale and Breaking Points](Results-Scale-and-Breaking-Points) |
| **RQ4** | How coherent is each engine's browser *identity* (JS-visible and network-visible signals), and do "stealth" builds close the gap to real Chrome? | [Stealth and Fingerprints](Results-Stealth-and-Fingerprints) |
| **RQ5** | Can very different engines be driven uniformly through CDP, HTTP-JSON, MCP or CLI — i.e. is the *integration surface* itself a source of failure? | [Threats to Validity](Threats-to-Validity-and-Lessons) |
| **RQ6** | How much of a real deployment can free CI runners faithfully simulate? | [Simulation Strategy](Simulation-Strategy-and-Reality-Gap) |

## 3. Hypotheses (stated before looking at results)

| ID | Hypothesis | Verdict after analysis |
|---|---|---|
| **H1** | Agent-native engines use ≥ 10× less memory than headless Chromium. | ✅ **Supported for Lightpanda** (≈30× at 1 worker). Untested for others (they did not run locally). |
| **H2** | They deliver ≥ 5× lower per-page latency. | ✅ **Supported for Lightpanda** (≈17–22×). |
| **H3** | They pass fewer web-platform tests than Chromium. | ✅ **Supported for Lightpanda** (no iframe, canvas, workers, captcha widgets). |
| **H4** | Chromium is the most *reliable* engine. | ⚠️ **Qualified.** Highest completeness locally; *not* more reliable on real sites; 7 engines could not be compared. |
| **H5** | "Stealth" builds measurably reduce network-level fingerprint differences from Chrome. | ✅ **Supported for Obscura-stealth** (cipher-suite hash and HTTP/2 fingerprint match Chrome). Coherence of JS-level signals *could not be measured* (blocked fixtures). |
| **H6** | Free CI can reproduce engine behaviour but not production-scale networking and anti-bot conditions. | ✅ **Supported** — see [Simulation Strategy](Simulation-Strategy-and-Reality-Gap). |

## 4. Non-goals

- Ranking engines by a single score. The data does not support it (see [Threats to Validity](Threats-to-Validity-and-Lessons)).
- Defeating bot-protection systems. The stealth track *measures identity coherence and records challenge walls*; it contains no CAPTCHA-solving or evasion logic.
- Benchmarking LLM agent quality. We test the *substrate*; benchmarks such as [WebArena](https://arxiv.org/abs/2307.13854) test the *agent* (see [Research Landscape](Research-Landscape)).

## 5. Success criteria

1. Every claim in this wiki traces to a result file or a cited source.
2. Failures are classified by *cause* (engine, harness, test design, environment, target site) — not merely counted.
3. The bench is reproducible by anyone with a GitHub account and no budget.
4. The knowledge base is useful beyond this one experiment: foundations, architectures, literature and industry context are included.

## 6. Check your understanding

<details><summary><b>Q1.</b> Why is "pages per second" a poor sole metric for an agent browser?</summary>

Because agents care about *correct* observations and *tail behaviour*. A fast engine that returns an empty page, or hangs once in a hundred loads, can be worse than a slower, predictable one. Throughput also hides *why* it is fast: if errors return quickly, error-dominated runs look fast (we saw exactly this for Lightpanda above 16 workers — [Scale](Results-Scale-and-Breaking-Points)).
</details>

<details><summary><b>Q2.</b> What is the difference between testing the <i>engine</i> and testing the <i>agent</i>?</summary>

Engine tests hold the page fixed and ask "does the platform behave correctly?". Agent benchmarks ([WebArena](https://arxiv.org/abs/2307.13854), [Mind2Web](https://arxiv.org/abs/2306.06070)) hold the engine fixed (usually Chromium) and ask "can the model choose the right actions?". Engine weaknesses silently cap agent performance, which is why both layers matter.
</details>

<details><summary><b>Q3.</b> Why were hypotheses written down before the analysis?</summary>

To prevent post-hoc storytelling. Several hypotheses (H4 especially) did not survive contact with the data in their original form.
</details>

## References
- Zhou et al., *WebArena* — <https://arxiv.org/abs/2307.13854>
- Deng et al., *Mind2Web* — <https://arxiv.org/abs/2306.06070>
- Lightpanda — <https://github.com/lightpanda-io/browser> · Obscura — <https://github.com/h4ckf0r0day/obscura> · Moli — <https://github.com/lexmount/moli> · Kitesurf — <https://blog.cloudflare.com/kitesurf> · Navette — <https://github.com/slabbdev/navette> · servo-fetch — <https://docs.rs/crate/servo-fetch-cli/latest>
