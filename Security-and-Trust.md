# Security and Trust

> An agent browser is a **confused deputy** by construction: it holds the user's authority (cookies, sessions, payment methods) while reading content written by strangers. Engine design, framework design and deployment design must all assume the page is hostile.

## 1. Threat model

```mermaid
flowchart LR
    subgraph Untrusted
      P[Web page content<br/>text · hidden text · images · iframes]
      N[Network responses · redirects]
      U[URLs supplied to the agent]
    end
    subgraph Agent[Agent system]
      L[LLM]
      T[Tools: browser · files · email]
    end
    subgraph Authority[Authority at risk]
      S[Sessions & cookies]
      K[Credentials · payment]
      I[Internal network / metadata services]
    end
    P -->|indirect prompt injection| L
    U -->|SSRF| I
    L --> T --> S & K
    N -->|malicious redirect · DNS rebinding| I
```

| Threat | Mechanism | Primary defence layer |
|---|---|---|
| **Indirect prompt injection** | page text/image smuggles instructions the LLM obeys | agent design, model training, architecture |
| **SSRF** | agent is pointed at internal/loopback/metadata addresses | **engine/network layer** |
| **Credential exfiltration** | injected instructions navigate to account pages and post data | permissions, confirmations, origin policies |
| **Sandbox escape / renderer exploit** | memory-safety bug in engine | process/isolate sandboxing |
| **Session bleed between tasks** | shared cookies/storage | fresh contexts per task |
| **Resource exhaustion** | DOM bombs, 100 MB responses, infinite timers | limits + health checks (our L6 ramps) |

## 2. Prompt injection: the defining problem

