# More Tools to Experiment With

A map of tools **not yet integrated** in our bench (or only referenced), grouped by role. Descriptions summarise each project's own documentation; verify current status before adopting.

## 1. Agent ↔ browser bridges (protocol layer)

| Tool | What it is | Why test it | Link |
|---|---|---|---|
| **Playwright MCP** | MCP server exposing Playwright to LLMs, centred on accessibility-tree snapshots rather than screenshots | measures the *observation size* and protocol overhead of the dominant bridge | <https://github.com/microsoft/playwright-mcp> |
| **chrome-devtools-mcp** | MCP server for Chrome DevTools; also used in Cloudflare's Kitesurf instructions via `--wsEndpoint` | works against *any* CDP endpoint, including engines in this study | <https://github.com/ChromeDevTools/chrome-devtools-mcp> |
| **WebDriver BiDi** | W3C bidirectional automation protocol — the standards-track successor to classic WebDriver | cross-browser path that does not depend on CDP | <https://w3c.github.io/webdriver-bidi/> |
| **WebMCP** | W3C Web Machine Learning CG proposal letting pages expose *tools* to agents | removes DOM scraping for cooperating sites | <https://webmachinelearning.github.io/webmcp/> |

## 2. Agent frameworks

| Tool | Notes | Link |
|---|---|---|
| **Browser Use** | Python framework giving LLMs a browser; pluggable models | <https://github.com/browser-use/browser-use> |
| **Stagehand** | TypeScript SDK from Browserbase mixing code with natural-language `act/extract/observe` | <https://github.com/browserbase/stagehand> |
| **Vercel agent-browser** | CLI browser automation for agents (referenced in the source document that framed this study; verify) | <https://github.com/vercel-labs/agent-browser> |

## 3. Cloud and self-hosted browser fleets

| Tool | Notes | Link |
|---|---|---|
| **Browserbase** | managed headless-browser infrastructure for agents | <https://www.browserbase.com> |
| **Cloudflare Browser Run** (Kitesurf mode) | managed Chromium or Kitesurf behind CDP/MCP | <https://developers.cloudflare.com/browser-run/> |
| **Steel** | open-source browser API for agents (self-hostable) | <https://github.com/steel-dev/steel-browser> |
| **Browserless** | self-hostable Chrome-as-a-service | <https://github.com/browserless/browserless> |
| **Lexmount** | the company behind Moli (managed offering) | <https://github.com/lexmount/moli> |

## 4. Extraction-oriented services

| Tool | Notes | Link |
|---|---|---|
| **Firecrawl** | crawl/scrape to LLM-ready Markdown | <https://github.com/firecrawl/firecrawl> |
| **Jina Reader** | URL → LLM-friendly text | <https://github.com/jina-ai/reader> |

## 5. Identity-focused automation variants (reference points for the stealth lab)

| Tool | Approach | Link |
|---|---|---|
| **Camoufox** | anti-detect **Firefox** build, driven via Playwright | <https://github.com/daijro/camoufox> |
| **Patchright** | patched Playwright for Chromium | <https://github.com/Kaliiiiiiiiii-Vinyzu/patchright> |
| **nodriver** | Python CDP driver without WebDriver artefacts | <https://github.com/ultrafunkamsterdam/nodriver> |

> [!NOTE]
> Include these only as **measurement references** (how coherent can an identity be?) on targets you are authorised to test; see [Security and Trust](Security-and-Trust).

## 6. Independent / emerging engines

| Engine | Notes | Link |
|---|---|---|
| **Ladybird** | from-scratch independent engine (LibWeb/LibJS) | <https://github.com/LadybirdBrowser/ladybird> |
| **Verso** | browser built on Servo | <https://github.com/versotile-org/verso> |
| **Servo** | embeddable Rust engine | <https://servo.org/> |

## 7. Suggested next experiments

1. **Protocol overhead:** the same L2–L3 tasks via raw CDP vs Playwright MCP vs chrome-devtools-mcp; measure bytes and tokens per observation ([Observation and Action Spaces](Observation-and-Action-Spaces)).
2. **Agent-in-the-loop:** plug each engine into Browser Use/Stagehand and run a fixed task set — link engine gaps to task success.
3. **WebMCP fixtures:** pages exposing tools, compared with DOM-scraping runs.
4. **Fleet orchestration:** Steel or Browserless with Lightpanda- vs Chromium-backed workers.
5. **Differential WPT:** a subset of WPT directories across all engines.

## 8. Check your understanding

<details><summary><b>Q1.</b> Why test chrome-devtools-mcp with non-Chromium engines?</summary>

It talks plain CDP, so it is an *independent* client of each engine's CDP implementation — a compatibility probe beyond Puppeteer.
</details>

<details><summary><b>Q2.</b> What would WebMCP change for engine design?</summary>

Pages would expose structured tools via a browser API, so engines need that API (and security prompts) rather than richer rendering; observation cost drops.
</details>

## References
- Playwright MCP — <https://github.com/microsoft/playwright-mcp> · chrome-devtools-mcp — <https://github.com/ChromeDevTools/chrome-devtools-mcp>
- WebMCP — <https://webmachinelearning.github.io/webmcp/> · repo — <https://github.com/webmachinelearning/webmcp>
- Browser Use — <https://github.com/browser-use/browser-use> · Stagehand — <https://github.com/browserbase/stagehand>
- Steel — <https://github.com/steel-dev/steel-browser> · Browserless — <https://github.com/browserless/browserless> · Firecrawl — <https://github.com/firecrawl/firecrawl> · Jina Reader — <https://github.com/jina-ai/reader>
- Camoufox — <https://github.com/daijro/camoufox> · Patchright — <https://github.com/Kaliiiiiiiiii-Vinyzu/patchright> · nodriver — <https://github.com/ultrafunkamsterdam/nodriver>
- Ladybird — <https://github.com/LadybirdBrowser/ladybird> · Verso — <https://github.com/versotile-org/verso>
