# Experiment Design

## 1. Design principles

1. **Hold the page constant, vary the engine.** Almost every test runs against a *local, deterministic fixture site* so a failure is attributable to the engine (or to our harness — see [Threats to Validity](Threats-to-Validity-and-Lessons)), never to a changing website.
2. **Climb a difficulty ladder.** Each engine meets progressively harder tasks until it breaks; the *breaking point* is a result, not an error.
3. **Capability discovery over hard failure.** A test declares what it needs (`eval`, native input, parallel sessions…). If the driver lacks it the test is *skipped with a reason* — a skip is information, never a silent pass.
4. **Separate failure causes.** Results carry one of nine statuses (`pass · fail · timeout · error · skip · observed · blocked · limit · flaky`). A challenge wall is `blocked`, not an engine failure.
5. **Measure the whole process tree.** Memory is *Proportional Set Size* summed over the engine and all its children, sampled every 500 ms.

## 2. The ladder

| Level | Name | Count¹ | What it probes | Example tests |
|---|---|---:|---|---|
| **L0** | Boot | 5 | start, connect, churn, idle memory | open session · 10 sequential sessions · 5 parallel |
| **L1** | Static web | 14 | HTML/HTTP basics | redirects, 404/500 bodies, Unicode/RTL, ISO-8859-1, gzip, 2 MB HTML, cookies |
| **L2** | JS runtime | 21 | the JS platform an agent needs | timers, `fetch`, XHR, ES modules, Worker, canvas, WebCrypto, layout, rAF, WebSocket, SSE |
| **L3** | Interaction | 17 | acting, not just reading | native click/type/hover, controlled-input forms, dialogs, SPA routing, observers, **shadow DOM ×5** |
| **L4** | Behaviours | 11 | realistic interaction patterns | infinite scroll ×4 (IntersectionObserver/scroll-event; JS vs wheel vs human-paced), virtual list, pagination, lazy images |
| **L5** | Stealth & fingerprint | 29 | identity coherence | 18 weighted probe checks, trusted input, captcha *test* widgets, detector pages, TLS fingerprint |
| **L6** | Breaking points | 14 | limits | DOM size, depth, iframes, redirects, payload, timers, fetch fan-out, heap, CPU, concurrency, churn |
| **L7** | Real world | 39 | popular JS-heavy sites | React.dev, MDN (shadow-DOM table), Twitch, Bilibili, Booking, Google Maps, PyPI, Hugging Face… |

<sub>¹ Test definitions per level in the executed harness; L5 counts include 18 weighted sub-checks.</sub>

Separate workflows add a **crawl-stress** study: a 1,000-page deterministic graph with eight page kinds (static, JS-rendered, shadow-DOM, table, fetch-rendered, timer-rendered, CPU-heavy, JS-built links) crawled at 1/5/10/25/50 parallel workers.

## 3. Drivers — one test, five ways to talk to an engine

| Driver | Engines | Capabilities |
|---|---|---|
| **CDP** via `puppeteer-core` (Playwright for Moli) | Chromium, Lightpanda, Obscura, Moli, Kitesurf | eval · native click/type/keys/wheel/mouse · screenshots · AX tree |
| **HTTP JSON** | Navette | navigate · read · click · type · wait · (eval probed) |
| **MCP over stdio** | Browserr, servo-agent | tools discovered with `tools/list` and mapped by name/schema |
| **CLI one-shot** | servo-fetch | goto + HTML only |
| **plain `fetch`** | HTTP baseline | what you get without JavaScript |

Pages signal completion by writing `OK:<name>` to `#result`, so *the same fixture works for every driver*, including ones that cannot evaluate JavaScript.

## 4. Metrics and the mathematics behind them

### 4.1 Pass rate with partial credit

For engine $e$ and level $\ell$, let $\mathcal T_{e\ell}$ be the set of *applicable* tests (skips, observations and challenge walls excluded). Each test earns a score $s_t$:

$$
s_t=\begin{cases}1 & \text{pass}\\ \tfrac12 & \text{flaky (mixed over repeats)}\\ \dfrac{k_t}{K_t} & \text{ramp that survived } k_t \text{ of } K_t \text{ steps}\\ 0 & \text{fail, timeout, error}\end{cases}
\qquad
S_{e\ell}=\frac{1}{|\mathcal T_{e\ell}|}\sum_{t\in\mathcal T_{e\ell}} s_t .
$$

### 4.2 Uncertainty: Wilson score interval

