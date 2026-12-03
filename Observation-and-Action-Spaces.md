# Observation and Action Spaces

How an agent *perceives* a page and *acts* on it is as important as the engine. Different engines make different representations cheap.

## 1. Observation representations

| Representation | What it is | Pros | Cons | Engine support |
|---|---|---|---|---|
| **Raw HTML** | serialized DOM | complete | huge, noisy (scripts, styles) | all |
| **Pruned/ranked HTML** | candidate elements filtered by a ranker | smaller; used in [Mind2Web](https://arxiv.org/abs/2306.06070) (MindAct) | needs a ranker | engine-independent |
| **Accessibility (AX) tree** | role/name/state tree from the flat tree | compact, semantic, shadow-DOM-aware | depends on engine's AX implementation | Chromium (CDP `Accessibility`), partial elsewhere; used by [Playwright MCP](https://github.com/microsoft/playwright-mcp) and by [WebArena](https://arxiv.org/abs/2307.13854) agents |
| **Markdown/text distillation** | readability-style extraction | very token-efficient | loses structure/controls | servo-fetch, servo-agent `read_page`, Moli, Firecrawl/Jina |
| **Screenshot (+ Set-of-Mark)** | pixels with numbered overlays | works on any UI; used by [VisualWebArena](https://arxiv.org/abs/2401.13649), [WebVoyager](https://arxiv.org/abs/2401.13919), [SeeAct](https://arxiv.org/abs/2401.01614) | needs rendering; costly vision tokens | engines with raster (Chromium, Moli `--layout`, Kitesurf) |
| **Hybrid** | AX/DOM + screenshot | robust | most tokens | Chromium-class |

[Set-of-Mark prompting](https://arxiv.org/abs/2310.11441) overlays numbered marks on image regions so a vision-language model can refer to elements by ID — the bridge between pixels and actions.

## 2. Why representation interacts with the engine

```mermaid
flowchart LR
    A[Engine has layout?] -->|no| B[HTML · Markdown · DOM-derived AX]
    A -->|on demand| C[+ element boxes for click grounding]
    A -->|full raster| D[+ screenshots · Set-of-Mark]
```

- **No rendering ⇒ no screenshots.** Lightpanda-class engines force a *text/DOM* observation policy.
- **Shadow DOM** breaks `innerText`-based extraction but not the AX tree (our `ui.shadow-ax` passed on both Chromium and Lightpanda; `ui.shadow-text` was a *test bug*, [Threats](Threats-to-Validity-and-Lessons)).
- **Dynamic pages** need a notion of *"settled"*: our fixtures end by writing `OK:…`; real agents poll for network idle or DOM stability — a major source of flakiness.

## 3. Token-cost model

If a page has $E$ interactive elements and the observation lists each as a line of $\ell$ characters,

$$
b_o\approx E\,\ell+b_{\text{text}},\qquad \text{tokens}\approx b_o/\tau,
$$

versus raw HTML where $b_o$ includes every tag, attribute, inline script and style (typically an order of magnitude larger for modern pages — *measure it for your target sites*; we did not publish numbers because our fixtures are too small to be representative). Work such as [Agent-E](https://arxiv.org/abs/2407.13032) (DOM distillation) and [AgentOccam](https://arxiv.org/abs/2410.13825) (aligning observation/action spaces with what LLMs are good at) shows that **observation engineering is a first-order lever on agent success**, often more than model size.

## 4. Action spaces

| Style | Example | Grounding | Notes |
|---|---|---|---|
| **Element-ID actions** | `click(17)`, `type(23,"…")` | IDs from AX tree/SoM | robust to layout; needs consistent IDs per step |
| **Selector actions** | `click("#submit")` | CSS/XPath | brittle across page changes |
| **Coordinate actions** | `click(x,y)`, `scroll(dy)` | screenshots | model-agnostic; used by computer-use agents ([CUA](https://openai.com/index/computer-using-agent/), [Anthropic computer use](https://www.anthropic.com/news/3-5-models-and-computer-use)) |
| **Code/program actions** | model writes Playwright code | any | powerful; security-sensitive ([WebAgent](https://arxiv.org/abs/2307.12856) uses program synthesis) |
| **API/tool actions** | WebMCP tools; site APIs | schema | most reliable when available ([Beyond Browsing](https://arxiv.org/abs/2410.16464)) |

### What our L3/L4 tests say about action fidelity

| Capability | Chromium | Lightpanda |
|---|---|---|
| Native pointer click (`Input.dispatchMouseEvent`) | ✅ trusted | ✅ trusted (fixtures with layout approximations) |
| Typing into controlled inputs, validation | ✅ | ✅ |
| Hover, dialogs | ✅ | ✅ |
| Wheel scrolling to trigger `IntersectionObserver` | ✅ | ✅ (but slower at scale) |
| Iframe interactions | ✅ | ❌ |

## 5. Practical guidance

1. **Prefer AX/Markdown observations** for engines without raster; keep screenshots for fallback.
2. **Always deep-walk shadow roots** (or use the AX tree) when extracting text.
3. **Use element IDs, not selectors**, and re-observe after each action.
4. **Design settle logic explicitly** (network idle + DOM quiet + timeout).
5. **Log the observation size per step**; it is your cost meter.

## 6. Check your understanding

<details><summary><b>Q1.</b> Why does an engine without layout constrain the observation policy?</summary>

Screenshots and coordinate grounding require geometry and pixels. Without them the agent must rely on DOM/AX/Markdown observations and element-ID or selector actions.
</details>

<details><summary><b>Q2.</b> Why is the AX tree attractive for shadow DOM?</summary>

It is computed from the composed (flat) tree, so shadow content and slots appear in the tree, unlike `innerText` on the light tree.
</details>

<details><summary><b>Q3.</b> What is Set-of-Mark prompting?</summary>

Overlaying alphanumeric marks on segmented image regions so a multimodal model can name regions by ID ([Yang et al.](https://arxiv.org/abs/2310.11441)).
</details>

## References
- Deng et al., *Mind2Web* — <https://arxiv.org/abs/2306.06070> · Zhou et al., *WebArena* — <https://arxiv.org/abs/2307.13854> · Koh et al., *VisualWebArena* — <https://arxiv.org/abs/2401.13649>
- He et al., *WebVoyager* — <https://arxiv.org/abs/2401.13919> · Zheng et al., *SeeAct* — <https://arxiv.org/abs/2401.01614> · Yang et al., *Set-of-Mark* — <https://arxiv.org/abs/2310.11441>
- Abuelsaad et al., *Agent-E* — <https://arxiv.org/abs/2407.13032> · Yang et al., *AgentOccam* — <https://arxiv.org/abs/2410.13825> · Gur et al., *WebAgent* — <https://arxiv.org/abs/2307.12856> · Song et al., *Beyond Browsing* — <https://arxiv.org/abs/2410.16464>
- Playwright MCP — <https://github.com/microsoft/playwright-mcp> · OpenAI CUA — <https://openai.com/index/computer-using-agent/> · Anthropic computer use — <https://www.anthropic.com/news/3-5-models-and-computer-use>
