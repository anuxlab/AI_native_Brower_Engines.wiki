# Moli

> **One line.** A Rust engine that combines **V8** with **Servo's Stylo** and a *structure-first, pixels-on-demand* design; one binary offers a CLI, **CDP**, **WebDriver Classic** and **WebDriver BiDi**.
> **Repo:** <https://github.com/lexmount/moli> (maintained by Lexmount)

![Moli on-demand layout](images/fig-moli-ondemand.png)

## 1. Architecture (from the README)

- **DOM + Stylo style state are the single source of truth.** By default the engine runs with a *mock* layout policy (no layout at all); the `--layout` option enables **on-demand layout**.
- When something needs geometry (element boxes, hit-testing, coordinate input) the engine builds **one layout pass** into a *frozen layout tree* (only the latest is kept); screenshots rebuild a frame and **discard paint state** afterwards; screencast polling compares a generation token and returns no frame when nothing changed.
- Output formats: HTML, Markdown, JSON, screenshots, PDF. Protocols: CDP and WebDriver (Classic + BiDi), usable with Playwright and Selenium. The README also describes native **WebMCP** tools and a private-network policy.
- A release **installer script** is provided.

([README](https://github.com/lexmount/moli); see also [WebMCP](https://webmachinelearning.github.io/webmcp/) in [Research Directions](Research-Directions).)

```mermaid
flowchart TB
    Q[Request] --> K{Needs geometry?}
    K -->|no: extract, query, JS, network| R1[Answer from DOM + style<br/>no layout, no paint]
    K -->|yes: box, hit-test, click| R2[One layout pass → FrozenLayoutTree]
    K -->|screenshot| R3[Layout → paint → PNG → discard]
```

## 2. Vendor-reported benchmarks (not reproduced)

The README publishes its own comparison (vendor-reported): across **1,308 tasks** it reports task success of **81.9 % for Moli** versus 62.1 % (Kitesurf), 53.3 % (Lightpanda) and 44.9 % (Obscura); CPU and memory at roughly **15 % and 13 % of Chrome**; and a mixed-crawl median RSS of about **73 MiB (Moli), 773 MiB (Chrome), 40 MiB (Lightpanda), 39 MiB (Obscura)** ([README](https://github.com/lexmount/moli)). Treat as *claims from an interested party*; our PSS-based Lightpanda ≈ 34 MB at one worker is consistent with the order of magnitude.

## 3. What we measured

**Nothing — Moli never started.** Our install script fell back from a failed source build to a *snap* package whose `moli` command is the **snap launcher**, so `moli serve` printed *"unknown command serve"* (integration defect **I3**). The fix is to use the project's release installer/prebuilt binary and assert `moli --version`. Moli is the **highest-priority re-test** ([Next Steps](Achievements-Gaps-and-Next-Steps)).

## 4. Why it is architecturally interesting

1. **Layout is a service, not a stage.** This breaks the fixed pipeline of [RenderingNG](https://developer.chrome.com/docs/chromium/renderingng-architecture) and pays for geometry only when an action needs it — a natural fit for agents (mostly read/query, occasionally click).
2. **Reuses mature components** (V8, Stylo) instead of reinventing CSS.
3. **Multi-protocol** (CDP + WebDriver + BiDi) lowers integration risk.

## 5. Open questions

- Fidelity of on-demand layout vs Chromium for `IntersectionObserver`-driven pages (our L4 would test it).
- TLS/identity policy (not covered in our run).
- Independent reproduction of the vendor benchmark.

## 6. Check your understanding

<details><summary><b>Q1.</b> What is "layout on demand" and why does it suit agents?</summary>

Geometry is computed only when requested (element rectangles, hit-testing, screenshots) from the DOM + style state, and discarded or frozen afterwards. Reading and querying — the bulk of agent work — then costs no layout.
</details>

<details><summary><b>Q2.</b> Why couldn't we evaluate Moli, and what does that say about benchmarking?</summary>

An installer fallback copied the wrong executable. It illustrates that **provisioning is part of the system under test**; benchmarks must assert versions and basic function before measuring.
</details>

## References
- Moli README — <https://github.com/lexmount/moli>
- Servo/Stylo — <https://github.com/servo/stylo> · WebDriver BiDi — <https://w3c.github.io/webdriver-bidi/> · WebMCP — <https://webmachinelearning.github.io/webmcp/>
- Chrome RenderingNG — <https://developer.chrome.com/docs/chromium/renderingng-architecture>
