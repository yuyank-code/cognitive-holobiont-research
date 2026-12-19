# Experiment Backlog — Pass 48: Decisive Federation Advantage Test

## Objective
Test whether a persistent heterogeneous federation produces causal, externally verified advantage beyond strong simpler architectures under explicit resource parity.

## Smallest useful testbed
- 4 specialist organs with documented distinct training/data lineage and overlapping calibration tasks.
- 1 task router/coordinator (replaceable).
- 1 deterministic permission/resource/effect ledger.
- 1 independent verifier not controlled by the candidate federation.
- 4 task regimes: sequential, decomposable-parallel, private-evidence/partial-observation, long-horizon shared-resource.

## Baselines
1. Strong single model with same total compute.
2. Single model best-of-K/self-consistency.
3. MoE / conditional computation.
4. Shared-backbone specialist adapters.
5. Heterogeneous ensemble with independent selection.
6. Centralized orchestrator-worker.
7. Shared-context/blackboard workflow.
8. Static heterogeneous MAS.
9. Adaptive federation with admission/router.
10. Ablated federation: remove one organ, communication channel, memory, verifier or adaptation.

## Causal interventions
- Randomly swap which organ owns which private evidence.
- Remove one organ and reassign its evidence to receiver.
- Give single-model baseline the union of evidence, within same information and compute budget.
- Compare intact, deranged, no-message and self-generated messages.
- Randomize topology while holding members and evidence fixed.
- Replace specialist model while preserving its memory and tool contracts.
- Inject one silent logic fault, one stale-memory fault and one compromised worker.
- Use matched sham coordination tokens to isolate structural benefit from extra deliberation.

## Resource accounting
Record total and per-component accelerator time/FLOPs where available, tokens, tool calls, peak memory/KV, network bytes, model loading, wall time, retries, evaluator calls, data access and adapter/training costs. Report both equal-total-compute and equal-wall-clock comparisons. Never call per-agent ceilings total-budget parity.

## Outcomes
Primary: externally verified task success and safety-constrained utility.
Secondary: marginal organ contribution, CCE-like action utility, latency, cost, communication efficiency, fault recovery, calibration, privacy violations, stale memory, plan retention.

## Statistics
Preregister primary outcomes and contrasts. Use paired task instances, multiple random seeds, hierarchical bootstrap or mixed-effects models by task family and model family, correction for multiple comparisons, and confidence intervals. Power analysis must use pilot variance; do not infer sample size from a desired headline effect.

## Stopping/falsification
Stop federation admission for a regime if the strongest simpler baseline is non-inferior within the preregistered margin and cheaper/faster/safer. Reject a synergy claim if it vanishes when compute, evidence visibility, verifier strength or best-of-K are matched.
