# Research Pass 50 — Sharing is not reasoning; topology is not truth
**Date:** 2026-12-23

## Scope
Investigate the Treatise's Collective Evidence Protocol, distributed memory and Meta-Organ: when recursive training on group discussions improves collective capability, whether communication topology can preserve correct evidence while correcting errors, and how self-modification can avoid misevolution. This pass asks whether the federation learns to reason better or merely learns to disclose and route information better.

## New evidence

1. **Zhu, Chen & Zheng, “Learning to Share, Not to Reason” (arXiv:2612.15369, submitted 9 Dec 2026; working paper/preprint).** Rebuilds recursive collective intelligence with a 4B model and LoRA across four generations and two lineages, reporting 7,326 runs. Full private-fact disclosure rises from 0 to about 0.86, but accuracy plateaus around 0.80 after one generation, with only ~0.03 further gain. Accuracy conditioned on all facts remains ~0.84–0.89 across generations; estimated system ceiling 0.86–0.87 is below 0.92 for one agent given all facts. This is a crucial decomposition: recursive training improves sharing/transmission, not underlying reasoning in the tested setup. It also reports that training must continue from the latest group's output; reverting to untrained outputs costs 0.10–0.14 accuracy by generation three. Preprint, narrow 4B reconstruction and two lineages; not a general verdict on recursive collective intelligence.
2. **Zhang et al., “Retaining Truth while Correcting Errors: Pareto-Frontier Communication Topologies…” (arXiv:2612.16188, submitted 10 Dec 2026; preprint).** Proposes Truth Retention (TR) and Error Correction (EC) process metrics and searches a Pareto frontier of communication DAGs. Tests on 12 datasets; reports up to 36.4% improvement over general baselines for its best strategy. Treat as promising but unreviewed; “up to” is not an average effect, and topology selection/observation budgets must be matched. The useful conceptual advance is that preserving correct upstream claims and repairing erroneous ones are distinct objectives.
3. **Bilsel et al., “Self-Evolve Safely” (arXiv:2612.02376, 1 Dec 2026; preprint).** Introduces uncertainty and intent-alignment signals for detecting “misevolution” across model, tool, workflow and memory pathways; proposes ADAPT and reports reductions of up to 65 percentage points in tested settings. Its examples include safety regressions through tool reuse, workflow selection and biased memory. Useful warning and candidate evaluation signals, but not evidence of universally safe recursive self-modification; benchmarks and modalities are bounded and independent replication is pending.
4. **Narayan et al., “Reliability Must Be A Protocol-Level Requirement of the Agentic Web” (arXiv:2612.16953, 10 Dec 2026; preprint).** Argues that transport/schema-valid messages can be semantically corrupted and that stateful session contracts, task bounds and execution-oracle checks are needed before commit. Reports zero false commitments for its ACP prototype across four benchmarks and three model families under injected tool-output noise, versus substantial failures for the tested MCP baseline. These strong claims are from a preprint and depend on the availability/validity of execution oracles; do not generalize to tasks without deterministic oracles.
5. **HiddenBench (ICML 2026, peer-reviewed)** remains the prior anchor: collective systems can fail to elicit distributed private facts. Pass 50 adds a more precise question: even if sharing improves, does conditional reasoning improve?

## Treatise claim vs evidence vs inference
- **Treatise hypothesis:** recursive collective learning and shared experience can make the federation progressively more intelligent.
- **External evidence:** one new small-model RCI reconstruction improves fact sharing but leaves conditional reasoning stable; topology preprint separates truth retention from error correction; self-evolution preprint documents misevolution pathways; protocol preprint argues semantic validity needs commit-time checks.
- **Inference:** “collective improvement” must be decomposed into discovery, disclosure, integration, reasoning, calibration, and safe commitment. A rising group score alone cannot identify which capability improved.
- **Unresolved:** whether heterogeneous organ populations, richer task distributions, stronger verification and longer training can improve conditional reasoning without merely amplifying the behavior rewarded by the group's verifier.

## Architecture decision
Add a **Sharing–Reasoning Decomposition (SRD)** to the Collective Evidence Protocol. For every benchmark, measure (a) fraction of private facts discovered, (b) fraction correctly disclosed, (c) receiver integration conditional on receipt, (d) accuracy conditional on complete evidence, (e) calibration/abstention, and (f) false-commitment rate. Keep these metrics separate.

