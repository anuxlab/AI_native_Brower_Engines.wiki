# Research Directions

> Where do agent research and browser-engine design meet? Each direction below states the *question*, the *grounding* (citations or our data) and a *concrete next experiment*.

## 1. Engine-swapped agent evaluation
**Question.** How do engine gaps (iframes, canvas, layout fidelity) translate into **task-success deltas** for the same agent?
**Grounding.** Benchmarks assume Chromium ([WebArena](https://arxiv.org/abs/2307.13854), [BrowserGym](https://arxiv.org/abs/2412.05467)); we measured the gaps ([Reliability](Results-Reliability-and-Coverage)).
**Experiment.** Run a BrowserGym task subset on Chromium vs Lightpanda vs Moli; regress success on capability coverage $c_e$:
$$
\text{success}_{e}\approx \alpha+\beta\,c_e+\epsilon,\qquad c_e=\frac{\#\text{supported tasks' required features}}{\#\text{features}} .
$$

## 2. Cost-aware engine routing (escalation theory)
**Question.** When should an agent use the cheap engine vs Chromium?
**Formulation.** Contextual bandit with arms $a\in\{\text{light},\text{full}\}$, context $x$ (site, page features, past failures), reward
$$
r(x,a)=\mathbf 1[\text{task success}]-\lambda\,C_a ,
$$
where $C_a$ is resource cost (our ratios: $C_{\text{light}}\approx C_{\text{full}}/30$). Escalate-on-failure is the simplest policy ([Agent Frameworks](Agent-Frameworks)); learned policies could cut the fallback rate $p$.

## 3. Observation-native engines
**Question.** If agents read AX/Markdown, why compute a visual render tree at all? Could an engine produce an **AX-first** or **distilled-DOM-first** representation directly?
**Grounding.** [Agent-E](https://arxiv.org/abs/2407.13032), [AgentOccam](https://arxiv.org/abs/2410.13825), Playwright MCP snapshots, servo-agent `read_page`, Moli's on-demand layout ([Observation](Observation-and-Action-Spaces)).
**Experiment.** Measure bytes/tokens per step and success across observation formats on identical engines.

## 4. Capability negotiation: WebMCP and beyond
**Question.** Can pages declare tools so agents stop scraping? What are the security semantics (who may call what, with whose authority)?
**Grounding.** [WebMCP proposal](https://webmachinelearning.github.io/webmcp/); Moli's native WebMCP tooling; [Beyond Browsing](https://arxiv.org/abs/2410.16464) for API-vs-GUI hybrids.
**Experiment.** WebMCP-enabled fixtures vs DOM-driven runs: success, steps, tokens, injection exposure.

## 5. Security by architecture
**Question.** Can engines enforce agent security policy *below* the LLM?
**Grounding.** CaMeL's capability separation ([paper](https://arxiv.org/abs/2503.18813)); Kitesurf's single outbound sandbox; Browserr's fail-closed networking; SSRF guards ([Security](Security-and-Trust)); prompt-injection benchmarks ([AgentDojo](https://arxiv.org/abs/2406.13352)).
**Experiment.** Implement *origin-tainted* content tracking in an engine: text from page origin $o$ carries a label; tool calls consuming labelled data require policy checks. Measure attack success vs utility.

## 6. Verified identity for agents
**Question.** Replace guess-the-bot heuristics with **authenticated agents**.
**Grounding.** [HTTP Message Signatures (RFC 9421)](https://www.rfc-editor.org/rfc/rfc9421) and vendor programmes ([Cloudflare Bots](https://developers.cloudflare.com/bots/)); our finding that identity incoherence is the dominant signal ([Anti-Bot](Anti-Bot-and-Fingerprinting)).
**Experiment.** Engines that sign requests; compare challenge rates to disguised identities on cooperating sites.

## 7. Standards-grounded conformance for "agent-relevant" subsets
**Question.** Define a **WPT profile** (DOM, fetch, shadow-dom, observers, forms…) that approximates what agents need.
**Grounding.** [WPT](https://wpt.fyi); Kitesurf's goalposts; Lightpanda's WPT testing; our ladder.
**Experiment.** Map our L2–L4 tests to WPT directories; publish an *agent-profile conformance score* per engine.

## 8. RL and training environments at scale
**Question.** How does per-session cost shape RL for web agents?
**Grounding.** [WebShop](https://arxiv.org/abs/2207.01206)/[MiniWoB](http://proceedings.mlr.press/v70/shi17a.html) lineage; Moli's RL motivation; Browserbase's evaluation partnerships ([DeepMind](https://www.browserbase.com/blog/evaluating-browser-agents), [Microsoft](https://www.browserbase.com/blog/training-computer-use-models-in-the-real-world-with-microsoft)).
**Model.** Training throughput $\Lambda\approx \min\bigl(S/\bar t_{\text{ep}},\ M_{\text{host}}/m\bigr)$ with $S$ sessions, mean episode time $\bar t_{\text{ep}}$, host memory $M_{\text{host}}$ and per-session memory $m$ — the light-engine regime changes the second term by ≈30×.

## 9. Determinism and "settledness"
**Question.** What does *page ready* mean? Network idle, DOM quiescence, JS microtasks drained? Engines differ; agents flake.
**Experiment.** Formal event-loop trace comparison across engines using our microtask/defer-order fixtures extended with fuzzed timers.

## 10. Energy and cost accounting
**Question.** Carbon/$ per successful task by engine and routing policy.
**Model.** $E_{\text{task}}=\sum_{s}(P_{\text{cpu}}t_s+P_{\text{mem}}m_s t_s)/\Pr(\text{success})$; combine our PSS and latency measurements with provider power/price data.

## 11. A research agenda in one picture

```mermaid
mindmap
  root((AI-native browsing))
    Engines
      Subset conformance profiles
      On-demand layout
      Observation-native output
      Isolate / serverless designs
    Interfaces
      CDP subsets
      MCP tool semantics
      WebMCP capability negotiation
    Agents
      Engine-aware routing
      Observation engineering
      RL at scale
    Trust
      Origin-tainted data flow
      Verified agent identity
      Fail-closed networking
    Measurement
      Self-validating benchmarks
      Task-level evaluation
      Cost and energy accounting
```

## 12. Check your understanding

<details><summary><b>Q1.</b> Why is routing between engines a bandit problem?</summary>

Each task presents a context, the choice (light vs full) yields a stochastic reward (success minus cost), and feedback is observed only for the chosen arm.
</details>

<details><summary><b>Q2.</b> How could an engine contribute to prompt-injection defence?</summary>

By labelling content with its origin and enforcing policy on data flowing from untrusted origins into tool calls — capability-based isolation enforced outside the LLM.
</details>

<details><summary><b>Q3.</b> What would an "agent-profile WPT score" enable?</summary>

A standards-grounded, comparable measure of agent-relevant completeness across engines, independent of our own fixtures.
</details>

## References
- WebArena — <https://arxiv.org/abs/2307.13854> · BrowserGym — <https://arxiv.org/abs/2412.05467> · Agent-E — <https://arxiv.org/abs/2407.13032> · AgentOccam — <https://arxiv.org/abs/2410.13825> · Beyond Browsing — <https://arxiv.org/abs/2410.16464>
- WebMCP — <https://webmachinelearning.github.io/webmcp/> · CaMeL — <https://arxiv.org/abs/2503.18813> · AgentDojo — <https://arxiv.org/abs/2406.13352>
- RFC 9421 — <https://www.rfc-editor.org/rfc/rfc9421> · Cloudflare Bots — <https://developers.cloudflare.com/bots/> · WPT — <https://wpt.fyi>
- WebShop — <https://arxiv.org/abs/2207.01206> · MiniWoB — <http://proceedings.mlr.press/v70/shi17a.html>
