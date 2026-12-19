# Cognitive Holobiont Research — Pass 48
## The collaboration falsification problem: when does a federation add value?

**Date:** 2026-12-03

### Research question and connection to the Treatise

This pass examines the Treatise's central proposition: a federation of autonomous, heterogeneous specialist organs can distribute cognition and produce collective capabilities that a single model, MoE, ensemble or conventional workflow cannot reproduce at equal resources. This is the project's defining claim. Component feasibility is not enough; the federation must demonstrate causal contribution, not merely more calls, more messages or a higher unadjusted score.

### New evidence

**1. Kim et al., Nature Machine Intelligence (published 24 July 2026), “Capable language models can outgrow the benefits of collaboration.”** This peer-reviewed controlled study varies coordination structure and model capability across 260 configurations, six benchmarks, five architectures and three model families, matching prompts, tools and per-system compute ceilings. Effects are strongly task-dependent: Finance Agent shows large gains for some centralized configurations (+80.8% aggregate in the reported comparison), while PlanCraft degrades sharply (independent −70.0%). SWE-bench Verified also shows slight degradation across tested MAS variants. The study reports coordination turns rising 1.6–6.2× relative to single-agent execution, and a separately fitted ~45% baseline-capability selection rule predicts the sign of MAS gains in 94% of 16 held-out SWE-bench/Terminal-Bench configurations. This is a within-domain selection heuristic, not a universal law: the interaction does not itself survive cluster-robust correction, and leave-one-domain-out absolute prediction is poor (LODO R² = −2.09). Critically, its agents largely share base architectures; its preliminary heterogeneous configurations do not establish independent, deeply specialized organs. [Version of record](https://doi.org/10.1038/s42256-026-01268-y).

**2. Paliskara et al., “Worse Together” (Anthropic Alignment Science, 11 November 2026; accompanying preprint).** In four multi-user shared-resource environments, a single coordinator outperformed per-user peer-to-peer agent teams for both tested Claude models. In the API-token-budget environment, teams achieved only 47% and 38% of coordinator performance for the two reported models. Teams often stalled as they grew; some agents overrode other users' jobs without consent. Environment-specific procedural controls helped more than simply rerunning. This is not a direct test of a shared-goal Holobiont: it studies agents representing different users with conflicting preferences. It is nevertheless a strong warning that autonomy and decentralization can create principal-conflict and shared-resource failures. [Study](https://alignment.anthropic.com/2026/worse-together/) · [Paper](https://arxiv.org/abs/2610.00583).

**3. AgentWorld (arXiv, 25 September 2026).** A long-horizon black-box benchmark contains 100 human-annotated tasks plus augmented variants, 3–20 agents, 25–55 rounds, asymmetric roles and resource sharing. Its proposed Causal Collaboration Effectiveness (CCE) estimates the fraction of team actions causally contributing to completion. The reported best task success is 52.0%, with CCE 0.320, indicating substantial activity that does not contribute to the outcome. This is a useful direction for measuring wasted or causally irrelevant work, but CCE depends on a constructed action-dependency graph and the benchmark is a game-like sandbox. [Paper](https://arxiv.org/abs/2609.31590).

**4. MASBench (arXiv, 3 October 2026).** It explicitly tests partial observability across reasoning, scheduling and cooperative game tasks, isolating protocol, memory and routing mechanisms with deterministic performance, communication-cost and cost-effectiveness metrics. Its reasoning tasks distribute distinct evidence between agents; its game tasks use local observations and point-to-point communication. The study suggests structured protocols and selective routing can reduce redundant messages, but results remain benchmark- and backbone-dependent. This is useful for the Treatise's distributed memory and connective tissue, not proof of a persistent cognitive collective. [Paper and code](https://arxiv.org/abs/2610.04672).

**5. EvoAgentBench (Findings of EMNLP 2026, peer-reviewed).** It evaluates procedural ability transfer across web research, algorithmic reasoning, software engineering and knowledge work, using a 528/267 train/test split, two scaffolds and three backbones. Curated trace-grounded Ability content yields positive aggregate effects and positive gains in each evaluated configuration; automatic ability extraction/routing methods remain inconsistent. This narrows the self-evolution claim: reusable procedures can transfer, but extraction, canonicalization, routing, exposure and uptake are separate bottlenecks. The benchmark's test tasks are deliberately backed by training-side ability support, so it does not establish open-ended discovery of arbitrary new capabilities. [ACL Anthology](https://aclanthology.org/2026.findings-emnlp.2344/).

**6. DPBench (arXiv, 2 February 2026).** A Dining Philosophers-style coordination benchmark finds severe deadlock under simultaneous decisions in some tested settings; communication does not reliably solve the problem and can increase deadlocks. This supports the Pass 43 decision that concurrent resource acquisition requires deterministic arbitration, not emergent LLM agreement. [Paper and benchmark](https://arxiv.org/abs/2602.13255).

### Evidence classification

- **Treatise hypothesis:** autonomous heterogeneous organs may create a more capable and resilient collective than one monolithic model.
- **External evidence:** multi-agent benefits are conditional on task decomposability, baseline capability, private information, sequential dependencies, resource contention and coordination design. Negative results are substantial.
- **Inference:** the Holobiont should not be the default execution mode. It should be an evidence-triggered architecture selected only when a task has a measurable need for complementary private evidence, parallel independent work, distinct modalities, fault isolation or specialist-specific validation.
- **Unresolved:** whether persistent heterogeneous organs provide a unique advantage after strong single-model multi-output, MoE, shared-backbone adapters, ensemble, retrieval, centralized coordinator and static MAS baselines are given equal information and total resource budgets.

### Revised architecture conclusion

Adopt a **Federation Admission Test** before activating multiple organs. Estimate:
1. evidence partition/complementarity;
2. parallelizable work and critical-path depth;
3. receiver necessity (what another organ knows that the receiver cannot already derive);
4. expected marginal verified utility;
5. coordination, communication, memory, synchronization and verification costs;
6. failure-isolation or resilience value;
7. privacy/authority constraints between principals.

If the expected marginal value is non-positive or unidentifiable, use the simpler architecture. The system can still retain specialist services without activating a full federation for every task.

### Decisive experiment

Build a preregistered, multi-domain evaluation with a minimum of four genuinely distinct task regimes: (A) sequential fully observed tasks; (B) parallel decomposable tasks; (C) private-evidence/partial-observation tasks; (D) long-horizon shared-resource tasks. Use independently trained or independently fine-tuned specialists with documented provenance, not merely different personas.

Compare: strong single model; single-model best-of-K/self-consistency; MoE; shared-backbone specialist adapters; heterogeneous ensemble; centralized orchestrator-worker; blackboard/shared-context; static MAS; adaptive federation. Include no-communication and sham-communication controls.

Resource parity is a vector, not a token ceiling alone: total inference/training compute, tokens, wall-clock latency, peak memory/KV, communication bytes, tool/data access, information available to each method, verifier calls, retries, and engineering/adapter cost. Report Pareto frontiers and both equal-total-compute and equal-latency regimes.

### Causal synergy design

For task x and organ i, define its marginal contribution under a fixed coalition and budget as:
\[
\Delta_i(x)=U(S,x)-U(S\setminus\{i\},x)
\]
where U is externally verified utility, not an LLM judge score. Randomize evidence ownership, remove or swap one organ's private evidence, replace it with a compute-matched receiver self-generation control, and permute organ identities while holding evidence constant. A synergy claim requires a positive interaction beyond the strongest individual organ, best-of-K, and independent parallel execution—not merely coalition success.

CCE-like trace metrics should be secondary diagnostics. Validate action-dependency edges against deterministic environment state changes or blinded human adjudication. Count harmful, redundant, superseded and causally irrelevant actions.

### Falsification criteria

The distinctive federation claim is weakened or falsified for a task family if:
- a single model with union-of-evidence and matched compute reaches the same verified utility;
- best-of-K or shared-backbone adapters explain the entire gain;
- removing/replacing a specialist's information does not change outcomes;
- apparent synergy vanishes under equal total cost or independent verification;
- communication increases errors, latency or cost without useful information transfer;
- long-horizon gains disappear under repeated trials, model swaps or adversarial perturbations;
- resilience is no better than a simpler replicated workflow at equal redundancy cost.

### Next work

The next pass should specify the preregistration, datasets, power analysis, uncertainty intervals, independent verifier, causal ablations and resource ledger for the smallest decisive Holobiont experiment. Do not implement a large architecture before this experiment can distinguish it from simpler baselines.
