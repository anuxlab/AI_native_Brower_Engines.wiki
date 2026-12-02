# Results Overview

## 1. The dataset

Six result archives were produced by the six workflows (each contains per-job `results-*` folders and the merged `report/` with `REPORT.md`, `index.html` and every raw JSON file).

| Workflow archive | What it contains | Engines with usable data |
|---|---|---|
| Smoke test | L0–L2 on 3 engines | Chromium, Lightpanda, Obscura (L0 only usable) |
| Arena full ladder | 10 engines × L0–L6 (930 test results) | Chromium, Chromium-headed, Lightpanda |
| Crawl stress | 5 worker counts × engines | Chromium, Chromium-headed, Lightpanda |
| Breaking points | 14 ramps × engines | Chromium, Chromium-headed, Lightpanda |
| Stealth lab | L5 tracks incl. external detectors | Chromium ×2, Lightpanda, Obscura ×2 (external only) |
| Real-world pages | 39 sites × 5 engines | Chromium, Lightpanda, Obscura ×2, servo-fetch |

## 2. The most important picture: *what did we actually measure?*

![Coverage heatmap](images/fig-coverage-heatmap.png)
<sub>Figure 2 — Share of tests per engine and level that produced a valid engine verdict. Anything below 100 % is a harness/integration failure, not an engine verdict.</sub>

![Failure taxonomy](images/fig-failure-taxonomy.png)
<sub>Figure 3 — Of 930 full-ladder results, only 307 (33 %) are valid verdicts; 71 are principled skips; the remaining 552 (59 %) are integration failures.</sub>

Causes (all verified in the logs and error strings of the result files):

| Cause | Engines | Mechanism |
|---|---|---|
| **SSRF guard on loopback** | Obscura, Obscura-stealth, servo-fetch | Obscura returned *"blocked: private/internal IP"* for `127.0.0.1`; servo-fetch exited with *"address not allowed: 127.0.0.1"*. Both are deliberate protections — see [Security and Trust](Security-and-Trust). The same engines browsed the public web fine ([Real-World Pages](Results-Real-World-Pages)). |
| **Engine failed to start** | Moli, Navette | Moli: the install fallback copied the `snap` launcher, so `moli serve` printed *"unknown command serve"*. Navette: the log shows it announced a listener on `127.0.0.1:9222`, yet our readiness probe never connected (root cause unresolved). |
| **servoshell missing** | servo-agent | The Python package drives a separate Servo shell binary that CI did not provide. |
| **MCP session not started** | Browserr | The server requires an explicit `browser_start` before navigation; our generic MCP driver did not call it. |
| **No result file** | Kitesurf | Only the start log line exists; the job produced no JSON (a long Bazel/Wrangler build). |

> [!IMPORTANT]
> **Consequence:** any statement of the form "Chromium beat engine X on test Y" is *unsupported* for seven of ten configurations. The wiki therefore makes comparative claims only for Chromium vs Lightpanda (local ladder) and for the five engines that ran the external real-world and detector pages.

## 3. Per-level scores for the three complete configurations

Score $S_{e\ell}$ from [Experiment Design §4.1](Experiment-Design) (skips/observations/blocked excluded; ramps partial credit):

| Level | Chromium | Chromium-headed | Lightpanda |
|---|---:|---:|---:|
| L0 Boot | 100 % | 100 % | 100 % |
| L1 Static | 100 % | 100 % | 100 % |
| L2 JS runtime | 95 % | 95 % | **86 %** |
| L3 Interaction | 88 % | 88 % | 88 % |
| L4 Behaviours | 100 % | 86 % | 91 % |
| L5 Stealth | 75 % | 75 % | **25 %** |
| L6 Breaking points | 87 % | 85 % | **76 %** |

Read these with care: the identical 88 % in L3 and part of the 5 % L2 gap are **test bugs shared by every engine** (shadow-DOM `innerText` assumption, Worker test) — after correcting them Chromium's local ladder is effectively clean, and the *real* differences are Lightpanda's missing iframe/canvas/worker/captcha support ([Reliability and Coverage](Results-Reliability-and-Coverage)).

## 4. Reading guide

```mermaid
flowchart LR
    A[Overview] --> B[Reliability & coverage<br/>who ran, who is complete]
    A --> C[Speed & memory<br/>Lightpanda's edge, verified]
    A --> D[Scale & breaking points<br/>where it falls over]
    A --> E[Stealth & fingerprints<br/>identity coherence, TLS]
    A --> F[Real-world pages<br/>31 vs 32 of 39]
    B & C & D & E & F --> G[Threats to validity<br/>every bug we found]
```

## 5. Check your understanding

<details><summary><b>Q1.</b> Why can't we conclude that Moli is "worse" than Chromium from this data?</summary>

Moli never started (install fallback produced the wrong binary). There is no engine behaviour to compare — only an integration failure. Moli's own project reports an 81.9 % task-success rate in a [vendor benchmark](https://github.com/lexmount/moli) that we did *not* reproduce.
</details>

<details><summary><b>Q2.</b> What does an SSRF guard protect against and why does it break local testing?</summary>

Server-side request forgery lets an attacker trick a server-side fetcher into contacting internal addresses (cloud metadata endpoints, loopback services). Engines intended for server/agent use block private ranges by default; our fixtures live on 127.0.0.1, so the guard blocked them. See [OWASP SSRF](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery).
</details>

## References
- OWASP — Server-Side Request Forgery — <https://owasp.org/www-community/attacks/Server_Side_Request_Forgery>
- Moli README (vendor benchmark) — <https://github.com/lexmount/moli>
- Obscura README — <https://github.com/h4ckf0r0day/obscura>
