# Anti-Bot and Fingerprinting — Theory and Measurements

> **Scope.** This chapter explains *how identity is observed* and what our experiments measured. It is not a guide to evading protections; see [Responsible use](Security-and-Trust).

## 1. Detection as a classification problem

A bot-management system observes a feature vector $x$ from several layers and scores the probability that a request is automated:

$$
\Pr(\text{bot}\mid x)=\sigma\!\left(\beta_0+\sum_{k}\beta_k\,\phi_k(x)\right),\qquad
\phi_k\in\{\text{TLS},\ \text{HTTP/2},\ \text{headers},\ \text{JS},\ \text{behaviour},\ \text{IP/ASN},\ \text{consistency}\}.
$$

Two properties matter more than any single feature:

1. **Cross-layer consistency features** (does the TLS stack match the claimed browser? does `navigator.platform` match the UA?) carry a large weight because they are hard to fake simultaneously.
2. **Reputation priors** (IP, ASN, history) dominate in practice: datacenter IPs start with a high prior regardless of engine quality — our CI runs inherit this.

## 2. The layers

| Layer | Signals | Standard/Reference | What we measured |
|---|---|---|---|
| **TLS** | cipher suites, extensions, ALPN, groups | [JA3](https://github.com/salesforce/ja3) → [JA4](https://github.com/FoxIO-LLC/ja4) | JA4 for 5 configs ([Stealth](Results-Stealth-and-Fingerprints)) |
| **HTTP/2** | SETTINGS, window updates, pseudo-header order (Akamai-style hash) | [Shuster, *Passive fingerprinting of HTTP/2 clients*](https://www.blackhat.com/docs/eu-17/materials/eu-17-Shuster-Passive-Fingerprinting-Of-HTTP2-Clients-wp.pdf) | Obscura-stealth hash = Chromium's |
| **HTTP headers** | order, `Sec-Fetch-*`, `Sec-CH-UA`, `Accept-Language` | [UA Client Hints](https://developer.chrome.com/docs/privacy-sandbox/user-agent/) | `nav-headers` probe |
| **JavaScript** | `navigator.webdriver`, plugins, `userAgentData`, WebGL, canvas, native-function integrity, iframe consistency | [CreepJS](https://github.com/abrahamjuliot/creepjs), [sannysoft](https://bot.sannysoft.com) | 18 weighted checks |
| **Behaviour** | pointer paths, key timing, `isTrusted`, scroll cadence | vendor research | trusted-input ✅ (timing not evaluated) |
| **Challenges** | JS proofs, Turnstile/hCaptcha, interstitials | [Turnstile](https://developers.cloudflare.com/turnstile/) | widget execution on test keys |
| **Authenticated agents** | cryptographic signatures instead of guesswork | [RFC 9421 HTTP Message Signatures](https://www.rfc-editor.org/rfc/rfc9421); see [Cloudflare bot docs](https://developers.cloudflare.com/bots/) | — |

### 2.1 Anatomy of JA4

$$
\text{JA4}=\underbrace{t13d1518h2}_{a}\_\underbrace{8daaf6152771}_{b}\_\underbrace{4980c97edce0}_{c}
$$

- **a**: `t` TCP · `13` TLS 1.3 · `d` SNI is a domain · `15` cipher suites · `18` extensions · `h2` first ALPN.
- **b**: truncated SHA-256 of the *sorted* cipher suite list.
- **c**: truncated SHA-256 of sorted extensions plus signature algorithms.

Sorting in *b* and *c* makes JA4 robust to Chrome's extension-order randomisation (which breaks JA3). Our measurements: headed/headless Chromium `t13d1518h2_8daaf6152771_4980c97edce0`; Obscura-stealth `t13d1516h2_8daaf6152771_d8a2da3f94cd` (same *b*); Lightpanda `t13d1710h2_5b57614c22b0_95ca0cbbc74b`; Obscura default `t13d1011h1_…` (HTTP/1.1).

## 3. Our measurements, summarised

| Finding | Evidence |
|---|---|
| Headless Chromium advertises `HeadlessChrome` | `fp.ua-not-headless` ❌ (headed ✅) |
| An **honest** non-browser identity is incoherent by a browser-shaped probe | Lightpanda UA/platform mismatch, coherence 70 % |
| **Network-layer parity can be partial and still useful** | Obscura-stealth shares Chrome's cipher segment + H2 hash |
| **Identity claims can conflict with the host** | Obscura UA = Windows on a Linux runner |
| **A challenge page tracked identity differences (hypothesis)** | `nowsecure.nl`: headless Chromium & default Obscura challenged; headed, stealth, Lightpanda not (n=1) |
| **Vendor widgets need real browser machinery** | Turnstile/hCaptcha test keys ✅ Chromium, ❌ Lightpanda |
| **CI conditions confound everything** | no GPU (WebGL null everywhere), datacenter IP |

## 4. Design implications for engine builders

1. **Decide identity policy explicitly** (transparent vs. Chrome-shaped) and document it.
2. If imitating Chrome, imitate **all layers coherently** (UA ↔ client hints ↔ platform ↔ TLS ↔ H2 ↔ headers); partial imitation can be worse than honesty because *inconsistency* is the strongest signal.
3. Prefer **cryptographically verifiable identity** where sites support it (signed agents) over disguise.
4. Expect the arms race: signals churn quickly; pin versions and re-measure.

## 5. Design implications for agent operators

- Budget for a **fallback path** (real Chromium with a legitimate residential/agent identity) when a light engine meets a challenge.
- Log **why** a page failed (challenge vs render failure) — our `blocked` vs `fail` separation.
- Use **vendor-sanctioned channels** (APIs, partner programs, signed agent identification) whenever possible.

## 6. Check your understanding

<details><summary><b>Q1.</b> Why is JA4 more stable than JA3 for Chrome?</summary>

Chrome randomises TLS extension order per connection, so JA3 (which hashes the order) changes; JA4 sorts the extensions (and ciphers) before hashing.
</details>

<details><summary><b>Q2.</b> Why can a partially spoofed identity be worse than an honest one?</summary>

Detectors weight cross-layer inconsistencies heavily; a Chrome UA with a non-Chrome TLS stack (or a Windows UA on Linux) is an inconsistency that honest identification does not create.
</details>

<details><summary><b>Q3.</b> Why do IP reputation effects make CI-based stealth comparisons weak?</summary>

All requests come from datacenter ASNs with a high prior of automation, so outcomes reflect IP policy at least as much as engine identity; a fixed residential proxy is needed for fair comparison.
</details>

## References
- JA3 — <https://github.com/salesforce/ja3> · JA4 — <https://github.com/FoxIO-LLC/ja4> · TLS fingerprint echo — <https://tls.peet.ws>
- Shuster, HTTP/2 fingerprinting — <https://www.blackhat.com/docs/eu-17/materials/eu-17-Shuster-Passive-Fingerprinting-Of-HTTP2-Clients-wp.pdf>
- Chrome UA reduction & Client Hints — <https://developer.chrome.com/docs/privacy-sandbox/user-agent/>
- CreepJS — <https://github.com/abrahamjuliot/creepjs> · bot.sannysoft.com — <https://bot.sannysoft.com>
- Cloudflare Turnstile — <https://developers.cloudflare.com/turnstile/> · Cloudflare Bots — <https://developers.cloudflare.com/bots/> · RFC 9421 — <https://www.rfc-editor.org/rfc/rfc9421>
