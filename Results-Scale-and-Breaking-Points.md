# Results: Scale and Breaking Points

## 1. Crawl stress — 1,000 pages, eight kinds, 1 → 50 workers

![Crawl scaling](images/fig-crawl-scaling.png)
<sub>Figure 6 — Left: median latency. Middle: peak PSS over the whole process tree. Right: share of correct renders **excluding the shadow-DOM kind** (see Threats to Validity — that kind fails for every engine because of a test-design bug).</sub>

| Engine | Workers | p50 (ms) | p95 (ms) | Peak PSS | Processes | Correct (non-shadow) | Errors |
|---|---:|---:|---:|---:|---:|---:|---:|
| Chromium | 1 | 155 | 5,167 | 1,012 MB | 16 | 100 % | 0 |
| Chromium | 10 | 1,049 | 6,077 | 1,491 MB | 36 | 100 % | 0 |
| Chromium | 25 | 3,759 | 8,762 | 2,344 MB | 94 | 100 % | 0 |
| Chromium | 50 | 14,964 | 20,604 | 4,878 MB | 121 | 100 % | 0 |
| Chromium-headed | 50 | 7,310 | 12,152 | 3,883 MB | 156 | 100 % | 0 |
| Lightpanda | 1 | 9 | 5,048 | 33.9 MB | 1 | 100 % | 0 |
| Lightpanda | 10 | 17 | 5,041 | 43.3 MB | 1 | 99 % | 37 |
| Lightpanda | 25 | 100 | 5,097 | 48.6 MB | 1 | **34 %** | **633** |
| Lightpanda | 50 | 73 | 5,071 | 48.3 MB | 1 | **29 %** | **632** |

(The p95 floor of ≈5 s for every engine is the 5-second token wait on the 125 shadow-DOM pages — an artefact.)

### 1.1 Three scaling regimes

1. **Chromium: linear memory, super-linear latency, perfect correctness.** Memory follows $M(c)\approx M_0+c\,m$ with $m\approx 53$ MB/worker for small $c$ and ≈79 MB/worker out to 50 workers (process count 16 → 121). Latency grows roughly linearly with $c$ once the 4 vCPUs saturate: by Little's law $\lambda=c/W$, so $W\propto c$ ⇒ throughput plateaus (5.97 pages/s at $c=10$, 5.63 at 25, 3.18 at 50 — the last point *drops*, a sign of contention/thrashing on 4 cores).
2. **Lightpanda: flat memory, flat latency — up to a hard cap.** One process, ≈1 MB per extra worker. But CDP's `Target.createTarget` started failing with *"Cannot have more than 16 targets at a time"*. Errors already appear at $c=10$ (37) — plausibly because context teardown lags creation — and at $c\ge25$ **two-thirds of pages error**.
3. **Misleading throughput.** Lightpanda "reached" 54 pages/s at 25 workers — but 633 of 927 visited pages were errors that return instantly. Throughput must always be reported **together with correctness**:

$$
\lambda_{\text{effective}}=\kappa\cdot\lambda \qquad(\text{e.g. } 0.30\times54.7\approx 16\ \text{correct pages/s at }c=25).
$$

> [!TIP]
> **Operational pattern.** Because the cap is *per process*, the fix is horizontal: run several Lightpanda processes (each ≤ 8–10 workers) behind a pool — memory stays ≈35–50 MB each, i.e. a 100-worker fleet fits in well under 1 GB, versus ≈8 GB projected for Chromium at $m\approx 79$ MB.

## 2. Breaking points (L6 ramps)

![Ramps](images/fig-ramps.png)
<sub>Figure 7 — Share of ramp steps survived; label = largest step survived.</sub>

![Ramp timing](images/fig-ramp-speed.png)

