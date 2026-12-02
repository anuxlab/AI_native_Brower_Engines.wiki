# Results: Speed and Memory — Is Lightpanda "incredibly fast", and what is its real edge?

> **Claim under test.** *"Lightpanda is incredibly fast."*
> **Verdict: verified — with an important refinement.** It is 13–33× cheaper on *fixed per-session and per-page overhead* and memory, but **not faster at executing JavaScript** (a 15-second busy loop took 15.0 s on both) and it was *slower* than Chromium on a large interactive scroll loop. Its edge is **eliminating work and processes**, not a faster interpreter.

![Lightpanda vs Chromium at L0](images/fig-l0-latency-memory.png)
<sub>Figure 4 — Level L0 on the same runner (log scale). Engine start is the median across seven jobs: Chromium 2.8 s (range 1.0–4.1 s), Lightpanda 0.63 s (0.62–0.67 s).</sub>

## 1. The raw measurements

| Metric (same fixture, same runner) | Headless Chromium | Headed Chromium | Lightpanda | Ratio (Chromium ÷ Lightpanda) |
|---|---:|---:|---:|---:|
| Engine start (median of 7 jobs) | 2,808 ms | 4,176 ms | 627 ms | **4.5×** |
| Open one session | 76 ms | 77 ms | 4 ms | **19×** |
| First page load + read | 27 ms | 29 ms | 2 ms | **13.5×** |
| Session+page, p50 of 10 sequential | 132 ms | 117 ms | 6 ms | **22×** |
| 5 sessions in parallel (wall) | 792 ms | 585 ms | 28 ms | **28×** |
| Idle memory, PSS | 710 MB | 606 MB | 21.3 MB | **33×** |
| Idle memory, RSS (misleading) | 2,546 MB | 1,990 MB | 23.8 MB | 107× |
| Processes at idle | 25 | 24 | **1** | — |
| Crawl p50 per page @1 worker | 155 ms | 220 ms | 9 ms | **17×** |
| Crawl peak PSS @1 worker | 1,012 MB | 980 MB | 33.9 MB | **30×** |
| Open→load→close, ms per session (25-session step) | 190 ms | — | 7.1 ms | **27×** |

> [!NOTE]
> **Why PSS, not RSS?** Chromium's 25 processes map the same shared libraries; summing RSS yields 2.5 GB, PSS divides shared pages among mappers and gives the physically attributable 0.7 GB. Reporting RSS would have inflated the ratio from 33× to 107×.

## 2. Where the edge appears — and where it vanishes

![Speed-up by workload](images/fig-speedup-by-workload.png)
<sub>Figure 5 — Chromium ÷ Lightpanda, by workload class. Bars < 1 mean Lightpanda is slower.</sub>

Group the results into *fixed* and *proportional* costs. A page costs

$$
T_{\text{page}} \;=\; \underbrace{T_{\text{session}}+T_{\text{nav}}+T_{\text{pipeline}}}_{F:\ \text{fixed per page / session}} \;+\; \underbrace{T_{\text{parse}}(n)+T_{\text{DOM}}(n)+T_{\text{JS}}(n)}_{W(n):\ \text{proportional to work}} .
$$

The speed-up of engine $L$ over $C$ is

$$
\rho(n)=\frac{F_C+W_C(n)}{F_L+W_L(n)}\;\xrightarrow[\;W\gg F\;]{}\;\frac{W_C(n)}{W_L(n)} .
$$

The data matches this model exactly:

| Regime | Dominant term | Observed $\rho$ |
|---|---|---|
| Open/close a session, tiny page | $F$ (process/context creation, pipeline set-up) | **19–28×** |
| Parse a 1 MB → 100 MB document | $W_{\text{parse}}$ | 5.3× → 6.3× |
| Build 1 k → 1 M DOM nodes in JS | $W_{\text{DOM}}$ + $W_{\text{JS}}$ | 5.3× → **2.5×** |
| Allocate 1 GB JS heap / return 100 MB from `eval` | V8 + CDP serialisation | 1.8× / 1.5× |
| **15 s busy loop** (pure compute) | $W_{\text{JS}}$ | **1.0×** |
| Scroll an infinite list to 5,000 items | many CDP round-trips + observer callbacks | **0.4× (Lightpanda slower)** |

The 1.0× on the busy loop is the cleanest evidence in the whole study: **both engines embed V8**, so raw JavaScript throughput is identical. The advantage is therefore *not* a faster interpreter; it is the absence of everything around it.

## 3. Why the fixed costs collapse — architecture, not magic

