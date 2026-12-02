# Why Chromium Gets Forked and Optimized — and Others Don't

## 1. The pattern

When a company needs a browser — to ship a product, to automate, to embed — it almost always starts from Chromium. In the AI era this is explicit: reporting on the "AI browser wars" notes that the new agentic browsers (Perplexity's Comet, OpenAI's Atlas, Opera Neon…) are built on Chromium, because building an engine from scratch is prohibitively resource-intensive ([Fortune, Oct 2025](https://fortune.com/2025/10/11/ai-browser-wars-agents-google-perplexity-opera-comet-neon-gemini)). Anthropic's *Claude for Chrome* is an **extension** inside Chrome ([announcement](https://www.anthropic.com/news/claude-for-chrome)); OpenAI's Operator runs a remote browser ([Operator](https://openai.com/index/introducing-operator/)).

## 2. Six structural reasons

```mermaid
flowchart TB
    A[Open source<br/>BSD-style licence] --> X((Chromium<br/>is the default<br/>substrate))
    B[Layered embedding APIs<br/>content layer · CEF · Electron · WebView] --> X
    C[Native automation protocol<br/>CDP → Puppeteer · Playwright] --> X
    D[De-facto web compatibility<br/>sites test against Chrome] --> X
    E[Security engineering<br/>sandbox · Site Isolation · fast patch cadence] --> X
    F[Talent & tooling<br/>DevTools · Perfetto · fuzzers · WPT] --> X
```

1. **Licensing and openness.** The code is open; the build system (GN/Ninja) and test infrastructure are public.
2. **Embeddability.** Chromium is layered: lower layers (`base`, `net`, `v8`, `blink`) → the **content** layer (multi-process browser core, no UI) → embedders: Chrome, Edge, Brave, Opera, Electron, [CEF](https://bitbucket.org/chromiumembedded/cef), Android WebView, **headless shell** ([Chrome headless](https://developer.chrome.com/blog/chrome-headless-shell)). A fork can replace the top layer and keep the engine.
3. **CDP as the ecosystem's lingua franca.** Puppeteer, Playwright and countless agent frameworks target [CDP](https://chromedevtools.github.io/devtools-protocol/); a Chromium fork inherits compatibility for free. Even non-Chromium engines in this wiki (Lightpanda, Obscura, Moli, Kitesurf) implement CDP *to join that ecosystem* ([Protocols](Protocols-CDP-BiDi-MCP)).
4. **Compatibility gravity.** Developers test in Chrome; UA-sniffing and bug-for-bug dependencies make Chrome behaviour the practical spec. An agent running real Chromium meets the *least* surprising web.
5. **Security.** Sandboxing and Site Isolation ([Reis et al.](https://www.usenix.org/conference/usenixsecurity19/presentation/reis)) plus a rapid release/patch cadence. Rebasing on a patched upstream is the cheapest way to stay secure.
6. **Tooling.** Tracing ([Perfetto](https://perfetto.dev/)), fuzzers, symbolisation, DevTools — available to forks.

## 3. The cost side of forking

If a fork carries $P$ patches and upstream releases roughly monthly, the maintenance burden over $N$ releases is approximately

$$
C_{\text{fork}}\;\approx\;N\cdot\bigl(c_0+c_1\,P\,\delta\bigr),
$$

where $c_0$ is fixed rebase/CI overhead, $c_1$ the cost to re-resolve a patch, and $\delta\in[0,1]$ the fraction of patches touched by upstream churn per release. **Deep patches in rendering/networking (high $\delta$) are expensive; shallow ones (flags, embedder code) are cheap.** That is why most Chromium "optimizations" for agents are *configuration and embedder-level*, not engine rewrites.

## 4. What "modified or optimized Chromium" looks like in practice

| Level | Technique | Gain | Cost | Examples |
|---|---|---|---|---|
| 0 | Launch flags (`--headless=new`, `--disable-gpu`, `--no-sandbox` in containers) | modest | none | our baseline |
| 1 | **headless shell** (a slimmer, separate binary) | lower memory/startup than full Chrome | different behaviour from headed Chrome | [Chrome headless](https://developer.chrome.com/blog/chrome-headless-shell) |
| 2 | Pooling & reuse (browser contexts, warm pools) | big for churn | orchestration | cloud browser providers ([Industry](Industry-Case-Studies)) |
| 3 | Embedder-level fork (replace UI layer; add APIs) | product features | rebase on every release | Brave, Edge, Atlas/Comet-style |
| 4 | Engine patches (identity, networking, fingerprint surface) | specialised | highest $\delta$ | anti-detect Chromium/Firefox builds ([More Tools](More-Tools-to-Experiment-With)) |
| 5 | Replace the engine (Lightpanda/Obscura/Moli/Kitesurf) | 10–30× resources | compat gaps | [Part III](AI-Native-Engines-Landscape) |

## 5. Why *not* Gecko or WebKit forks?

| Factor | Blink | Gecko | WebKit |
|---|---|---|---|
| Native automation protocol that the agent ecosystem targets | **CDP** | WebDriver + BiDi | WebDriver / inspector |
| Embedding story | content layer, CEF, Electron, WebView2 | GeckoView | WKWebView, WebKitGTK/WPE |
| Build & contribution friction | large but well documented | large | large |
| Third-party tooling mindshare | highest | lower | lower |

Firefox-based tools exist (e.g. an anti-detect Firefox such as [Camoufox](https://github.com/daijro/camoufox)), but they speak WebDriver/BiDi or Playwright's own protocol and therefore need adapters; the standard agent stack assumes CDP. The emerging cross-browser alternative is [**WebDriver BiDi**](https://w3c.github.io/webdriver-bidi/) ([Protocols](Protocols-CDP-BiDi-MCP)).

## 6. Our experiment as evidence

- **Chromium was the only configuration our harness could drive with zero integration work** — it is the path of least resistance.
- Every non-Chromium engine paid an **integration tax**: SSRF defaults, session semantics, install paths ([Threats to Validity](Threats-to-Validity-and-Lessons)).
- Yet agent-native engines *chose CDP* to reduce that tax — the Chromium ecosystem pulls even its alternatives toward it.

## 7. Check your understanding

<details><summary><b>Q1.</b> Give two reasons a team would fork Chromium rather than Gecko for an agent browser.</summary>

(1) CDP and the Puppeteer/Playwright ecosystem; (2) the content-layer/CEF embedding story and tooling; also compatibility gravity.
</details>

<details><summary><b>Q2.</b> Why are "flags and embedder code" cheap to maintain but rendering patches expensive?</summary>

Upstream refactors touch rendering/networking code constantly (high $\delta$), forcing repeated conflict resolution each release; embedder code lives behind a stable-ish API.
</details>

<details><summary><b>Q3.</b> Claude for Chrome is an extension; Atlas is a Chromium-based browser. What trade-off does each choice make?</summary>

An extension reuses the user's real browser/profile and ships fast but is constrained by the extension API and the browser's permission model; a browser fork controls the full stack (UI, agent surface, security) at the cost of maintaining the fork.
</details>

## References
- Fortune — AI browser wars — <https://fortune.com/2025/10/11/ai-browser-wars-agents-google-perplexity-opera-comet-neon-gemini>
- Anthropic — Claude for Chrome — <https://www.anthropic.com/news/claude-for-chrome> · OpenAI — Operator — <https://openai.com/index/introducing-operator/>
- Chrome for Developers — Headless shell — <https://developer.chrome.com/blog/chrome-headless-shell>
- Chromium Embedded Framework — <https://bitbucket.org/chromiumembedded/cef>
- Chrome DevTools Protocol — <https://chromedevtools.github.io/devtools-protocol/> · WebDriver BiDi — <https://w3c.github.io/webdriver-bidi/>
- Perfetto — <https://perfetto.dev/> · Camoufox — <https://github.com/daijro/camoufox>
