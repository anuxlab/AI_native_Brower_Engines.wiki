# Agent Frameworks and Browser Stacks

Frameworks sit between the LLM and the protocol ([stack diagram](Protocols-CDP-BiDi-MCP)). They decide *how the page is shown to the model* and *how actions are executed* — and they inherit the engine's limits.

## 1. Landscape

| Framework | Language | Core idea | Observation | Engine binding | Link |
|---|---|---|---|---|---|
| **Playwright MCP** | TypeScript | MCP server over Playwright; structured accessibility snapshots instead of screenshots | AX snapshot (+optional vision) | Chromium/Firefox/WebKit via Playwright | <https://github.com/microsoft/playwright-mcp> |
| **chrome-devtools-mcp** | TypeScript | MCP server for Chrome DevTools; accepts any CDP `--wsEndpoint` (as in Cloudflare's Kitesurf docs) | DevTools data: DOM, console, network, screenshots | any CDP engine | <https://github.com/ChromeDevTools/chrome-devtools-mcp> |
| **Browser Use** | Python | LLM agent loop with a browser tool | DOM + AX + screenshots | CDP/Playwright | <https://github.com/browser-use/browser-use> |
| **Stagehand** (Browserbase) | TypeScript | `act`/`extract`/`observe` primitives mixing code and natural language | DOM/AX | Playwright/CDP, Browserbase sessions | <https://github.com/browserbase/stagehand> |
| **WebArena / BrowserGym** | Python | research harnesses with unified spaces | AX/HTML/screenshots | Playwright | <https://arxiv.org/abs/2412.05467> |

## 2. Anatomy of a framework loop

```mermaid
flowchart TD
    G[Goal] --> O[Observe<br/>AX / Markdown / screenshot]
    O --> P[LLM plans next action]
    P --> A[Act via protocol<br/>click · type · navigate · tool]
    A --> V{Verify / settled?}
    V -- no --> O
    V -- done --> R[Result]
    A -. errors, timeouts, popups .-> E[Recovery policy]
    E --> O
```

Typical failure sources are *engine-level*: missing events (the page never settles), canvas/iframe content invisible to the AX tree, shadow DOM text invisible to extractors, dialogs that block the event loop. Our ladder isolates each of these — an agent framework can **query a per-engine capability profile** (the `skip` reasons and ✅/❌ matrix) before routing a task.

## 3. Engine routing: a practical pattern

```mermaid
flowchart LR
    T[Task] --> C{Needs iframes · canvas · captcha widget · screenshots?}
    C -- no --> L[Light engine pool<br/>Lightpanda-class · cheap]
    C -- yes --> F[Chromium pool]
    L -- "empty page / error / missing element" --> F
```

*Escalate on failure*: try the cheap engine, verify content (minimum text, expected selector), fall back to Chromium. With ≈30× memory advantage and ≈20× faster sessions (our data), even a 30 % fallback rate leaves a large saving:

$$
\bar C = p\,C_L + (1-p)\,C_L + p\,C_C \;=\; C_L + p\,C_C,\qquad p=\text{fallback probability}.
$$

If $C_L=C_C/30$ and $p=0.3$, then $\bar C = C_C(1/30+0.3)\approx 0.33\,C_C$ — a 3× saving, and $p$ is the quantity to minimise with better engines or better routing.

## 4. Check your understanding

<details><summary><b>Q1.</b> Why does Playwright MCP prefer accessibility snapshots?</summary>

They are compact, structured and text-only, so they cost fewer tokens than screenshots and avoid needing a vision model for basic navigation.
</details>

<details><summary><b>Q2.</b> What is escalate-on-failure routing and what must the verifier check?</summary>

Run on a cheap engine first and fall back to Chromium if verification fails; the verifier must check *content* (minimum text, expected elements, no challenge page), not just HTTP success.
</details>

<details><summary><b>Q3.</b> Using the formula above, what fallback rate makes the routed fleet cost 50 % of an all-Chromium fleet, if $C_L=C_C/30$?</summary>

$0.5=1/30+p\Rightarrow p\approx 0.47$.
</details>

## References
- Playwright MCP — <https://github.com/microsoft/playwright-mcp> · chrome-devtools-mcp — <https://github.com/ChromeDevTools/chrome-devtools-mcp>
- Browser Use — <https://github.com/browser-use/browser-use> · Stagehand — <https://github.com/browserbase/stagehand>
- BrowserGym — <https://arxiv.org/abs/2412.05467> · Cloudflare, Kitesurf (chrome-devtools-mcp usage) — <https://blog.cloudflare.com/kitesurf>