Chromium creates a **browser context, a renderer process (per site, due to Site Isolation), a main thread, a compositor thread and wiring to the Viz/GPU process** for every isolated session, and runs a [12-stage rendering pipeline](https://developer.chrome.com/docs/chromium/renderingng-architecture) for each page. Lightpanda's own README names a very different set of components: [Zig, V8, libcurl and html5ever](https://github.com/lightpanda-io/browser), explicitly *not* Chromium, Blink or WebKit.

![Pipeline comparison](images/fig-pipeline-compare.png)

![Lightpanda architecture](images/fig-lightpanda-arch.png)

Mapping each measured saving to a removed component (this is *inference from architecture + measurements*; we did not run an ablation):

| Removed / simplified component | Evidence in our data |
|---|---|
| Multi-process model (1 process vs 24–25 idle; 121 at 50 workers) | 33× PSS gap; Chromium memory grows ≈53 MB per extra worker, Lightpanda ≈1 MB |
| Per-session process/context creation | 190 ms vs 7 ms per session; `boot.connect` 76 ms vs 4 ms |
| Style → layout → paint → composite → raster pipeline | 13.5× first-page; 5× on tiny documents |
| GPU/compositor machinery | idle footprint 21 MB total |
| (Retained) V8 | busy-loop ratio exactly 1.0× |

**Independent corroboration (vendor-reported, not reproduced here):** the Moli README's mixed-crawl table lists median RSS of about 40 MiB for Lightpanda and 773 MiB for Chrome ([Moli README](https://github.com/lexmount/moli)); Lightpanda's own README claims roughly an order of magnitude lower memory than Chrome. Our PSS-based ≈30× is in the same range.

## 4. What the speed does *not* buy

- **Scalability past its target cap.** At 10+ workers Lightpanda's single process started rejecting new targets (*"Cannot have more than 16 targets at a time"*) — details in [Scale and Breaking Points](Results-Scale-and-Breaking-Points).
- **Completeness.** No iframes, canvas read-back or Web Workers ([Reliability](Results-Reliability-and-Coverage)).
- **Throughput on the crawl.** At one worker the corpus-level rate was 1.5 vs 1.2 pages/s — a near tie, **because of a harness artefact**: 12.5 % of corpus pages (the shadow-DOM kind) never contained the expected token in `innerText`, and our poller waited 5 s for each. $125 \times 5\,\text{s}/1000 = 0.625$ s/page, capping any engine at ≈1.6 pages/s. Median latency (9 vs 155 ms) is the trustworthy statistic; pages/s at one worker is not. (See [Threats to Validity](Threats-to-Validity-and-Lessons).)

## 5. A practical decision rule

$$
\text{Prefer Lightpanda-class engines when}\quad
\underbrace{\frac{F}{F+W}}_{\text{overhead share}}\ \text{is large},\ \ 
\underbrace{\text{pages are DOM/JS-light}}_{\text{no canvas, iframe, workers}},\ \text{and}\ \ 
\underbrace{c\lesssim 10}_{\text{per-process concurrency}} .
$$

Examples: fetch-and-extract pipelines, RAG ingestion, API-like scraping of server-rendered or lightly hydrated pages, and short-lived tool calls in an agent loop. Prefer Chromium (or a Chromium-based cloud) for payment/login flows with captcha widgets, canvas-heavy apps, and anything requiring pixel-accurate screenshots.

## 6. Check your understanding

<details><summary><b>Q1.</b> Both engines use V8. Why is Lightpanda still 22× faster per session?</summary>

Because V8 executes only the page's JavaScript — a small fraction of a session's cost. The rest is process/context creation, networking set-up, style/layout/paint scheduling and GPU plumbing, which Lightpanda does not perform. The busy-loop test (1.0×) isolates the shared V8 component and shows no difference.
</details>

<details><summary><b>Q2.</b> Why is the RSS ratio (107×) misleading?</summary>

RSS double-counts shared pages across Chromium's many processes. PSS apportions shared pages, giving a defensible per-tree footprint (33×).
</details>

<details><summary><b>Q3.</b> Lightpanda was 2.4× <i>slower</i> than Chromium scrolling 5,000 items. Give a plausible cause.</summary>

Each scroll step costs several CDP round-trips and observer callbacks; once per-step *fixed* overhead is amortised, any inefficiency in the engine's observer/layout approximation or event loop scales linearly with item count. (A hypothesis — it needs profiling to confirm.)
</details>

<details><summary><b>Q4.</b> For a 100-page-per-minute extraction job on server-rendered pages, which engine and why?</summary>

Lightpanda-class: overhead share is high, pages are simple, concurrency is low; ≈1 MB marginal memory per worker versus ≈53 MB for Chromium lets one host run an order of magnitude more workers.
</details>

## References
- Chromium RenderingNG architecture — <https://developer.chrome.com/docs/chromium/renderingng-architecture>
- Lightpanda README — <https://github.com/lightpanda-io/browser>
- Moli README (vendor benchmark tables) — <https://github.com/lexmount/moli>
- V8 — <https://v8.dev/>
- Linux `/proc` PSS — <https://www.kernel.org/doc/html/latest/filesystems/proc.html>
- Amdahl's law — <https://en.wikipedia.org/wiki/Amdahl%27s_law>
