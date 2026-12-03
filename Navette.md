# Navette

> **One line.** A very small Rust program that **drives the WebView your operating system already ships** (WebKitGTK on Linux), instead of bundling Chromium — exposing a loopback **HTTP JSON API** and an **MCP** server for agents.
> **Repo:** <https://github.com/slabbdev/navette> · **Write-up:** <https://dev.to/slabb/594-kb-to-orbit-a-browser-for-ai-agents-with-no-chromium-attached-1odg>

## 1. Architecture

```mermaid
flowchart LR
    A[Agent / MCP client / curl] -- "HTTP JSON on 127.0.0.1" --> N[navette serve<br/>Rust]
    N -- "WebView bindings" --> W[OS WebView<br/>WebKitGTK · WKWebView · WebView2]
    W --> P[Real engine: parse · JS · layout · paint]
    N --> S[Named sessions]
```

Because Navette **delegates the engine to the OS**, it inherits a *real, current* engine (JavaScript, layout, forms, logins) without shipping one — which explains the tiny binary — and also inherits that engine's quirks and platform differences. On Linux it needs WebKitGTK libraries and a display (we used Xvfb).

**API surface (from the project's documentation):** `/health`, `/navigate`, `/read`, `/screenshot`, `/wait`, `/click`, `/type`, evaluate/scroll/hover/key routes, and per-request **session** names; installed with `cargo install navette-browser`. Our driver discovered the evaluate route/body shape by probing because it was not documented in the sources we used.

## 2. What happened in our experiment

The log shows Navette announcing a listener on `127.0.0.1:9222`, yet our **TCP readiness probe never connected within 40 s**, so no test ran (integration defect **I4**, root cause unresolved). Candidate causes to check in a re-run: the `--port` flag semantics, binding before the WebView finished initialising, a main-loop stall under Xvfb, or the probe racing the first `serve` message. A `GET /health` readiness check and an `ss -ltnp` dump would settle it. **No Navette measurements are claimed.**

## 3. Strengths and weaknesses (from architecture, not from our data)

| Strengths | Weaknesses / risks |
|---|---|
| Real engine fidelity at tiny binary size | WebView differs by OS (WebKit on Linux/macOS, Chromium-based WebView2 on Windows) → *behaviour drift across platforms* |
| Logins, forms, JS-built pages work like a browser | Needs display and system libraries; heavier than headless-engine peers at runtime |
| HTTP + MCP surfaces are simple for LLM tools | No CDP: Puppeteer/Playwright ecosystems do not apply |
| Session abstraction in the API | Fingerprint is that of the OS WebView |

## 4. When to use it

Desktop-class agents that need *the platform's real browser* with a minimal footprint to ship; local automation on developer machines; not high-density server fleets.

## 5. Check your understanding

<details><summary><b>Q1.</b> Why is Navette's binary so small?</summary>

It contains no rendering engine; it controls the WebView already installed by the OS.
</details>

<details><summary><b>Q2.</b> What risk does delegating to the OS WebView introduce for reproducible experiments?</summary>

Results depend on the installed WebView version and platform; two machines can behave differently, so versions must be recorded.
</details>

<details><summary><b>Q3.</b> Why was a TCP-only readiness check a poor choice for Navette?</summary>

A socket can accept connections before the application is ready, or the app may bind late for reasons unrelated to HTTP readiness; an application-level `/health` check is the right gate.
</details>

## References
- Navette — <https://github.com/slabbdev/navette> · dev.to write-up — <https://dev.to/slabb/594-kb-to-orbit-a-browser-for-ai-agents-with-no-chromium-attached-1odg>
- WebKitGTK — <https://webkitgtk.org/>
