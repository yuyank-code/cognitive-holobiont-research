# Experiment Backlog — Pass 52: Regeneration Audit
**Date:** 2026-12-25

## Primary experiment: deletion matrix
Create a specialist with private held-out capabilities. Record all artifact lineage, then remove artifacts factorially:
- target checkpoint and optimizer state;
- adapters and base checkpoint;
- training and evaluation data;
- teacher/API access;
- demonstrations and interaction traces;
- episodic and semantic memories;
- activation fingerprints and repair metadata;
- peer replicas, generated datasets and cached embeddings;
- external retrieval and model registry access.

## Baselines
1. Exact backup restore (T0).
2. Same-lineage repair / HyperRepair-style method (T1).
3. Live teacher distillation (T2).
4. Trace/data-only distillation (T2).
5. Model merging (composition baseline).
6. Retrieval and procedural memory.
7. Independent retraining from allowed surviving data.
8. Base model / best-of-K / single model with full information upper bound.
9. Peer reconstruction with only declared survivors (T3/T4).

## Measurements
- held-out behavioral discrepancy;
- capability-specific task success, including rare skills;
- calibration and abstention;
- safety and backdoor susceptibility;
- OOD transfer;
- privacy leakage and memorization;
- latency, compute, memory, bytes, wall time and verifier budget;
- lineage completeness and hidden-channel audit.

## Controls
- Randomize task/capability assignment and deletion order.
- Seal evaluation tasks and acceptance criteria.
- Use independent evaluators and test-set access controls.
- Audit all network, cache, registry and artifact access.
- Repeat across seeds, model families and capability difficulty.
- Include poisoned and Byzantine peer conditions.
- Compare diverse versus correlated survivors.
- Preserve failed reconstruction cases.

## Decision gate
Do not implement a general Hypernetwork DNA subsystem until at least one Tier 3 experiment shows reliable recovery beyond strong retrieval, backup, teacher-distillation and retraining baselines under matched resources. Tier 4 requires a separate explicit information-survival result.
