# Results: Real-World Pages

> **Setup.** 39 popular, JavaScript-heavy public pages (docs, shops, news, data sites, streaming/heavy SPAs), each loaded **once**, one at a time, ≥1.2 s apart per host, from a GitHub datacenter IP, with a 1.5 s settle delay. Pass requires a minimum amount of rendered text and — for MDN pages — the shadow-DOM "Browser compatibility" text. Challenge/denial pages are labelled `blocked`, not failures.

![Real-world outcomes](images/fig-realworld.png)

## 1. Outcomes

| Engine | Pass | Fail | Timeout/Error | Blocked | Pass rate (excl. blocked) | 95 % Wilson CI |
|---|---:|---:|---:|---:|---:|:-:|
| Chromium (headless) | 31 | 6 | 0 | 2 | 31/37 = 0.84 | 0.69 – 0.92 |
| Lightpanda | 32 | 6 | 0 | 1 | 32/38 = 0.84 | 0.70 – 0.93 |
| Obscura | 28 | 6 | 2 | 3 | 28/36 = 0.78 | 0.62 – 0.88 |
| Obscura-stealth | 29 | 6 | 1 | 3 | 29/36 = 0.81 | 0.65 – 0.90 |
| servo-fetch | 28 | 6 | 3 | 2 | 28/37 = 0.76 | 0.60 – 0.87 |

**All intervals overlap** — at n ≈ 37 and one run, the data cannot rank these engines. Every engine failed six pages, with heavy overlap: several (`etsy`, `nytimes`, `reuters` for Chromium) returned **zero characters**, which looks like site-level refusal of datacenter traffic rather than an engine property.

## 2. Informative differences

| Observation | Detail |
|---|---|
| **Sites that refused headless Chromium but served others** | `news.ycombinator.com` (Chromium got 85 chars), `en.wikipedia.org` (Chromium got "Wikimedia Error", 448 chars). Every other engine got the page. Likely UA/IP policy; untested directly. |
| **Obscura renders far less on SPAs** | Airbnb → 69 characters, Duolingo → a 404 page, Booking and Stack Overflow failed. Matches the "little or no text on rich SPAs" pattern reported in the source document that motivated this study. |
| **Lightpanda lost** `dailymotion` and `youtube` (which Chromium passed) | Consistent with the SPA/player gaps discussed in [Lightpanda](Lightpanda). |
| **servo-fetch is the slowest** | Median extra load ≈3.9 s vs 0.7 s (Chromium) and 0.44 s (Lightpanda) after subtracting our 1.5 s settle. Servo spends time on layout/rendering. 3 timeouts. |
| **Shadow DOM (MDN)** | The MDN pages carry the compatibility table inside web components; see the harness note on `shadowText` — this check depends on the page's rendered text, not on traversing shadow roots. |

> [!WARNING]
> The "text volume relative to Chromium" table in the auto-generated report shows ratios like 7244 % for Wikipedia. That is **Chromium's error page** being used as the denominator. Treat ratios as meaningless wherever Chromium itself was blocked.

## 3. How these results relate to published comparisons

The source document that framed this study summarised an earlier 50-page comparison (Chrome vs Lightpanda vs Obscura via an agent harness). Our independent run is *consistent in direction* — Obscura weak on Airbnb/Duolingo-style SPAs; Lightpanda empty on Dailymotion — but **not identical**: Lightpanda now returns content for Bluesky and Google Maps pages that the earlier report listed as empty/13 %. Engines change weekly; version pinning (we ran Lightpanda *nightly*, Obscura 0.2.8, servo-fetch 0.15.2) is part of any claim.

## 4. Lessons for real-world evaluation design

1. **Separate refusals from rendering failures.** Run through a fixed residential proxy and compare against *headed* Chromium, not headless.
2. **Use content assertions, not just length.** A 4,000-character CAPTCHA page is "text".
3. **Repeat.** Single-run pass/fail on live sites conflates engine flakiness with site flakiness.
4. **Pin versions** and record them in the result files (our Lightpanda and Chromium builds were unrecorded).

## 5. Check your understanding

<details><summary><b>Q1.</b> Chromium 31/37, Lightpanda 32/38. Which is more reliable?</summary>

Neither can be declared better: identical point estimate (0.84) and overlapping Wilson intervals; the discordant pages are dominated by site-side policy.
</details>

<details><summary><b>Q2.</b> Why might a site serve Lightpanda but refuse headless Chromium?</summary>

Anti-bot systems score UA, TLS, IP and JS signals. `HeadlessChrome` in the UA is a long-standing negative signal, whereas `Lightpanda/1.0` is simply unknown. Absence of a known-bad flag is not the same as being trusted — it is a policy artefact of the target.
</details>

<details><summary><b>Q3.</b> Why subtract 1.5 s from "load time"?</summary>

The harness sleeps 1.5 s after navigation to let async content settle before measuring; that constant is shared by all engines and must be removed to compare engine-attributable load time.
</details>

## References
- Wilson interval — <https://en.wikipedia.org/wiki/Binomial_proportion_confidence_interval#Wilson_score_interval>
- Lightpanda — <https://github.com/lightpanda-io/browser> · Obscura — <https://github.com/h4ckf0r0day/obscura> · servo-fetch — <https://docs.rs/crate/servo-fetch-cli/latest>
- Wikimedia User-Agent policy — <https://meta.wikimedia.org/wiki/User-Agent_policy>
