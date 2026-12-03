# Chromium Baselines (Headless and Headed)

Every comparison in this study is anchored on **Chromium driven by Playwright's browser download**, run two ways:

| Config | Launch | Why |
|---|---|---|
| `chromium` | `--headless=new --disable-gpu --no-sandbox …` | the cost of "just use Chrome" on a server |
| `chromium-headed` | same binary under **Xvfb** (virtual display) | fidelity ceiling; closest to what a real user's Chrome presents |

## 1. What the baselines cost (measured)

| Metric | Headless | Headed |
|---|---:|---:|
| Engine start (median, 7 jobs) | 2.8 s | 4.2 s |
| Idle PSS / processes | 710 MB / 25 | 606 MB / 24 |
| Crawl peak PSS at 1 / 10 / 25 / 50 workers | 1.01 / 1.49 / 2.34 / 4.88 GB | 0.98 / 1.88 / 2.27 / 3.88 GB |
| Max processes (50 workers) | 121 | 156 |
| Errors in 1,000-page crawl, any concurrency | **0** | **0** |
| Parallel sessions survived | 100 | 100 |

(Headed was *faster* at 50 workers — p50 7.3 s vs 15.0 s — plausibly because headless in this configuration renders more work on the same CPUs; not investigated further.)

## 2. What the baselines reveal about identity

- **Headless Chromium announces `HeadlessChrome/159`** in its UA — a standard bot tell; headed Chrome does not (coherence 81 % vs 89 %).
- Both lack WebGL on GPU-less runners and use a default 800×600 virtual screen under our flags.
- TLS: identical JA4 for both (`t13d1518h2_8daaf6152771_4980c97edce0`) — the reference the other engines are compared against ([JA4 results](Results-Stealth-and-Fingerprints)).
- Cloudflare-fronted `nowsecure.nl`: headless got an interstitial, headed did not (single run; hypothesis only).

## 3. Why Chromium is still the reference

Complete web-platform support; the native home of CDP; Site Isolation and sandboxing ([Reis et al.](https://www.usenix.org/conference/usenixsecurity19/presentation/reis)); unmatched tooling. For an engine study it plays the role of the **oracle** — if Chromium fails a test, suspect the test first ([Threats to Validity](Threats-to-Validity-and-Lessons)).

## 4. Tuning checklist

1. Reuse contexts; recycle browsers after *M* pages.
2. Prefer the [headless shell](https://developer.chrome.com/blog/chrome-headless-shell) if headed behaviour is not required.
3. Block images/fonts/media when only text is needed.
4. Size workers by **PSS**, not RSS: ≈50–80 MB per extra worker plus ≈0.7–1 GB base.
5. Watch Chromium's own limits (≈20 redirects; request bursts above ≈2,000 concurrent `fetch()` failed in our ramp).

## 5. Check your understanding

<details><summary><b>Q1.</b> Why include a headed baseline in a headless study?</summary>

It separates *engine* behaviour from *headless-mode* identity artefacts (UA, window geometry), giving a fingerprint ceiling.
</details>

<details><summary><b>Q2.</b> How many 16 GB hosts would 500 Chromium workers need, at ≈1 GB + 79 MB per worker?</summary>

≈1 + 500×0.079 ≈ 40 GB per *single* browser instance if naive; in practice you shard into several browsers — roughly 3–4 hosts of 16 GB at ≈75 % utilisation. (An estimate from our linear model; real fleets differ.)
</details>

## References
- Chrome headless shell — <https://developer.chrome.com/blog/chrome-headless-shell>
- Playwright browsers — <https://playwright.dev/docs/browsers>
- RenderingNG architecture — <https://developer.chrome.com/docs/chromium/renderingng-architecture>
