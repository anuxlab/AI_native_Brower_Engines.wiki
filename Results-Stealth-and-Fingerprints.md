# Results: Stealth and Fingerprints

> [!NOTE]
> **Scope.** The stealth track *measures* how coherent each engine's browser identity is and records what public detector pages say. It does not attempt to defeat any protection. "Stealth" below means *what the engine presents*, not what we did to it.

## 1. What a detector sees: four layers

```mermaid
flowchart TB
    subgraph N[Network layer]
      T[TLS ClientHello → JA3 / JA4]
      H[HTTP/2 SETTINGS & header order → Akamai H2 fingerprint]
      I[IP reputation / ASN]
    end
    subgraph J[JavaScript layer]
      W[navigator.webdriver · plugins · languages · userAgentData]
      G[WebGL / canvas / audio]
      F[native-function integrity · iframe consistency]
    end
    subgraph B[Behaviour layer]
      E[isTrusted · pointer paths · key timing · scroll cadence]
    end
    subgraph C[Cross-layer consistency]
      X[UA says Windows but platform says Linux? TLS says Go but UA says Chrome?]
    end
    N --> C
    J --> C
    B --> C
```

The decisive observation from the literature and from our data: **detection works on inconsistency between layers**, so coherence matters more than any single signal. See [Anti-Bot and Fingerprinting](Anti-Bot-and-Fingerprinting).

## 2. Network layer — TLS fingerprint parity (verified)

