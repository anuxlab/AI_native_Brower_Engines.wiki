# Servo-Based Agents: servo-fetch, servo-agent, Browserr

**Servo** is a Rust browser engine designed for parallelism ([servo.org](https://servo.org/)). Three agent tools wrap it with different philosophies — *a one-shot fetcher*, *a WebDriver-driven agent runtime*, and *a safety-first MCP browser*.

```mermaid
flowchart TB
    S[Servo engine<br/>SpiderMonkey · Stylo · WebRender · html5ever]
    S --> SF[servo-fetch<br/>CLI + MCP · one-shot page → HTML / Markdown / JSON / PNG]
    S --> SA[servo-agent<br/>Python · W3C WebDriver · read_page → Markdown · MCP]
    S --> BR[Browserr<br/>MCP-native · fail-closed networking · human hand-off]
```

## 1. servo-fetch

**What it is.** A single binary (crate `servo-fetch-cli`, v0.15.2 in our run) that loads a URL in Servo and prints the result as HTML, Markdown, JSON or a screenshot, with a *settle* delay for JavaScript, and an MCP mode ([docs.rs](https://docs.rs/crate/servo-fetch-cli/latest)).

**Security posture.** It refuses reserved/private destinations: against our loopback fixtures it exited with code 69 and *"address not allowed: 127.0.0.1"*. That is correct SSRF defence for a fetcher that agents might point at arbitrary URLs ([OWASP SSRF](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery)) but it blocked our local ladder (defect **I2**).

**What we measured (real web only):**

| Metric | Result |
|---|---|
| Pass rate on 39 pages | **28/37 = 0.76** (CI 0.60–0.87); 3 timeouts, 2 blocked |
| Pages it passed that headless Chromium did not | `hn`, `wikipedia-scrape` |
| Pages Chromium passed that it did not | `dailymotion`, `duolingo`, `stackoverflow`, `svelte`, `youtube` |
| Median extra load time | ≈ **3.9 s** vs 0.7 s (Chromium), 0.44 s (Lightpanda) — the slowest, as expected from a full layout/rendering engine plus a 1.5 s settle |
| TLS | not measured separately |

**Interpretation.** Servo is a *real* engine: it spends time on layout and rendering that agent-only engines skip, and it renders more of the web than a subset engine — but our one run does not support a ranking (intervals overlap).

## 2. servo-agent

A Python package that wraps **Servo's WebDriver server** and adds `read_page`, which distils the *post-render* DOM into clean, token-efficient **Markdown** for LLMs, shipping as an **MCP server** ([PyPI](https://pypi.org/project/servo-agent/)). In our run it needed a **separate Servo shell binary** (`servoshell`) that CI did not provide, so every call failed (defect **I6**) — see [Threats to Validity](Threats-to-Validity-and-Lessons). Our MCP driver did discover its tool list at start-up, which confirms the discovery approach works.

## 3. Browserr

An **MCP-native**, Servo-based browser, headless by default, whose documented design emphasises **auditability, fail-closed networking and built-in human hand-off** for CAPTCHAs and payments ([PyPI](https://pypi.org/project/browserr-mcp/)). Its tools include an explicit **`browser_start`** lifecycle call and a **`browser_wait_for_user`** hand-off; our generic MCP driver never started a session, so navigation calls errored (defect **I5**). Browserr is the clearest example of the *safety-first* agent-browser philosophy ([Security and Trust](Security-and-Trust)).

## 4. Comparison

| | servo-fetch | servo-agent | Browserr |
|---|---|---|---|
| Interface | CLI (+ MCP) | MCP over WebDriver | MCP |
| State | stateless per call | session | session with explicit lifecycle |
| Observation | HTML / Markdown / JSON / PNG | **`read_page` Markdown** | MCP tools (read/snapshot) |
| Distinctive feature | settle + formats; SSRF guard | DOM→Markdown distillation | fail-closed + human hand-off |
| Maturity (docs) | 0.15 | alpha | early |
| Our data | real-web only | none | none |

## 5. Why Servo is attractive and where it stalls

1. **Real, modern, embeddable engine** with a memory-safe codebase and reusable components (Stylo, html5ever).
2. **Not Chromium** — a different fingerprint and no CDP; agent tools adapt via WebDriver, MCP or CLI.
3. **Maturity gap**: web-compatibility long tail ([Why So Few](Why-So-Few-Engines)); some sites (YouTube, Dailymotion in our run) fail.

## 6. Check your understanding

<details><summary><b>Q1.</b> What does <code>read_page</code> add on top of WebDriver?</summary>

It converts the rendered DOM into compact Markdown, shrinking the observation the LLM must read (see token-cost models in [Observation and Action Spaces](Observation-and-Action-Spaces)).
</details>

<details><summary><b>Q2.</b> Why did servo-fetch refuse our fixtures?</summary>

Its SSRF protection blocks loopback and private ranges — correct behaviour for a tool exposed to untrusted URLs.
</details>

<details><summary><b>Q3.</b> Why does Browserr's explicit session lifecycle matter?</summary>

It makes state, permissions and human hand-off explicit and auditable — a safety property — but requires agent-side adapters instead of a generic "navigate" call.
</details>

## References
- Servo — <https://servo.org/> · servo-fetch — <https://docs.rs/crate/servo-fetch-cli/latest> · servo-agent — <https://pypi.org/project/servo-agent/> · Browserr — <https://pypi.org/project/browserr-mcp/>
- OWASP SSRF — <https://owasp.org/www-community/attacks/Server_Side_Request_Forgery>
- Model Context Protocol — <https://modelcontextprotocol.io/specification>