Add two topology objectives: Truth Retention and Error Correction. Do not collapse them into one score; preserve the Pareto set and choose according to task risk. Correctness-critical pipelines may prioritize retention and require independent evidence before correction. Exploratory pipelines may accept more correction attempts but retain provenance and rollback.

For recursive adaptation, use a governed evidence pipeline: verified trajectory collection, source-lineage and verifier audit, mutation proposal, sandbox replay, held-out evaluation, safety/privacy/fairness regression tests, canary, reversible promotion. The verifier itself must be independently audited; self-generated discussions can amplify shared blind spots.

For external effects, require protocol-level task/session state, explicit preconditions and postconditions, idempotency keys, effect receipts, and an execution oracle where one exists. If no reliable oracle exists, require independent review or abstention rather than claim deterministic correctness.

## Mathematical formalization
Let K be the set of required private facts, D the event that all are discovered, S the event that all are correctly shared, I the event that the receiver integrates the facts, and R the event that reasoning from complete evidence is correct.

A useful decomposition is:
P(correct) = sum over k of P(K_available=k) P(correct | k facts available).
Do not infer improved reasoning from a rise in P(D) or P(S). Estimate P(R | all required facts available) separately.

For topology G define:
TR(G)=P(correct upstream claim remains intact after downstream communication | claim was correct)
EC(G)=P(erroneous upstream claim is corrected | claim was erroneous).
These are process measures, not truth guarantees; both require ground-truth or independently adjudicated labels and uncertainty intervals.

Define false commitment:
FC = 1[system commits an external effect or authoritative conclusion while required postcondition/evidence predicate is false].
Report FCR with confidence intervals and stratify by oracle coverage. Zero observed failures is not a universal guarantee.

## Contradictions and limitations
- More sharing can raise group accuracy without improving individual reasoning.
- More aggressive correction can destroy correct minority evidence; retention and correction may trade off.
- Recursion can optimize what its verifier rewards, not the intended objective.
- A protocol can enforce an available oracle but cannot conjure a trustworthy oracle for open-ended claims.
- Self-reported uncertainty may itself drift or be miscalibrated.
- Preprint effect sizes require replication and full compute/information-budget accounting.

## Experiment backlog
1. Reproduce RCI decomposition across multiple model families, 1B–30B scale bands, heterogeneous specialists and at least three independent lineages.
2. Construct paired conditions with identical total facts but varied disclosure, plus a single-agent complete-information oracle baseline.
3. Measure fact discovery, disclosure, integration and conditional reasoning separately over generations.
4. Compare TR/EC topology Pareto frontiers with fixed message, token, latency and verifier budgets; include star, chain, fully connected, debate, task queue and adaptive DAG.
5. Inject correct minority facts, plausible false claims, correlated source poisoning and Byzantine agents; measure preservation and correction separately.
6. Audit verifier gaming and recursive data contamination; hold out facts, task families and evaluators.
7. Test protocol commit gates with deterministic, partial and unavailable oracles; include timeout-after-effect and retry cases.
8. Test ADAPT-like uncertainty/intent monitors against calibrated baselines and adversarially manipulated confidence.

## Falsification
The claim that recursive collective learning improves reasoning is falsified for a tested domain if conditional accuracy given complete evidence does not improve over generations, even when sharing rises. The claim that topology adaptation adds value is falsified if selected topologies fail to beat fixed baselines under matched budgets or if gains vanish on held-out topologies/tasks. Safe self-modification is not established if safety, privacy, truthfulness or intent fidelity regress despite task-score gains. Protocol reliability claims must be restricted wherever no trustworthy postcondition oracle exists.

## Sources
- Zhu, Chen & Zheng (2026), arXiv:2612.15369, https://arxiv.org/abs/2612.15369
- Zhang et al. (2026), arXiv:2612.16188, https://arxiv.org/abs/2612.16188
- Bilsel et al. (2026), arXiv:2612.02376, https://arxiv.org/abs/2612.02376
- Narayan et al. (2026), arXiv:2612.16953, https://arxiv.org/abs/2612.16953
- Li et al. (ICML 2026), HiddenBench, https://proceedings.mlr.press/v306/li26ej.html