| Ramp (steps) | Chromium | Lightpanda | Interpretation |
|---|---|---|---|
| DOM nodes (1k→1M) | ✅ 1M (5.2 s) | ✅ 1M (2.1 s) | both survive; Lightpanda 2.5× faster |
| HTML payload (1→100 MB) | ✅ 14.9 s | ✅ **2.4 s** | parser throughput 6× |
| `<script>` tags (→5,000) | ✅ | ✅ | trivial for both |
| JS heap (→1 GB) / `eval` return (→100 MB) | ✅ | ✅ | no memory limit hit |
| Busy loop (→15 s) | ✅ | ✅ | engines stay responsive to CDP |
| **Pending timers (→200 k)** | ✅ 1.2 s | ❌ **broke at 200 k** | Lightpanda timer queue limit |
| **Concurrent `fetch()` (→5,000)** | ❌ **broke at 2,000** (`Failed to fetch`) | ✅ 5,000 (5.7 s) | Chromium's network-stack request cap |
| **Nested iframes (→40)** | ✅ | ❌ **broke at 1** | iframes unsupported |
| **Parallel sessions (→100)** | ✅ 100 (23 s) | ❌ **broke at 25** | 16-target cap |
| Session churn (→1,000) | ❌ at 1,000 (180 s step timeout; 55 s for 300) | ✅ 1,000 in 5.5 s | **10× more churn per second** |
| Infinite scroll items (→20 k) | ✅ 22 s | ❌ broke at 20 k (>40 s) | observer/scroll loop scaling |
| Redirect chain (→50) | ❌ at 30 | ❌ at 30 | spec limit of 20 |
| DOM depth | ⚠️ invalid | ⚠️ invalid | **test bug** (off-by-one) |

**How did each break?** Breaking style matters operationally:

| Breaking style | Example | Operational meaning |
|---|---|---|
| **Clean refusal** | Lightpanda `Cannot have more than 16 targets`; Chromium `ERR_TOO_MANY_REDIRECTS` | Detectable, retriable — good |
| **Silent stall / timeout** | Lightpanda 200 k timers; iframe page stays `pending` | Needs timeouts + health checks |
| **Slow degradation** | Chromium at 50 workers (15 s p50) | Capacity-planning signal |
| **Crash / wedge** | none observed in these runs | — |

No engine crashed in any ramp; the harness's restart logic never had to fire. That is itself a useful reliability datum (42 ramp executions: 14 ramps × 3 configurations, one run each).

## 3. Takeaways

- Chromium's *linear* resource curve is predictable and safe; its limits are the OS and the CPU.
- Lightpanda's curve is flat but **bounded by explicit protocol limits**; plan horizontal scaling by process.
- Neither engine's breaking point was a crash, which supports CDP-level health checks as sufficient supervision.

## 4. Check your understanding

<details><summary><b>Q1.</b> Chromium throughput dropped from 5.97 pages/s (10 workers) to 3.18 (50). Explain with Little's law.</summary>

With $c$ workers and mean time-in-system $W$, $\lambda=c/W$. If CPU saturation makes $W$ grow faster than $c$ (here $W_{50}/W_{10}\approx 14\times$ for p50 vs $5\times$ more workers), $\lambda$ falls. Context-switching and memory pressure (4.9 GB, 121 processes) make this worse than linear.
</details>

<details><summary><b>Q2.</b> Why report <i>effective</i> throughput $\kappa\lambda$?</summary>

Errors are cheap, so error-dominated runs show inflated pages/s. Multiplying by the correct fraction removes the incentive to fail fast.
</details>

<details><summary><b>Q3.</b> Estimate the memory for 100 Chromium workers with $m=79$ MB and $M_0=1$ GB.</summary>

$M\approx 1000+99\times 79\approx 8.8$ GB — more than a 7–16 GB runner can hold, so Chromium fleets scale out by machine; Lightpanda fits in ≈0.15 GB for 100 workers *if* sharded across processes of ≤10.
</details>

<details><summary><b>Q4.</b> Why is "no crash" a meaningful result?</summary>

Long-running agent fleets need supervision. If engines refuse or time out *cleanly*, a simple health check + restart policy suffices; crashing engines need sandboxing and checkpointing.
</details>

## References
- Little's law — <https://en.wikipedia.org/wiki/Little%27s_law>
- Chrome DevTools Protocol — `Target.createTarget` — <https://chromedevtools.github.io/devtools-protocol/tot/Target/#method-createTarget>
- Fetch Standard (redirects) — <https://fetch.spec.whatwg.org/#http-redirect-fetch>
- Lightpanda — <https://github.com/lightpanda-io/browser>
