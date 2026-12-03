# Research Landscape: Giving LLMs a Browser

> **Thesis.** The literature moved from *text-only browsing commands* (2021) → *simulated web environments* (2022–23) → *real, live websites with multimodal models* (2024) → *general computer-using agents deployed in products* (2025–26). Each step raised the requirements on the **browser substrate**: fidelity, determinism, isolation, cost.

```mermaid
timeline
    title Web-agent research, abridged
    2017 : World of Bits / MiniWoB++ — RL on web widgets
    2021 : WebGPT — LLM answers questions by driving a text browser
    2022 : WebShop — 1.18M-product simulated shop · ReAct — reasoning + acting
    2023 : Mind2Web — 137 real sites · WebArena — self-hostable realistic sites · WebAgent — HTML understanding + program synthesis · Set-of-Mark
    2024 : VisualWebArena · WebVoyager · SeeAct · WebLINX · OSWorld · Anthropic computer use · BrowserGym ecosystem
    2025 : OpenAI Operator / CUA · BrowseComp · Claude for Chrome · agentic browsers (Comet, Atlas) · Online-Mind2Web reassessment
```

## 1. Foundational works

| Work | Idea | Why it matters for engines | Link |
|---|---|---|---|
| **World of Bits / MiniWoB** (Shi et al., ICML 2017) | RL agents on small web-based tasks via keyboard/mouse | first widely used *web-widget* environment | <http://proceedings.mlr.press/v70/shi17a.html> |
| **WebGPT** (Nakano et al., 2021) | fine-tune GPT-3 to use a text-based browser (search, click, quote) with human feedback | showed that **a simplified browser interface** is enough for LLM web research | <https://arxiv.org/abs/2112.09332> |
| **WebShop** (Yao et al., 2022) | 1.18 M real products, instruction-following shopping | scalable, deterministic simulated site | <https://arxiv.org/abs/2207.01206> |
| **ReAct** (Yao et al., 2022) | interleave reasoning and acting | the agent loop used by most browser agents | <https://arxiv.org/abs/2210.03629> |

## 2. Realistic web benchmarks and what they demand of an engine

| Benchmark | Setup | Observation | Notable result at publication | Engine implication | Link |
|---|---|---|---|---|---|
| **Mind2Web** | 2,000+ tasks, 137 real websites, 31 domains (offline snapshots) | pruned HTML | candidate-ranking + LLM pipeline (MindAct) | needs faithful DOM snapshots | <https://arxiv.org/abs/2306.06070> |
| **WebArena** | self-hostable, realistic sites (shopping, forums, code, CMS); 812 tasks | AX tree / HTML / screenshots | best GPT-4 agent **14.41 %** vs humans **78.24 %** | **deterministic, resettable environments** on Chromium | <https://arxiv.org/abs/2307.13854> |
| **VisualWebArena** | multimodal extension, visually grounded tasks | screenshots + SoM | gap between VLM agents and humans | **rendering + screenshots required** | <https://arxiv.org/abs/2401.13649> |
| **WebVoyager** | live websites, multimodal end-to-end agent | screenshots | ~59 % task success with GPT-4V (paper) | real-site fidelity, anti-bot exposure | <https://arxiv.org/abs/2401.13919> |
| **SeeAct** | GPT-4V as a generalist web agent; grounding is the bottleneck | screenshot + HTML | grounding quality limits success | element grounding APIs | <https://arxiv.org/abs/2401.01614> |
| **WebLINX** | multi-turn conversational navigation from expert demonstrations | HTML + dialogue | | trace collection needs stable recording | <https://arxiv.org/abs/2402.05930> |
| **OSWorld** | full desktop/OS tasks | screenshots | large human–model gap at release | beyond browsers | <https://arxiv.org/abs/2404.07972> |
| **BrowseComp** (OpenAI) | hard-to-find facts via browsing | text | measures persistent browsing | long-horizon browsing at scale | <https://openai.com/index/browsecomp/> |
| **Online-Mind2Web** | re-evaluation on live sites ("an illusion of progress?") | various | many agents score lower than previously reported | real-world benchmarking validity | <https://arxiv.org/abs/2504.01382> |