*Indirect prompt injection* was formalised by [Greshake et al., 2023](https://arxiv.org/abs/2302.12173) and is ranked first in the [OWASP Top 10 for LLM applications](https://genai.owasp.org/llmrisk/llm01-prompt-injection/). It exploits the fact that, to an LLM, trusted instructions and untrusted content arrive as one token stream.

**Field evidence**
- Brave's security team demonstrated that Perplexity's Comet could be steered by hidden text in a Reddit comment during a "summarise this page" request, leading to email/one-time-password exfiltration; their conclusion was that *"traditional Web security assumptions don't hold for agentic AI"* ([Brave, Aug 2025](https://brave.com/blog/comet-prompt-injection/)). A follow-up showed injections hidden in **screenshots** and a navigation-based attack on another agentic browser ([Brave, Oct 2025](https://brave.com/blog/unseeable-prompt-injections/)): the problem is *systemic* to the category.
- Anthropic's *Claude for Chrome* research preview reports that, in its internal red-teaming (123 test cases across 29 attack scenarios), attacks succeeded **23.6 %** of the time without mitigations and **11.2 %** with them; on a four-type challenge set of browser-specific attacks (hidden DOM form fields, URL text, tab titles) mitigations reduced success from **35.7 % to 0 %**. Anthropic published the numbers to argue that more defence work is needed — permissions, per-site access and confirmations for high-risk actions are its first line of defence ([Anthropic](https://www.anthropic.com/news/claude-for-chrome)).
- Benchmarks: [AgentDojo](https://arxiv.org/abs/2406.13352) (dynamic environment for attacks/defences on tool-using agents), [InjecAgent](https://arxiv.org/abs/2403.02691).

**Compounding risk.** If each untrusted page carries independent injection success probability $p$, then over $n$ pages

$$
\Pr[\text{at least one compromise}]=1-(1-p)^n .
$$

With the *illustrative* $p=0.112$, $n=10$ gives $\approx 0.69$ — which is why per-step mitigation rates that sound good (11 %) are unacceptable for long-running autonomous agents.

**Defence families**

| Defence | Idea | Reference |
|---|---|---|
| **Spotlighting / delimiting** | mark untrusted text so the model can tell it from instructions | [Hines et al.](https://arxiv.org/abs/2403.14720) |
| **Design-level isolation (CaMeL)** | split control flow (trusted) from data flow (untrusted) with capabilities | [Debenedetti et al.](https://arxiv.org/abs/2503.18813) |
| **Confirmations / human-in-the-loop** | ask before sensitive actions; user *takeover* for logins and payments | [OpenAI Operator](https://openai.com/index/introducing-operator/) |
| **Least privilege & site permissions** | per-site allow lists, no cross-tab authority | [Anthropic](https://www.anthropic.com/news/claude-for-chrome) |
| **Classifiers / monitors** | detect suspicious instructions in page content | vendor-specific |

## 3. Engine-level safety features (observed in this study)

| Feature | Where | Evidence |
|---|---|---|
| **SSRF guard (blocks loopback/private ranges)** | Obscura, servo-fetch | blocked our fixtures with explicit errors ([Overview](Results-Overview)) |
| **Fail-closed networking & human hand-off** | Browserr (documented) | `browser_wait_for_user` tool ([Servo agents](Servo-Based-Agents)) |
| **Single network exit with policy** | Kitesurf's *SandboxOutbound* (CORS, headers, cookie jar per page, 403 on policy fail) | [Kitesurf](Kitesurf) |
| **Fresh state per session, blank-frame degradation** | Kitesurf design rules | [Kitesurf](Kitesurf) |
| **Site Isolation** | Chromium/Firefox | [Reis et al.](https://www.usenix.org/conference/usenixsecurity19/presentation/reis) |
| **Private-network policy** | Moli (documented) | [Moli](Moli) |

SSRF deserves emphasis: any agent that takes URLs from a model must *not* be able to reach `127.0.0.1`, link-local metadata addresses or private networks ([OWASP SSRF](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery)). The irony of our experiment is that **the engines with the best SSRF posture were the ones our local harness could not drive** — security defaults interact with testing methodology.

## 4. Isolation granularity: process vs isolate vs context

| Boundary | Cost (our data) | Strength |
|---|---|---|
| OS process per site (Chromium) | ≈53–79 MB marginal per worker; 190 ms per fresh session | strong; hardened for years |
| Single process, many contexts (Lightpanda/Obscura) | ≈1 MB per worker; 7 ms | weaker blast radius if the engine is compromised |
| V8 isolate per page + outbound sandbox (Kitesurf) | vendor: 4.7–7× less memory than Chromium | strong by platform design; no local filesystem/native code |

## 5. Responsible use

1. Automate only sites and accounts you are authorised to use; respect terms of service and `robots.txt`.
2. Never put secrets where page content can reach the model; use scoped, short-lived credentials.
3. Require confirmation for irreversible actions; log every action with the observation that triggered it.
4. Treat "stealth" capabilities as **identity-management features** to be used only with permission, never to evade protections on third-party sites. Our stealth lab measures coherence; it does not solve CAPTCHAs.
5. Run untrusted-URL fetchers with SSRF protection on, always.

## 6. Check your understanding

<details><summary><b>Q1.</b> Why is prompt injection harder than SQL injection?</summary>

SQL has a grammar that separates code from data (parameterised queries). An LLM has no such boundary: instructions and data are both natural language in one context window.
</details>

<details><summary><b>Q2.</b> With $p=0.05$ per page, how many pages until the compromise probability exceeds 50 %?</summary>

$1-(0.95)^n>0.5\Rightarrow n>\ln 0.5/\ln 0.95\approx 13.5$, so about 14 pages.
</details>

<details><summary><b>Q3.</b> Why does an SSRF guard protect an agent browser even if the LLM is perfectly aligned?</summary>

It enforces a network policy outside the model's control; a poisoned page or a URL typo cannot reach internal services regardless of what the model decides.
</details>

## References
- Greshake et al., *Not what you've signed up for* — <https://arxiv.org/abs/2302.12173> · OWASP LLM01 — <https://genai.owasp.org/llmrisk/llm01-prompt-injection/>
- Debenedetti et al., *AgentDojo* — <https://arxiv.org/abs/2406.13352> · Zhan et al., *InjecAgent* — <https://arxiv.org/abs/2403.02691> · Hines et al., *Spotlighting* — <https://arxiv.org/abs/2403.14720> · Debenedetti et al., *CaMeL* — <https://arxiv.org/abs/2503.18813>
- Brave — *Agentic browser security: indirect prompt injection in Perplexity Comet* — <https://brave.com/blog/comet-prompt-injection/> · *Unseeable prompt injections* — <https://brave.com/blog/unseeable-prompt-injections/>
- Anthropic — Claude for Chrome — <https://www.anthropic.com/news/claude-for-chrome> · OpenAI — Operator — <https://openai.com/index/introducing-operator/>
- Reis et al., Site Isolation — <https://www.usenix.org/conference/usenixsecurity19/presentation/reis> · OWASP SSRF — <https://owasp.org/www-community/attacks/Server_Side_Request_Forgery>
