# Protocols: CDP, WebDriver BiDi, MCP (and WebMCP)

An agent never touches a rendering engine directly; it speaks a **protocol**. The protocol decides what is observable, what is controllable, how much it costs per step, and whether an alternative engine can plug in at all.

![Agent stack](images/fig-agent-stack.png)

## 1. The four families

| Protocol | Layer | Transport | Who speaks it | Strength | Weakness |
|---|---|---|---|---|---|
| **CDP** — [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/) | engine-level, JSON-RPC style with *domains* (`Page`, `DOM`, `Runtime`, `Network`, `Input`, `Accessibility`, `Target`…) | WebSocket | Chromium natively; Lightpanda, Obscura, Moli, Kitesurf re-implement a subset | richest control; Puppeteer/Playwright/Chrome-DevTools-MCP ecosystem | de-facto, Chromium-defined; subsets differ per engine |
| **W3C WebDriver** — [spec](https://www.w3.org/TR/webdriver2/) | HTTP request/response commands | HTTP | all major browsers; Selenium; Servo | standardised, cross-browser | one-way, chatty, limited events |
| **WebDriver BiDi** — [spec](https://w3c.github.io/webdriver-bidi/) | bidirectional events + commands | WebSocket | Firefox, Chromium (via chromedriver), Moli | standards-track successor combining WebDriver's portability with CDP-like events | still maturing |
| **MCP** — [Model Context Protocol](https://modelcontextprotocol.io/specification) | *tool layer for LLM clients* | stdio / HTTP | Playwright MCP, chrome-devtools-mcp, Browserr, servo-agent, Obscura, Navette | LLM-native: tool schemas the model can read | tool names/semantics are not standardised across browsers |
| **WebMCP** — [proposal](https://webmachinelearning.github.io/webmcp/) | *page-side* tool API | in-page JS | cooperating websites | removes scraping | proposal stage |

## 2. How a CDP session works (and why alternative engines find it hard)

```mermaid
sequenceDiagram
    participant C as Client (Puppeteer)
    participant B as Browser (CDP server)
    participant T as Target (page)
    C->>B: Target.createTarget {url:"about:blank"}
    B-->>C: {targetId}
    C->>B: Target.attachToTarget {targetId, flatten:true}
    B-->>C: {sessionId}
    C->>T: (sessionId) Page.enable · Runtime.enable · Network.enable
    C->>T: Page.navigate {url}
    T-->>C: Page.frameNavigated · Page.lifecycleEvent(load) · Runtime.executionContextCreated
    C->>T: Runtime.evaluate {expression, awaitPromise:true}
    T-->>C: {result:{type,value}}
```

A client library depends on **sessions, targets, domain enabling and event ordering**, not just commands — the same observation we made building the [toy engine](Building-an-Optimized-Engine). Lightpanda's explicit *"Cannot have more than 16 targets at a time"* is a CDP-level resource limit surfacing through `Target.createTarget` ([Scale](Results-Scale-and-Breaking-Points)).

## 3. A cost model for one agent step

Let $b_o$ be the observation size in bytes, $\tau\approx 4$ bytes/token a rough rule for English text (model-dependent), $n_r$ the number of round-trips and $L$ per-round-trip latency. One step costs

$$
\text{tokens}_{\text{step}}\approx \frac{b_o}{\tau},\qquad 
T_{\text{step}} = T_{\text{engine}} + n_r L + T_{\text{LLM}}\!\left(\frac{b_o}{\tau}\right),
$$

where $T_{\text{LLM}}$ grows with input tokens. Protocol choice moves all three terms: CDP gives the agent *fine-grained* control but requires several round-trips per step; MCP tools collapse them into one call that returns an already-distilled observation (e.g. servo-agent's `read_page` Markdown), trading flexibility for tokens and latency.

## 4. Interface patterns used by the engines in this study

| Pattern | Examples | Consequence |
|---|---|---|
| **Engine speaks CDP** | Lightpanda, Obscura, Moli, Kitesurf | plug into Puppeteer/Playwright/chrome-devtools-mcp; *must* match CDP semantics |
| **Engine speaks WebDriver/BiDi too** | Moli | portable to Selenium and BiDi clients |
| **Engine is an MCP server** | Browserr, servo-agent, Obscura (built-in), Navette | model-native; needs per-engine adapters in a generic harness |
| **One-shot CLI** | servo-fetch | simplest; stateless; no interaction |
| **Vendor HTTP JSON** | Navette | easy for scripts; no ecosystem |

## 4.1 What our harness learned

- A *generic* MCP driver that maps tools by name patterns discovered **tool lists** successfully for both MCP engines, but could not know **lifecycle semantics** (`browser_start`), so calls failed ([Servo-Based Agents](Servo-Based-Agents)).
- CDP uniformity worked: the *same* Puppeteer code ran unchanged against Chromium and Lightpanda for 93 tests.
- Therefore the practical rule: **standardise on CDP for engine benchmarking; use MCP at the agent layer**, with per-engine session adapters.

## 5. WebMCP: moving the tool boundary into the page

The [WebMCP proposal](https://webmachinelearning.github.io/webmcp/) (a Web Machine Learning Community Group effort; [repository](https://github.com/webmachinelearning/webmcp)) lets a page *declare tools* — functions with schemas — that an in-browser or connected agent can call, instead of scraping the DOM and simulating clicks. Moli's README describes native WebMCP support ([Moli](Moli)); Cloudflare's tag index lists WebMCP among its topics. The research implication: observation/action design shifts from *"recognise the UI"* to *"negotiate a capability"* — see [Research Directions](Research-Directions).

## 6. Check your understanding

<details><summary><b>Q1.</b> Why can't a new engine just implement <code>Runtime.evaluate</code> and call itself Puppeteer-compatible?</summary>

Puppeteer expects target/session semantics and an ordered stream of events (`Target.attachedToTarget`, execution contexts, lifecycle events). Missing or mis-ordered events cause hangs even if each command works.
</details>

<details><summary><b>Q2.</b> When is MCP preferable to CDP for an LLM agent?</summary>

When you want one tool call to return a distilled observation or perform a compound action (lower tokens and fewer round-trips), and when the LLM host natively supports MCP tools.
</details>

<details><summary><b>Q3.</b> What does WebDriver BiDi add over classic WebDriver?</summary>

A bidirectional WebSocket channel with events (console, network, navigation), closing the gap with CDP while remaining a W3C standard.
</details>

## References
- Chrome DevTools Protocol — <https://chromedevtools.github.io/devtools-protocol/>
- W3C WebDriver — <https://www.w3.org/TR/webdriver2/> · WebDriver BiDi — <https://w3c.github.io/webdriver-bidi/>
- Model Context Protocol specification — <https://modelcontextprotocol.io/specification>
- WebMCP — <https://webmachinelearning.github.io/webmcp/> · <https://github.com/webmachinelearning/webmcp>
- Puppeteer — <https://pptr.dev> · Playwright — <https://playwright.dev>