**Frameworks that unify environments:** [BrowserGym](https://arxiv.org/abs/2412.05467) standardises observation/action spaces across benchmarks (MiniWoB, WebArena, WorkArena…), making engine swaps and fair comparison tractable.

## 3. Method families

| Family | Representative | Key idea |
|---|---|---|
| **HTML-understanding LMs + program synthesis** | [WebAgent](https://arxiv.org/abs/2307.12856) | decompose into planning, HTML summarisation, Python/Selenium code |
| **DOM distillation** | [Agent-E](https://arxiv.org/abs/2407.13032) | compress observations to what the task needs |
| **Observation/action alignment** | [AgentOccam](https://arxiv.org/abs/2410.13825) | make spaces match LLM strengths |
| **Multimodal grounding** | [SeeAct](https://arxiv.org/abs/2401.01614) · [Set-of-Mark](https://arxiv.org/abs/2310.11441) | pixels + marks |
| **API-augmented agents** | [Beyond Browsing](https://arxiv.org/abs/2410.16464) | use APIs when present, browse otherwise |
| **Computer-use models** | [OpenAI CUA](https://openai.com/index/computer-using-agent/) · [Anthropic](https://www.anthropic.com/news/3-5-models-and-computer-use) | pixels-in, actions-out trained end-to-end |

**Industry data points.** OpenAI's CUA announcement reports **38.1 % on OSWorld, 58.1 % on WebArena and 87 % on WebVoyager** ([OpenAI](https://openai.com/index/computer-using-agent/)), compared with the single-digit-to-low-teens WebArena results of 2023 — strong progress, while the *Online-Mind2Web* re-assessment cautions against over-reading benchmark numbers.

## 4. What the literature assumes about the browser — and where agent-native engines diverge

| Assumption in most papers | Reality for agent-native engines | Gap we measured |
|---|---|---|
| Chromium via Playwright/Selenium | CDP subset, no raster | iframe/canvas/worker gaps (Lightpanda) |
| Observations from the AX tree or screenshots | AX may be partial; no screenshots | AX tree ✅ on Lightpanda; screenshots n/a |
| Environments are *resettable and deterministic* | session isolation varies | per-session cost 7 ms vs 190 ms |
| Tasks are single-agent, short-lived | fleets of 1000s of sessions | density ≈30× |
| Benign websites | prompt injection, anti-bot | [Security](Security-and-Trust), [Anti-Bot](Anti-Bot-and-Fingerprinting) |

## 5. The infrastructure view of benchmarks

WebArena's **self-hostable** design is itself an infrastructure idea: to compare agents you must control the environment. Our fixture-based ladder applies the same principle to *engines*. Running **RL or large-scale evaluation** multiplies session counts by orders of magnitude — exactly where per-session cost matters (the Moli README explicitly cites RL workloads as motivation; see [Moli](Moli)). A natural research direction: evaluate agents on **engine-swapped WebArena** to quantify how engine gaps translate into task failures ([Research Directions](Research-Directions)).

## 6. Check your understanding

<details><summary><b>Q1.</b> Why was WebArena's self-hosting important?</summary>

Reproducibility: live sites change and block automation; self-hosted copies provide deterministic, resettable environments with programmatic evaluation.
</details>

<details><summary><b>Q2.</b> Which benchmark requires rendering, and why does that matter for Lightpanda-class engines?</summary>

VisualWebArena (and WebVoyager/SeeAct-style setups) use screenshots; an engine without a renderer cannot serve them without an auxiliary renderer.
</details>

<details><summary><b>Q3.</b> What does the Online-Mind2Web re-assessment imply for engine benchmarking?</summary>

Reported agent success can overstate real-world performance; engine benchmarks must include live-site, anti-bot-exposed runs and report uncertainty — as we attempted with Wilson intervals.
</details>

## References
- WebGPT — <https://arxiv.org/abs/2112.09332> · WebShop — <https://arxiv.org/abs/2207.01206> · ReAct — <https://arxiv.org/abs/2210.03629>
- Mind2Web — <https://arxiv.org/abs/2306.06070> · WebArena — <https://arxiv.org/abs/2307.13854> · VisualWebArena — <https://arxiv.org/abs/2401.13649> · WebVoyager — <https://arxiv.org/abs/2401.13919> · SeeAct — <https://arxiv.org/abs/2401.01614> · WebLINX — <https://arxiv.org/abs/2402.05930> · OSWorld — <https://arxiv.org/abs/2404.07972>
- BrowserGym — <https://arxiv.org/abs/2412.05467> · Online-Mind2Web — <https://arxiv.org/abs/2504.01382> · BrowseComp — <https://openai.com/index/browsecomp/>
- World of Bits — <http://proceedings.mlr.press/v70/shi17a.html> · OpenAI CUA — <https://openai.com/index/computer-using-agent/> · Anthropic computer use — <https://www.anthropic.com/news/3-5-models-and-computer-use>
