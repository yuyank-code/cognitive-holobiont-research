# Cognitive Holobiont Research — Pass 49
## Preregistering the decisive federation-advantage experiment

**Date:** 2026-12-04

### Research question and Treatise connection

This pass converts Pass 48's broad falsification programme into an executable, preregisterable evaluation. It tests the Treatise's distinctive claim: persistent, heterogeneous specialist organs can create causal collective capability or resilience beyond a strong single model, best-of-K, MoE, ensemble, shared-backbone adapters and conventional MAS under matched information and total resources.

The question is not whether a multi-agent workflow can score well. It is whether the *federation itself* contributes a reproducible advantage after controlling for model capability, evidence access, parallel samples, selection, tools, verification, latency and cost.

### New evidence

1. **BenchAgent — “Do More Agents Help? Controlled and Protocol-Aligned Evaluation of LLM Agent Workflows” (arXiv:2606.05670, v2 revised 9 October 2026).** Across ten reasoning, coding and tool-use benchmarks, six MAS workflows and one single-agent reference use GPT-4.1, common tools/scoring interfaces and aligned execution limits. Three runs over fixed task sets (3,302 instances/configuration/run) report EvoAgent pooled accuracy 79.70% versus Core 76.65%; five other MAS configurations trail Core by 1.71–8.76 points. Debate improves HumanEval by 9.67 points but loses 1.96 pooled points at 1.39× tokens; ChatEval gains 22.25 IFEval points but loses pooled accuracy at 4.34× tokens. This is a strong protocol-alignment direction, but only three runs, one backbone family and recorded token use do not establish full compute/latency/memory parity or heterogeneous specialist advantage. [Paper](https://arxiv.org/abs/2606.05670). [Cite](https://www.alphaxiv.org/abs/2606.05670).

2. **AgentCollabBench — NeurIPS 2026 benchmark listing.** The benchmark describes 900 human-validated diagnostic tasks for instruction decay, false-belief contagion, context leakage and tracer durability. Its listing reports topology explaining 7–40% of variance in multi-hop information survival and identifies converging-DAG synthesis as a bottleneck. This is useful process-level coverage beyond final-answer scoring. The accessible summary page warns that it is model-written and may be wrong; treat the numerical findings as provisional until the paper, artifact and evaluation protocol are independently inspected. [Listing](https://jalammar.github.io/neurips_2026/p/139450/).

3. **Investigating Component Contributions in Multi-Agent ML Systems (ICML 2026, PMLR 306).** Over 4,000 controlled ablations and the dynamic K-live benchmark (25 active competitions) find that iterative feedback contributes more than architectural complexity and that multi-agent coordination can hurt as often as help. This strengthens the need for factorial component ablations and fresh tasks rather than comparing bundled systems alone. Domain is ML-engineering agents, so generalization to other specialist federations is unresolved. [PMLR paper](https://proceedings.mlr.press/v306/kim26ba.html).

4. **MASTraceBench (arXiv:2609.34496).** Proposal trajectories across six tasks show that final MAS answers often fail to surpass the strongest initial proposal; interaction tends to lift weaker proposals while strong initial proposals may regress. Its CLEARS method evaluates claims rather than exchanging whole proposals and reports the highest Collaboration Gain on five of six tasks. This motivates proposal-preservation and claim-level synthesis controls. Limitations: six task settings, mixed static/dynamic tasks and proposal scoring that includes an LLM judge on OptionGen. [Paper](https://arxiv.org/abs/2609.34496).

5. **AgentWorld (arXiv:2609.31590).** Its 3–20-agent, 25–55-round environment introduces Causal Collaboration Effectiveness (CCE). Best reported task success is 52%; best CCE is 0.320. CCE is a useful diagnostic hypothesis, not ground truth: inferred action-dependency edges can misattribute contribution unless validated against environment transitions or blinded human coding. [Paper](https://arxiv.org/abs/2609.31590).

### Evidence classification

- **Treatise hypothesis:** a federation of autonomous heterogeneous organs can produce capability and resilience beyond a monolithic model.
- **External evidence:** collaboration effects are heterogeneous and task-dependent; coordination can regress strong proposals, add substantial cost, lose constraints across hops and underperform simple baselines. Iterative feedback and selection can explain gains attributed to multi-agent complexity.
- **Inference:** the experiment must isolate *information complementarity, distinct competence, parallelism and failure diversity* from extra samples, extra inference, better selection and workflow scaffolding.
- **Unresolved:** whether independently trained specialists produce a unique, persistent collective advantage when the strongest single model receives the same union of task evidence and the same total inference/verification budget.

### Preregistered protocol

**Unit of analysis.** The primary unit is a task instance drawn from a frozen, versioned task-family sampling frame. Each task instance is run across every architecture under paired seeds, matched evidence assignment and a randomized execution order. Repeated stochastic runs are nested within task, not treated as independent task samples.

**Task strata.** Predefine four strata:
A. Sequential, fully observed reasoning (coordination should have little inherent advantage).
B. Parallel decomposable work (independent subproblems and explicit merge criteria).
C. Private-evidence / partial-observation work (no individual organ initially has all evidence).
D. Long-horizon shared-state/resource tasks (memory, concurrent actions, delayed feedback and recovery).

Use at least two task families per stratum, with development and held-out families separated before tuning. Include synthetic tasks with exact ground truth and externally scored natural tasks. Publish task generators, hidden seeds and scoring code where licensing permits.

**Systems.** Compare: (1) strongest single model; (2) single-model best-of-K/self-consistency; (3) MoE; (4) shared-backbone specialist adapters; (5) heterogeneous ensemble with best-of-K/selector; (6) centralized orchestrator-worker; (7) blackboard/shared-context; (8) static heterogeneous MAS; (9) adaptive federation; (10) no-communication/sham-message ablations. Document whether specialists are independently pretrained, independently fine-tuned, adapter-specialized or merely role-prompted. Do not call role prompts independent specialist minds.

**Primary estimand.** For each task stratum, estimate the paired difference in externally verified utility between adaptive federation and the strongest eligible non-federated baseline at the same preregistered resource envelope:
\[
\tau_s=\mathbb{E}_{x\sim D_s}[U(F,x)-U(B^*_s,x)].
\]
The baseline-selection rule must be fixed using development data only. Report the full Pareto frontier in addition to a single operating point.

**Causal organ contribution.** For each organ i, compare the full coalition with a randomized leave-one-organ-out intervention, keeping the task evidence, total budget, tool access and selection opportunity explicit. Also swap evidence ownership while holding organ identity constant; swap organ identity while holding evidence constant; remove messages; replace messages with length/format-matched sham or mismatched content; and compare against a single receiver given the union of evidence. Use factorial interactions to distinguish unique evidence from extra computation or selection.

**Synergy definition.** Do not define synergy as simply coalition score exceeding one organ. Estimate interaction beyond the best individual specialist, best-of-K, independent parallel execution and a single model with union-of-evidence. Report Shapley values only as secondary allocation summaries: they are expensive, coalition-dependent and do not by themselves establish causal mechanism. Predefine the exact utility and coalition budget allocation.

### Resource parity

Treat parity as a vector, not a token count:
- total inference FLOPs or hardware-normalized accelerator-seconds, including every organ, router, verifier and retry;
- training/adapter/hypernetwork cost amortized over a declared deployment volume, plus one-time and marginal costs separately;
- input/output tokens and hidden-state/embedding bytes;
- peak accelerator and host memory, KV-cache occupancy and storage;
- network bytes, message count and synchronization rounds;
- wall-clock p50/p95/p99 latency and critical-path depth;
- tool/API calls, data access and information exposure;
- verifier calls, human adjudication and evaluation compute;
- energy where directly measured, with measurement boundary stated.

Run both equal-total-compute and equal-deadline regimes. A system that cannot meet a resource envelope is recorded as infeasible, not silently given more resources. Report uncertainty intervals and per-task distributions, not pooled averages alone.

### Statistical plan

Use a pilot on development families only to estimate paired task-level variance and intra-task repeated-run correlation. Choose sample size for 90% power at a preregistered smallest effect of interest (SESOI), with family-clustered uncertainty. Use paired hierarchical models or cluster bootstrap over task families; task instances and stochastic repetitions remain nested. Correct the four stratum-level primary comparisons for multiplicity (Holm). Freeze exclusions, missing-run handling, model versions, prompts, stopping rules and analysis code before held-out evaluation. Report all runs and negative results. If the available task-family count is too small for reliable cluster inference, label the study exploratory rather than claiming confirmatory power.

### Primary and secondary outcomes

Primary: externally verified task utility under the resource envelope, separately by stratum.

Secondary: success probability, calibration, critical errors, useful partial completion, latency quantiles, compute, communication, memory, energy, verifier burden, organ marginal effects, evidence-use intervention effects, robustness under single/multiple-organ failure, recovery time and retained capability after replacement.

Process diagnostics: action/proposal trajectories, constraint retention, claim-level preservation, redundant/superseded/harmful actions, provenance coverage and validated causal dependency edges. CCE-like graph metrics are secondary until edge validity is established.

### Falsification criteria

The distinctive federation claim is falsified *for a declared task stratum and operating envelope* if:
- the confidence interval excludes the SESOI in favor of the strongest simpler baseline, or no positive federation effect remains after matched total resources;
- union-of-evidence single-model or best-of-K controls reproduce the gain;
- evidence ownership swaps do not change the output when the supposedly private evidence is removed;
- organ removal has no reproducible effect, or the effect is explained by additional inference/selection;
- gains vanish under independent external scoring;
- the federation's reliability advantage disappears when redundancy, verifier and recovery costs are charged;
- adaptation improves benchmark utility while violating safety, privacy, memory or old-capability constraints.

A null result on one stratum does not falsify every possible Holobiont use. It does constrain the claim and the admission policy.

### Next step

Implement only the benchmark harness and deterministic synthetic task generators after the protocol and analysis plan are reviewed. Do not implement the full Holobiont yet. First validate measurement, logging, cost accounting, evidence ownership randomization and the single-model union-of-evidence control.
