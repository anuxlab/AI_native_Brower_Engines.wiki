# Industry Case Studies — Who Runs Browsers for Agents, and Why

> Evidence here comes from the companies' own publications (marked *vendor-reported*) and from independent reporting where available. They show *what is deployed and what it buys*; they are not controlled studies.

## 1. The deployment patterns

```mermaid
flowchart TB
    subgraph A[Pattern A · Vendor-hosted remote browser]
      A1[OpenAI Operator / CUA / ChatGPT agent]
    end
    subgraph B[Pattern B · Agent inside the user's browser]
      B1[Claude for Chrome extension]
      B2[Chromium-based agentic browsers: Comet · Atlas · Neon]
    end
    subgraph C[Pattern C · Cloud browser infrastructure for builders]
      C1[Browserbase · Cloudflare Browser Run · Steel · Browserless]
    end
    subgraph D[Pattern D · Embedded light engine in the product]
      D1[Lightpanda · Obscura · Moli · servo-fetch · Kitesurf]
    end
    A & B & C & D --> W[(The web)]
```

## 2. Case studies

### 2.1 OpenAI — Operator, the Computer-Using Agent and Atlas
- **What:** Operator (announced **23 Jan 2025**) uses the *Computer-Using Agent (CUA)* model to see screenshots and act with mouse and keyboard in a **remote browser hosted by OpenAI**; users can take over for logins and payments ([Operator](https://openai.com/index/introducing-operator/)). The CUA page reports **38.1 % on OSWorld, 58.1 % on WebArena and 87 % on WebVoyager** ([CUA](https://openai.com/index/computer-using-agent/)). In mid-2025 Operator was folded into ChatGPT's agent mode; in Oct 2025 OpenAI released the **Atlas** browser ([TechCrunch](https://techcrunch.com/2025/10/21/openai-launches-an-ai-powered-browser-chatgpt-atlas/)).
- **Tasks:** form filling, ordering groceries/reservations, repetitive web chores.
- **Benefit:** end-to-end automation of sites without APIs; security model keeps the browser sandbox server-side with human takeover for sensitive steps.
- **Engine relevance:** a **remote full browser** (pattern A) — the opposite end of the design space from Lightpanda-class engines.

### 2.2 Anthropic — computer use and Claude in Chrome
- **What:** *Computer use* (Oct 2024) lets Claude control a screen ([announcement](https://www.anthropic.com/news/3-5-models-and-computer-use)); the **Claude in Chrome** extension began as a pilot with 1,000 Max-plan users (25 Aug 2025) and expanded to more plans, with a Claude Code integration letting developers "build in your terminal, verify in your browser" by reading console errors and DOM state ([Anthropic](https://claude.com/resources/articles/claude-for-chrome)).
- **Tasks inside Anthropic (vendor-reported):** managing calendars, scheduling meetings, drafting email replies, routine expense reports, testing new website features.
- **Benefit/risk:** works in the user's real session (no re-login) at the cost of prompt-injection exposure, which Anthropic quantified (23.6 % → 11.2 % attack success with mitigations) ([Security](Security-and-Trust)).
- **Engine relevance:** *pattern B* — rides the user's Chromium; agent logic and permissions are the product.

### 2.3 Perplexity and the Chromium-based agentic browsers
- **What:** Comet (Perplexity), Atlas (OpenAI), Neon (Opera) are agentic browsers; reporting notes they are **built on Chromium** because a new engine is too resource-intensive ([Fortune](https://fortune.com/2025/10/11/ai-browser-wars-agents-google-perplexity-opera-comet-neon-gemini)).
- **Lesson:** security research by Brave showed indirect prompt injection against Comet ([Brave](https://brave.com/blog/comet-prompt-injection/)) — the browser *is* the attack surface.

### 2.4 Browserbase — cloud browsers for agent builders (customer stories, vendor-reported)

| Customer | Use case | Reported outcome | Source |
|---|---|---|---|
| **Ramp** | finance agents processing receipts | **5M+ receipts/month** | [story](https://www.browserbase.com/blog/case-study-ramp) |
| **Commure** | healthcare claims work | **8,000+ hours** automated in 3 months | [story](https://www.browserbase.com/blog/case-study-commure) |
| **Chronicle** | automation at scale | **100,000 browser sessions/month** | [story](https://www.browserbase.com/blog/case-study-chronicle) |
| **Numeral** | sales-tax compliance | automation across **48 state portals** | [story](https://www.browserbase.com/blog/numeral-automates-sales-tax) |
| **Amplitude** | AI-powered sales demos | **$10M+ in pipeline** | [story](https://www.browserbase.com/blog/how-amplitude-transformed-sales-demos-with-browser-automation) |
| **Hamlet** | monitoring local government meetings | **2,500 meetings checked daily** | [story](https://www.browserbase.com/blog/case-study-hamlet) |
| **Skrypt Health** | triaging EHR lab results | **8,500 results in 30 days** | [story](https://www.browserbase.com/blog/case-study-skrypt-health) |
| **PromptLoop** | web data extraction | **hundreds of thousands of sites/month** | [story](https://www.browserbase.com/blog/case-study-promptloop) |
| **ShopVision** | retail intelligence | **1.2 billion data points** | [story](https://www.browserbase.com/blog/case-study-shopvision) |
| **Microsoft · Google DeepMind** | evaluating computer-use models on real sites | training/evaluation environments | [Microsoft](https://www.browserbase.com/blog/training-computer-use-models-in-the-real-world-with-microsoft) · [DeepMind](https://www.browserbase.com/blog/evaluating-browser-agents) |

Browserbase's own page cites **150 M+ monthly sessions** across its platform (vendor-reported) ([customer stories](https://www.browserbase.com/customer-stories)). **Pattern:** the recurring jobs are *portal automation* (healthcare, tax, government, finance), *web data extraction*, and *agent evaluation* — tasks where **no API exists**, sessions are numerous and **observability (replay, logs)** matters. Independent coverage of the headless-browser-for-agents trend: [The New Stack](https://thenewstack.io/why-headless-browsers-are-a-key-technology-for-ai-agents/).

### 2.5 Cloudflare — Browser Run and Kitesurf
- **What:** managed browser sessions on Workers; **Kitesurf** adds an isolate-based engine with 3–7× lower CPU/memory than a warm Chromium pool (vendor-reported), opened as Apache-licensed software in Nov 2026 ([blog](https://blog.cloudflare.com/kitesurf), [changelog](https://developers.cloudflare.com/changelog/post/2026-11-12-kitesurf-open-source/)).
- **Benefit:** serverless scale and a security-first sandbox; trade-off: no WebGL/video/real TLS fingerprints.

### 2.6 Lexmount / Moli, Lightpanda, Obscura (open-source engines)
- **What:** purpose-built engines marketed on density and cost; Moli's README cites RL and large-scale agent workloads ([Moli](Moli)).
- **Benefit (vendor-reported):** order-of-magnitude lower memory/CPU than Chrome; our independent measurement of Lightpanda found ≈30× memory and ≈20× session-latency advantages ([Speed and Memory](Results-Speed-and-Memory)).

## 3. What the case studies tell us

| Observation | Implication for engines |
|---|---|
| Most revenue-bearing agent work is **portal automation with logins, forms, downloads** | needs Chromium-grade fidelity, persistence, identity → *Pattern C/A* dominates today |
| High-volume **data extraction** dominates session counts | light engines (D) pay off where pages are simple |
| **Observability** (replays, logs, live view) is a product feature | engines need debuggability, not just speed |
| **Security incidents** drive design (human takeover, permissions, SSRF) | agent-native safety features are differentiators |
| **Chromium everywhere** even in "AI browsers" | alternatives win by *specialising*, not replacing |

## 4. Mapping our simulation to these deployments

| Industry practice | Our experiment | Fidelity |
|---|---|---|
| Fleets of short-lived sessions | L0 churn, ramp.session-churn, crawl at 1–50 workers | ✅ good (shape), ⚠️ scale ≪ 150M/month |
| Portal flows (login, multi-step forms) | L3 forms/wizard fixtures | ✅ mechanics; ❌ real auth, MFA, captchas |
| Data extraction at scale | crawl corpus + L7 | ✅/⚠️ |
| Anti-bot & identity | L5 + detector pages | ⚠️ CI IP confounds |
| Observability | none | ❌ |

See [Simulation Strategy and the Reality Gap](Simulation-Strategy-and-Reality-Gap).

## 5. Check your understanding

<details><summary><b>Q1.</b> Why do most agentic browsers use Chromium even though lighter engines exist?</summary>

Compatibility with the real web, the CDP/extension ecosystem, security engineering and embedding APIs; light engines lack iframe/canvas/identity coverage required for logins and complex sites.
</details>

<details><summary><b>Q2.</b> Which deployment pattern would you choose for 1 M simple page extractions per day, and why?</summary>

Pattern D (light engine pool) with Chromium fallback: per-page overhead dominates and pages are simple.
</details>

<details><summary><b>Q3.</b> What is the common property of the Browserbase customer use cases?</summary>

Work humans do through web UIs that lack APIs — portals, forms, document retrieval — at high volume with a need for auditability.
</details>

## References
- OpenAI — Operator — <https://openai.com/index/introducing-operator/> · CUA — <https://openai.com/index/computer-using-agent/> · TechCrunch on Atlas — <https://techcrunch.com/2025/10/21/openai-launches-an-ai-powered-browser-chatgpt-atlas/>
- Anthropic — computer use — <https://www.anthropic.com/news/3-5-models-and-computer-use> · Claude in Chrome — <https://claude.com/resources/articles/claude-for-chrome>
- Fortune — <https://fortune.com/2025/10/11/ai-browser-wars-agents-google-perplexity-opera-comet-neon-gemini> · Brave — <https://brave.com/blog/comet-prompt-injection/>
- Browserbase customer stories — <https://www.browserbase.com/customer-stories> · The New Stack — <https://thenewstack.io/why-headless-browsers-are-a-key-technology-for-ai-agents/>
- Cloudflare — <https://blog.cloudflare.com/kitesurf> · <https://developers.cloudflare.com/changelog/post/2026-11-12-kitesurf-open-source/>
