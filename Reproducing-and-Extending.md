# Reproducing and Extending the Experiments

## 1. What you need

- A GitHub account and a fork of the experiment repository (the `agent-browser-arena` harness; workflows are `workflow_dispatch` only).
- No local installation is required; everything runs on free GitHub-hosted `ubuntu-24.04` runners.
- Optional: a repository secret `ARENA_PROXY_URL` (use the same proxy for every engine) for fair anti-bot comparisons.

## 2. Re-running the six workflows

| Step | Where | Notes |
|---|---|---|
| 1 | **Actions → 00 · Smoke test** with `engines: chromium,lightpanda` | verify the pipeline end-to-end in ≈4 min |
| 2 | **01 · Arena — full ladder** | `engines: all`; set `experimental: false` first (Kitesurf's build is long) |
| 3 | **02 · Crawl stress** | `pages: 1000`, `concurrency: 1,5,10,25,50` |
| 4 | **03 · Stealth lab** | `external: true` to include detector pages and captcha *test* widgets |
| 5 | **04 · Breaking points** | one job per ramp, per engine |
| 6 | **05 · Real-world pages** | include `chromium` and `chromium-headed` for reference |

Each run produces a `report` artifact (`REPORT.md`, `index.html`, raw JSON) and a Summary tab report.

## 3. Applying the P0 fixes from this study

| Fix | Where | Change |
|---|---|---|
| Obscura SSRF opt-in | `engines/registry.mjs` | enable the documented private-network switch for **local** runs only |
| Moli install | `scripts/install/moli.sh` | use the release installer / prebuilt binary; assert `moli --version` |
| Navette readiness | `harness/lib/engine.mjs` | probe `GET /health` instead of TCP; log `ss -ltnp` |
| Browserr lifecycle | `harness/lib/drivers/mcp.mjs` | per-engine adapter: call `browser_start` before navigation |
| Worker test | `harness/levels/L2-js.mjs` & fixture | `w.postMessage(1)` after creation |
| Shadow-DOM text | `harness/lib/session.mjs`, crawl | use the deep text walker ([code](Threats-to-Validity-and-Lessons)) |
| Depth ramp | `harness/levels/L6-breakpoints.mjs` | expect `OK:depth:${n}` |
| Token wait | `harness/crawl.mjs` | skip the wait for kinds that are synchronous |
| Crash safety | `harness/run.mjs`, `crawl.mjs` | global `unhandledRejection`/`uncaughtException` + `finally` write |
| Versions | all runners | record `engineInfo.version` for every engine (incl. Chromium UA) |
| Repeats | workflow inputs | `repeat: 5`; report median/IQR |

## 4. Adding an engine

1. `scripts/install/<key>.sh` → place binaries in `$ARENA_HOME/runtime/<key>`.
2. Registry entry (`kind`: `cdp`/`http`/`mcp`/`cli`) with *start variants*.
3. Dependencies in `scripts/deps.sh`.
4. Smoke-test: `engines: <id>` with levels `L0,L1` before the full ladder.

## 5. Adding a test

```js
T('js.my-feature', 'Describe it', { requires: ['eval'] }, async ({ s, url }) => {
  await s.goto(url('/js/my-page'));          // fixture route in fixtures/server.mjs
  await s.waitForText('OK:my-feature');       // pages signal completion via #result
});
```

Run the new test against **Chromium first**: if the reference fails, fix the test (lesson **T1–T3**).

## 6. Extending the knowledge base

- Put new figures in `images/`, name them `fig-*.png`, and cite the data or source below each figure.
- Keep every claim traceable: result file → table → text, or inline link → source.
- End each chapter with check-your-understanding questions and a References list.
- Prefer Mermaid for diagrams (renders natively on GitHub) and `$…$` / `$$…$$` for math.

## 7. Check your understanding

<details><summary><b>Q1.</b> Why run the smoke workflow first?</summary>

It validates provisioning and the harness in minutes; our failed full run showed that installation and integration errors can invalidate most of a long run.
</details>

<details><summary><b>Q2.</b> Why test a new fixture against Chromium before other engines?</summary>

Chromium is the oracle; a failure there indicates a defective test, not an engine limitation.
</details>

## References
- GitHub Actions — matrix — <https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs> · hosted runners — <https://docs.github.com/en/actions/using-github-hosted-runners/using-github-hosted-runners/about-github-hosted-runners>
- [Experiment Setup](Experiment-Setup) · [Threats to Validity](Threats-to-Validity-and-Lessons) · [Next Steps](Achievements-Gaps-and-Next-Steps)