We asked [tls.peet.ws](https://tls.peet.ws) what each engine's TLS and HTTP/2 stacks look like, using the [JA4](https://github.com/FoxIO-LLC/ja4) format (`a_b_c`: protocol/ALPN/counts · cipher-suite hash · extension+signature-algorithm hash).

![JA4 comparison](images/fig-ja4.png)
<sub>Figure 8 — Green = segment identical to headed Chromium; red = differs. Values are the measured JA4 strings.</sub>

| Engine | JA4 | Cipher-suite hash (b) | HTTP/2 Akamai hash | Claimed UA |
|---|---|---|---|---|
| Chromium (headed & headless) | `t13d1518h2_8daaf6152771_4980c97edce0` | `8daaf6152771` | `52d84b11737d980aef856699f885ca86` | `Chrome/159` (headless: `HeadlessChrome/159`) |
| **Obscura-stealth** | `t13d1516h2_8daaf6152771_d8a2da3f94cd` | **`8daaf6152771` ✔ same** | **`52d84b11…` ✔ same** | `Chrome/145` on **Windows NT 10.0** |
| Obscura (default) | `t13d1011h1_61a7ad8aa9b6_3fcd1a44f3e3` | differs | — (HTTP/1.1 only) | `Chrome/143` on Windows NT 10.0 |
| Lightpanda | `t13d1710h2_5b57614c22b0_95ca0cbbc74b` | differs | `55cb2bd6…` ✗ | `Lightpanda/1.0` |

**What this verifies**
- Obscura's `-stealth` build reproduces Chrome's **cipher-suite ordering** (segment *b* equal) and **HTTP/2 settings fingerprint**; the remaining difference is two fewer ClientHello fields (`1516` vs `1518`) and a different extension hash. That is *partial* TLS parity — better than every other non-Chromium engine here.
- Obscura's default build negotiates **HTTP/1.1** (`h1`), a very different profile from a browser.
- Lightpanda identifies itself honestly (`Lightpanda/1.0`) and uses a different TLS stack — an *explicit design choice*, consistent with it being a transparent agent runtime rather than a disguise.
- JA3 hashes differ even for the two Chromium runs, because modern Chrome randomises extension order; **JA4 sorts extensions precisely to stay stable** ([JA4 spec](https://github.com/FoxIO-LLC/ja4)).

> [!WARNING]
> Obscura's UA claims **Windows** while the CI host is **Linux**. Cross-layer, that is the kind of inconsistency detectors look for; we could not measure its JS-level `navigator.platform` because the local probe page was blocked by its SSRF guard.

## 3. JavaScript layer — our own probe (Chromium and Lightpanda only)

![Stealth results](images/fig-stealth.png)
<sub>Figure 9 — Left: weighted coherence $C_e$ from the local probe. Right: checks passed on bot.sannysoft.com.</sub>

| Check (weight) | Headed | Headless | Lightpanda | Reading |
|---|:-:|:-:|:-:|---|
| webdriver flag (3) | ✅ | ✅ | ✅ | none expose `navigator.webdriver=true` |
| UA not "Headless" (3) | ✅ | ❌ `HeadlessChrome/159` | ✅ | classic headless tell |
| UA ↔ platform (3) | ✅ | ✅ | ❌ UA has no OS | honest UA ≠ coherent browser identity |
| Client hints (2) | ✅ | ✅ | n/a | |
| Native functions untouched (3) | ✅ | ✅ | ✅ | no patched built-ins |
| iframe consistency (2) | ✅ | ✅ | ✅ | |
| Screen/window sanity (2) | ❌ | ❌ `screen 800×600` | ✅ | CI virtual display geometry |
| WebGL (2) | ❌ `null` | ❌ `null` | ❌ `null` | runner has no GPU — environment, not engine |
| Nav headers browser-like (2) | ✅ | ✅ | ❌ no `upgrade-insecure-requests` | |
| Canvas stable (1) | ✅ | ✅ | ❌ tiny canvas output (114 chars) | no raster canvas |
| **Coherence $C_e$** | **89 %** | **81 %** | **70 %** | |

Session stability: all three produced **one** identical UA/canvas/WebGL/core-count identity across three sessions — a *stable* rather than randomised identity.

## 4. Public detector pages (observations, single run each)

| Page | Headed Chromium | Headless Chromium | Obscura | Obscura-stealth | Lightpanda | servo-fetch |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| bot.sannysoft.com (passed / total) | 29/31 | 26/31 | 27/30 | 27/30 | 23/30 | 👁 (text only) |
| nowsecure.nl (Cloudflare-fronted) | 👁 short page (43 chars) | ⛔ "Just a moment…" | ⛔ "Just a moment…" | 👁 short page (43 chars) | 👁 short page (43 chars) | 👁 (56 chars) |
| browserscan.net | 👁 | 👁 | ⛔* | ⛔* | ⛔* | 👁 |
| CreepJS · incolumitas | 👁 | 👁 | 👁 | 👁 | 👁 | 👁 |

\* The `blocked` label comes from a keyword heuristic and the BrowserScan page title contains "Robot Detection", so these are probably **classifier false positives** — an example of the harness-validity issues in [Threats to Validity](Threats-to-Validity-and-Lessons). CreepJS and incolumitas are recorded as observations only (the scores we tried to scrape were not found; the raw page text is in the archives).

**The nowsecure.nl row is the most interesting observation in the whole track**, and also the most easily over-read. Two configurations — *headless Chromium* (announces `HeadlessChrome`) and *default Obscura* (HTTP/1.1-only TLS profile, see §2) — were shown the interstitial; headed Chromium, Obscura-stealth and Lightpanda were not. It is consistent with detection being driven by **identity coherence** (UA + TLS), but with one run, one CI IP and an undisclosed vendor rule set it is a **hypothesis, not a finding**.

## 5. Captcha-widget execution (official test keys)

| Widget (test key) | Chromium | Lightpanda |
|---|:-:|:-:|
| Cloudflare Turnstile (always-pass test key) | ✅ token issued | ❌ never initialised |
| hCaptcha invisible (test key) | ✅ token issued | ❌ `challenge-error` |

These keys are the vendors' own [Turnstile](https://developers.cloudflare.com/turnstile/troubleshooting/testing/) and [hCaptcha](https://docs.hcaptcha.com/#integration-testing-test-keys) testing facilities: they verify that widget *JavaScript executes*, nothing more. Lightpanda's failure is a **capability limit** (consistent with missing iframe support), and it means flows that gate on such widgets are out of scope for it.

## 6. Behaviour layer

`behavior.trusted-input` — native mouse/keyboard/wheel events generated through CDP — passed for headed Chromium, headless Chromium and Lightpanda: `isTrusted` was true for dispatched mouse moves, clicks and key presses. Whether the *timing distribution* of such events looks human is a separate research question and is not claimed here.

## 7. Conclusions

1. **Stealth is a stack property.** Matching TLS (Obscura-stealth) without matching platform/UA coherence leaves cross-layer tells; matching UA without TLS (default Obscura) is worse.
2. **Honesty vs. disguise is a design axis.** Lightpanda declares itself; Obscura-stealth imitates Chrome. Which is "better" depends on whether the target site is one you are authorised to automate.
3. **CI limits what can be measured**: no GPU ⇒ WebGL checks fail for *every* engine, and datacenter IPs dominate anti-bot outcomes.

## 8. Check your understanding

<details><summary><b>Q1.</b> What does each JA4 segment (<code>a_b_c</code>) encode?</summary>

*a*: protocol (TCP/QUIC), TLS version, SNI presence, number of cipher suites and extensions, ALPN. *b*: truncated hash of the sorted cipher-suite list. *c*: truncated hash of sorted extensions and signature algorithms. Sorting makes it stable against Chrome's extension-order randomisation.
</details>

<details><summary><b>Q2.</b> Why can a fully honest user agent still lower a "coherence" score?</summary>

Coherence tests expect browser-shaped signals (UA contains an OS, `Sec-CH-UA` present). A truthful non-browser UA such as `Lightpanda/1.0` is not wrong, but it is not *browser-shaped*, so a probe designed for Chrome-like identities penalises it. The score is only meaningful relative to a target identity.
</details>

<details><summary><b>Q3.</b> Why do WebGL checks fail for the headed Chromium too?</summary>

GitHub-hosted runners have no GPU; under Xvfb Chromium has no software GL fallback enabled in these flags, so `getContext('webgl')` returns `null`. This is an environment constraint, shared by all engines.
</details>

## References
- JA4 specification & JA3 — <https://github.com/FoxIO-LLC/ja4> · <https://github.com/salesforce/ja3>
- TLS fingerprint echo service — <https://tls.peet.ws>
- bot.sannysoft.com — <https://bot.sannysoft.com> · CreepJS — <https://github.com/abrahamjuliot/creepjs>
- Turnstile testing — <https://developers.cloudflare.com/turnstile/troubleshooting/testing/> · hCaptcha testing — <https://docs.hcaptcha.com/#integration-testing-test-keys>
- Obscura README (stealth mode) — <https://github.com/h4ckf0r0day/obscura>
- User-Agent Client Hints — <https://developer.chrome.com/docs/privacy-sandbox/user-agent/>
