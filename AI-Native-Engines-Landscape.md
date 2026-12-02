# AI-Native Engines — Landscape and Taxonomy

## 1. What makes an engine "AI-native"?

Not a marketing label — a set of **design decisions** that differ from a human-facing browser:

1. **Observation-first output** — return HTML/Markdown/JSON/AX tree, not (only) pixels.
2. **Throw away what agents don't use** — compositor, GPU process, multi-process isolation, UI.
3. **Cheap, many sessions** — milliseconds and megabytes per session, not seconds and hundreds of MB.
4. **Machine interfaces** — CDP for the existing ecosystem, and increasingly **MCP** or HTTP-JSON for direct LLM tool use ([Protocols](Protocols-CDP-BiDi-MCP)).
5. **Agent-oriented safety** — SSRF guards, fail-closed networking, human hand-off for payments/CAPTCHAs ([Security and Trust](Security-and-Trust)).

![Landscape map](images/fig-landscape-map.png)

## 2. Taxonomy along six axes

| Axis | Options | Engines |
|---|---|---|
| **Rendering** | none · on-demand layout · full | Lightpanda, Obscura-default (none/approx.) · Moli, Kitesurf (on-demand) · servo-fetch, Navette (full) |
| **JS runtime** | V8 · Boa · SpiderMonkey · JavaScriptCore (OS) | Lightpanda, Obscura, Moli (V8) · Kitesurf (V8 isolates for page script + Boa for `eval`) · Servo family (SpiderMonkey) · Navette (OS WebView) |
| **Process model** | single process · isolate/serverless · multi-process | Lightpanda, Obscura · Kitesurf · Chromium/Servo/WebView |
| **Interface** | CDP · HTTP-JSON · MCP · CLI | Lightpanda, Obscura, Moli, Kitesurf (CDP) · Navette (HTTP + MCP) · Browserr, servo-agent (MCP) · servo-fetch (CLI + MCP) |
| **Deployment** | local binary · serverless/edge · OS-embedded | most · Kitesurf · Navette |
| **Identity policy** | honest · imitating Chrome | Lightpanda (`Lightpanda/1.0`) · Obscura-stealth (Chrome UA + TLS shaping) |

## 3. At a glance: the engines in this study

| Engine | Language / core | Verified by us? | Headline strength | Headline limitation |
|---|---|---|---|---|
| [**Lightpanda**](Lightpanda) | Zig · V8 · html5ever · libcurl | ✅ full ladder | 13–33× cheaper sessions & memory | no iframe/canvas/workers; 16 targets/process |
| [**Obscura**](Obscura) | Rust · V8 (deno_core) | 🟡 real-world + TLS only | stealth TLS mimicry, MCP, CDP drop-in | SPA rendering gaps; SSRF default blocks local tests |
| [**Moli**](Moli) | Rust · V8 · Servo/Stylo | ❌ did not start | layout on demand; CDP + WebDriver + BiDi | not evaluated here |
| [**Kitesurf**](Kitesurf) | Blitz · Stylo · Boa · V8 isolates (Wasm on Workers) | ❌ no result | serverless, stateless, isolate-per-page | no video/WebGL/TLS fingerprints |
| [**Navette**](Navette) | Rust · OS WebView | ❌ not ready | real engine (WebKit), tiny binary | needs display/WebView libs; platform variance |
| [**servo-fetch**](Servo-Based-Agents) | Servo | 🟡 real-world only | single binary, rich output formats | slowest in our run; SSRF guard |
| [**servo-agent**](Servo-Based-Agents) | Servo + WebDriver + MCP | ❌ needs servoshell | `read_page` Markdown distillation | alpha |
| [**Browserr**](Servo-Based-Agents) | Servo + MCP | ❌ session start | fail-closed safety, human hand-off | needs session adapter |
| [**Chromium**](Chromium-Baselines) | Blink · V8 | ✅ | completeness, CDP reference | 25 processes, ≈0.7–1 GB |

## 4. How the pieces fit into an agent system

```mermaid
flowchart LR
    LLM[LLM agent] --> FW[Framework / MCP client]
    FW -->|CDP| E1[Lightpanda · Obscura · Moli · Kitesurf · Chromium]
    FW -->|HTTP-JSON| E2[Navette]
    FW -->|MCP stdio| E3[Browserr · servo-agent · servo-fetch --mcp]
    E1 & E2 & E3 --> WEB[(The web)]
    E1 -. identity .- NET[TLS · UA · IP · fingerprint]
```

## 5. Reading the next chapters

Each engine chapter follows the same template: **architecture → strengths → weaknesses → what we measured → when to use it → check-your-understanding → sources**. Facts labelled *vendor-reported* are claims from the project's documentation that we did not reproduce.

## 6. Check your understanding

<details><summary><b>Q1.</b> Name three design decisions that make an engine "AI-native".</summary>

Observation-first output (HTML/Markdown/AX), dropping rendering/compositing/GPU and multi-process machinery, very cheap sessions, machine-oriented interfaces (CDP/MCP/HTTP), and agent-oriented safety defaults.
</details>

<details><summary><b>Q2.</b> Why do so many agent-native engines expose CDP although they are not Chromium?</summary>

Because the tooling ecosystem (Puppeteer, Playwright, agent frameworks) targets CDP; speaking it is the cheapest route to adoption.
</details>

<details><summary><b>Q3.</b> Why can an engine with no renderer still support clicks?</summary>

Either through synthetic DOM events (`el.click()`), or by computing layout *on demand* for hit-testing (Moli) — a design choice, not a necessity of rendering everything.
</details>

## References
- Lightpanda — <https://github.com/lightpanda-io/browser> · Obscura — <https://github.com/h4ckf0r0day/obscura> · Moli — <https://github.com/lexmount/moli>
- Cloudflare, *Introducing Kitesurf* — <https://blog.cloudflare.com/kitesurf> · docs — <https://developers.cloudflare.com/browser-run/kitesurf/>
- Navette — <https://github.com/slabbdev/navette> · servo-fetch — <https://docs.rs/crate/servo-fetch-cli/latest> · servo-agent — <https://pypi.org/project/servo-agent/> · Browserr — <https://pypi.org/project/browserr-mcp/>