With only $n=39$ real-world pages and one run each, point estimates are noisy. For $k$ successes in $n$ trials the 95 % [Wilson interval](https://en.wikipedia.org/wiki/Binomial_proportion_confidence_interval#Wilson_score_interval) is

$$
\hat p_{\pm}=\frac{\hat p+\frac{z^2}{2n}\;\pm\; z\sqrt{\frac{\hat p(1-\hat p)}{n}+\frac{z^2}{4n^2}}}{1+\frac{z^2}{n}},\qquad z=1.96 .
$$

Example: Chromium passed 31/37 applicable pages ($\hat p=0.84$) → $[0.69,\,0.92]$. Lightpanda 32/38 → $[0.70,\,0.93]$. The intervals overlap almost completely — **no ranking is justified** ([Real-World Pages](Results-Real-World-Pages)).

### 4.3 Speed-up and footprint ratios

$$
\rho_x=\frac{x_{\text{Chromium}}}{x_{\text{engine}}},\qquad x\in\{\text{p50 latency, start time, PSS}\}.
$$

### 4.4 Memory model

Memory is Proportional Set Size ([kernel docs](https://www.kernel.org/doc/html/latest/filesystems/proc.html)): shared pages are divided among the processes that map them, so summing PSS over a process tree does not double-count shared libraries (plain RSS does).

$$
M(c)\;\approx\;M_0 + c\cdot m,\qquad \hat m=\frac{M(c_2)-M(c_1)}{c_2-c_1}
$$

with $c$ parallel workers, $M_0$ the idle footprint and $m$ the marginal cost per worker. From the crawl data: Chromium $\hat m\approx 53$ MB/worker ($c=1\to10$), Lightpanda $\hat m\approx 1.0$ MB/worker.

### 4.5 Capacity (Little's law)

For a closed system with $c$ workers and mean time-in-system $W$, throughput is

$$
\lambda=\frac{c}{W}\quad(\text{Little's law}),
$$

so a latency that grows linearly with $c$ (CPU saturation on a 4-vCPU runner) caps $\lambda$ — exactly the Chromium curve in [Scale](Results-Scale-and-Breaking-Points).

### 4.6 Stealth coherence

Let $A$ be the applicable probe checks, $P\subseteq A$ the passed ones, $w_i\in\{1,2,3\}$ a severity weight:

$$
C_e=\frac{\sum_{i\in P} w_i}{\sum_{i\in A} w_i}.
$$

This is a **coherence** measure (is the identity internally consistent?), not a measure of the ability to evade any vendor — see [Anti-Bot and Fingerprinting](Anti-Bot-and-Fingerprinting).

### 4.7 Correctness of a crawl

Each corpus page hides a token $\tau_i$ that is visible only if the page rendered correctly. With $V$ visited pages and $O$ pages where $\tau_i$ was found:

$$
\kappa=\frac{O}{V}.
$$

## 5. Controls and known limitations of the design

- **Single run per cell** (`repeat=1`): no variance estimate except for the L7 intervals above.
- **Shared runner hardware** (GitHub-hosted, 4 vCPU): absolute times are not portable, ratios are.
- **Heuristic classifiers** (`blocked` detection by keyword) can misfire.
- The harness itself is a variable: the [Threats to Validity](Threats-to-Validity-and-Lessons) chapter lists every bug found.

## 6. Check your understanding

<details><summary><b>Q1.</b> Why sum <i>PSS</i> rather than RSS across the process tree?</summary>

RSS counts a shared library page once per process that maps it, so summing RSS over Chromium's dozens of processes badly over-counts. PSS divides each shared page by the number of mappers, so the sum approximates the real physical memory attributable to the tree.
</details>

<details><summary><b>Q2.</b> A test needs <code>eval</code> but the driver (servo-fetch CLI) has none. What should the report show?</summary>

A **skip** with the reason "capability not available: eval". Marking it a failure would blame the engine for a driver limitation; marking it a pass would be false.
</details>

<details><summary><b>Q3.</b> Chromium passes 31/37 pages and Lightpanda 32/38. Is Lightpanda better?</summary>

No. The Wilson intervals (≈0.69–0.93) overlap almost entirely; with one run on 39 pages the difference is well within sampling noise.
</details>

<details><summary><b>Q4.</b> If $M(1)=1012$ MB and $M(10)=1491$ MB for Chromium, estimate $m$.</summary>

$\hat m=(1491-1012)/9\approx 53$ MB per additional worker.
</details>

## References
- Wilson score interval — <https://en.wikipedia.org/wiki/Binomial_proportion_confidence_interval#Wilson_score_interval>
- Linux `/proc` (smaps, PSS) — <https://www.kernel.org/doc/html/latest/filesystems/proc.html>
- Little's law — <https://en.wikipedia.org/wiki/Little%27s_law>
- Web Platform Tests — <https://wpt.fyi>
