# Experiment Setup

## 1. Infrastructure: free GitHub-hosted runners

Every experiment ran as a manually dispatched GitHub Actions workflow on `ubuntu-24.04` [GitHub-hosted runners](https://docs.github.com/en/actions/using-github-hosted-runners/using-github-hosted-runners/about-github-hosted-runners). The runner reported **4 vCPUs** to the pages under test (`navigator.hardwareConcurrency = 4`, visible in our fingerprint probe), a software-only graphics stack (no WebGL) and UTC timezone.

Parallelism comes from the [matrix strategy](https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs): one job per *engine × slice*, so a crash in one job never hides the others.

![Experiment pipeline](images/fig-experiment-pipeline.png)
<sub>Figure 1 — plan → install (per engine) → run (matrix) → report.</sub>

```mermaid
sequenceDiagram
    autonumber
    participant U as You (workflow_dispatch)
    participant P as plan job
    participant I as install jobs
    participant R as run jobs (matrix)
    participant G as report job
    U->>P: inputs (engines, levels, external…)
    P-->>I: install matrix (one per engine)
    I-->>R: engine artifact (binary tarball)
    loop engine × level / ramp / worker count
        R->>R: start fixtures → spawn engine → drive → write JSON
    end
    R-->>G: results-*.zip artifacts
    G-->>U: REPORT.md + index.html
```

## 2. The six workflows

| Workflow | Matrix axis | Result |
|---|---|---|
| 00 Smoke test | engine × {L0,L1,L2} | pipeline check (Chromium, Lightpanda, Obscura) |
| 01 Arena full ladder | engine × level | L0–L6 |
| 02 Crawl stress | engine × worker count | 1,000-page corpus at 1/5/10/25/50 workers |
| 03 Stealth lab | engine × track | fingerprint, trusted input, captcha widgets, detector pages |
| 04 Breaking points | engine × ramp | 14 ramps |
| 05 Real-world pages | engine × site group | 39 sites in 6 groups |

## 3. Engines under test

| Config | Version observed | Kind | Driver | Installed from |
|---|---|---|---|---|
| `chromium` | Chrome/159 (UA) | CDP | Puppeteer | Playwright browser download, `--headless=new` |
| `chromium-headed` | Chrome/159 | CDP | Puppeteer | same, under **Xvfb** |
| `lightpanda` | nightly | CDP | Puppeteer | [release binary](https://github.com/lightpanda-io/browser) |
| `obscura` / `obscura-stealth` | 0.2.8 | CDP | Puppeteer | [release tarballs](https://github.com/h4ckf0r0day/obscura) (stealth build + `--stealth`) |
| `moli` | — | CDP | Playwright | source build, snap fallback *(failed — see lessons)* |
| `navette` | — | HTTP JSON | fetch | `cargo install navette-browser` *(failed to become ready)* |
| `servo-fetch` | 0.15.2 | CLI | spawn | [crates.io / releases](https://docs.rs/crate/servo-fetch-cli/latest) |
| `servo-agent` | — | MCP | MCP SDK | [PyPI](https://pypi.org/project/servo-agent/) *(needs servoshell)* |
| `browserr` | — | MCP | MCP SDK | [PyPI](https://pypi.org/project/browserr-mcp/) |
| `kitesurf` | — | CDP | Puppeteer | [repo](https://github.com/cloudflare/kitesurf) via `pnpm run dev` *(job produced no result file)* |

## 4. The harness

```text
agent-browser-arena/
├── engines/registry.mjs      # engine definitions + start *variants* (first that becomes ready wins)
├── fixtures/server.mjs       # ~100 deterministic pages + corpus generator + WebSocket/SSE
├── harness/
│   ├── run.mjs               # runner: select → run → classify → crash-recover → JSON
│   ├── crawl.mjs             # crawl-stress runner
│   ├── plan.mjs              # inputs → GitHub matrices
│   ├── report.mjs            # JSON → REPORT.md + HTML
│   ├── lib/drivers/          # cdp · http · mcp · cli · fetch
│   └── levels/               # L0 … L7 test definitions
└── .github/workflows/        # six dispatch workflows + reusable _matrix.yml
```

### 4.1 A test, end to end

```js
T('scroll.infinite-io-js', 'Infinite scroll · IntersectionObserver · JS scroll',
  { requires: ['eval'], timeout: 90_000 }, async ({ s, url }) => {
    await s.goto(url('/scroll/infinite?total=100&mode=io'));
    await scrollUntil(s, "document.documentElement.hasAttribute('data-exhausted')", { mode: 'js' });
    const ids = new Set(await s.evalJson("Array.from(document.querySelectorAll('.item')).map(e=>+e.dataset.id)"));
    equal(ids.size, 100);
});
```

The fixture page loads 20 items per `fetch`, observes a sentinel with an `IntersectionObserver`, and sets `data-exhausted` after item 99. The test passes only if all 100 **unique** items are present.

### 4.2 Crash recovery

After any `timeout` or `error`, the runner pings the engine; if it is unresponsive it kills the process group, restarts it, and continues — so a hang in one ramp step does not poison later tests.

### 4.3 Memory sampling

Every 500 ms the sampler walks the process tree from the engine's PID (`ps -eo pid,ppid,rss`) and sums `Pss` from `/proc/<pid>/smaps_rollup`, keeping the peak.

## 5. Fixture design: why local pages?

Local fixtures give determinism and let us construct **pathological cases on demand** (a 1 M-node DOM, 40-deep iframes, a 100 MB response). The cost is realism: no TLS, no CDN, no bot protection. [Simulation Strategy](Simulation-Strategy-and-Reality-Gap) discusses what that does and does not tell us.

## 6. Check your understanding

<details><summary><b>Q1.</b> Why does the plan job emit <i>two</i> matrices (install and run)?</summary>

Engines are built once per engine and shared by many run jobs (e.g. Obscura serves seven level jobs). Separating them avoids rebuilding Moli's Rust workspace seven times.
</details>

<details><summary><b>Q2.</b> What is the purpose of start <i>variants</i> in the registry?</summary>

Young engines change CLI flags. The registry lists several candidate command lines; the first that opens its port and accepts a CDP connection is used, which prevents one renamed flag from invalidating an entire run.
</details>

<details><summary><b>Q3.</b> Why record <code>navigator.hardwareConcurrency</code> in a performance study?</summary>

It documents the effective CPU budget (4 vCPUs) and explains why Chromium's throughput stops scaling beyond ~10 workers.
</details>

## References
- GitHub Actions — hosted runners — <https://docs.github.com/en/actions/using-github-hosted-runners/using-github-hosted-runners/about-github-hosted-runners>
- GitHub Actions — matrix jobs — <https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs>
- Playwright — <https://playwright.dev> · Puppeteer — <https://pptr.dev> · MCP — <https://modelcontextprotocol.io/specification>
