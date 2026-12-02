# Obscura

> **One line.** A Rust headless browser that runs **real JavaScript in V8** (via `deno_core`), speaks CDP as a Puppeteer/Playwright drop-in, ships an **MCP server**, and offers a **stealth** build with TLS/fingerprint shaping.
> **Repo:** <https://github.com/h4ckf0r0day/obscura>

## 1. Architecture (from the README)

```mermaid
flowchart LR
    C[Puppeteer · Playwright · MCP client] -->|CDP / MCP| S[Obscura server]
    S --> DOM[Own DOM + Web API layer]
    DOM <--> V8[V8 via deno_core]
    S --> NET[Network stack<br/>default: HTTP/1.1 · stealth: Chrome-shaped TLS + HTTP/2]
    S --> G[SSRF guard<br/>blocks private/loopback by default]
    S --> ST[Stealth: tracker blocking · fingerprint shaping]
```

Key documented features: V8 through `deno_core`, a CDP surface compatible with Puppeteer/Playwright, a built-in MCP server for direct agent integration, a *stealth* mode/build, and **private-network protection** with an explicit opt-in ([README](https://github.com/h4ckf0r0day/obscura)). The README also reports large resource savings against Chrome (tens of MB vs hundreds; roughly an order of magnitude faster page loads) — *vendor-reported*, not reproduced by us.

## 2. What we measured (version 0.2.8)

| Test | Result |
|---|---|
| Start time | **≈0.34–0.39 s** (fastest start among the engines that ran) |
| Local ladder | ❌ blocked entirely: *"private/internal IP"* — the SSRF guard blocked `127.0.0.1` fixtures (integration issue **I1**) |
| Real-world pages (39) | default **28/36** (0.78, CI 0.62–0.88) · stealth **29/36** (0.81, CI 0.65–0.90) |
| Pages Chromium passed but Obscura did not | `airbnb`, `booking`, `duolingo`, `stackoverflow`, `youtube` (SPA-heavy) |
| Pages Obscura passed but headless Chromium did not | `hn`, `wikipedia-scrape` (+ `nytimes` for stealth) |
| TLS (JA4) | stealth `t13d1516h2_8daaf6152771_d8a2da3f94cd` — **cipher-suite segment and HTTP/2 hash match Chrome**; default `t13d1011h1_…` is HTTP/1.1-only |
| UA | `Chrome/143` (default) / `Chrome/145` (stealth) on **Windows NT 10.0**, although the host was Linux |
| Detector pages | sannysoft 27/30 (both builds); Cloudflare-fronted `nowsecure.nl`: default ⛔ challenged, stealth passed through |

See [Stealth](Results-Stealth-and-Fingerprints) and [Real-World](Results-Real-World-Pages).

## 3. Strengths

- **Documented, working network-level stealth**: TLS cipher-suite ordering and HTTP/2 fingerprint identical to Chrome in the stealth build (verified against [tls.peet.ws](https://tls.peet.ws)).
- **Fast start and small footprint** (vendor-reported footprint; start measured).
- **Agent-native extras**: MCP server, CDP compatibility.
- **Secure-by-default networking** (SSRF guard).

## 4. Weaknesses and risks

- **SPA fidelity**: Airbnb returned ≈69 characters of text and Duolingo a 404-style page in our run — consistent with earlier public reports.
- **Identity incoherence risk**: Windows UA on Linux; mismatched client hints would be a cross-layer tell ([Anti-Bot](Anti-Bot-and-Fingerprinting)).
- **Integration friction**: SSRF default breaks local test harnesses until the documented opt-in is used.
- **Young project** (0.x versions; flags change).

## 5. When to use it

| Good fit | Poor fit |
|---|---|
| Scraping/agent tasks where TLS identity matters and pages are not SPA-heavy | Complex SPAs, drag-and-drop UIs |
| MCP-native agent integrations | local test benches without the private-network opt-in |

> [!IMPORTANT]
> Obscura's stealth features are *identity features*. Use them only on sites you are authorised to automate; see [Responsible use](Security-and-Trust#responsible-use).

## 6. Check your understanding

<details><summary><b>Q1.</b> Why did the local ladder fail entirely for Obscura even though it browses the public web fine?</summary>

Its SSRF guard blocks private/loopback destinations by default; our fixture server is on `127.0.0.1`. The engine behaved correctly; our harness did not enable the documented opt-in.
</details>

<details><summary><b>Q2.</b> What does "cipher-suite segment equal but extension segment different" tell us about the stealth build?</summary>

It reproduces Chrome's cipher ordering and HTTP/2 settings but not the exact extension set/signature algorithms — partial TLS parity, closer than any other non-Chromium engine we measured.
</details>

<details><summary><b>Q3.</b> Why is a Windows UA on a Linux host a risk?</summary>

Detectors compare layers; `navigator.platform` / client-hint platform / font and rendering traits will say Linux while the UA says Windows — an inconsistency that signals automation.
</details>

## References
- Obscura README — <https://github.com/h4ckf0r0day/obscura> · deno_core — <https://github.com/denoland/deno_core>
- JA4 — <https://github.com/FoxIO-LLC/ja4> · tls.peet.ws — <https://tls.peet.ws>
- OWASP SSRF — <https://owasp.org/www-community/attacks/Server_Side_Request_Forgery>
