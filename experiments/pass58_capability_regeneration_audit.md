# Experiment Backlog — Pass 58: Capability Regeneration Audit

## Hypothesis
A heterogeneous federation can recover a deleted specialist capability from surviving organs better than a single learner with the same surviving information and total resources, without hidden artifact leakage or common-mode failure.

## Design
1. Train several independently initialized specialist organs on disjoint, privately generated capability families.
2. Pre-register hidden test distributions: common, rare, compositional, OOD, adversarial, calibration and safety.
3. Record all information loci: weights, adapters, task embeddings, data, optimizer state, generators, teachers, caches, retrieval indexes, summaries and transcripts.
4. Randomize deletion regimes, including strict target-artifact deletion and joint shared-generator/codec compromise.
5. Compare backup, retained-base adapter, hypernetwork, teacher distillation, peer-only reconstruction, single learner with union of surviving evidence, retrieval and retraining baselines.
6. Match total compute, tokens, memory, information access, bandwidth, latency and verifier budget.
7. Use an evaluator vault inaccessible to recovery agents; test paraphrases and novel compositions.
8. Run residual recovery attacks after claimed deletion and after replacement deployment.

## Primary outcomes
- capability-level utility by slice;
- peer marginal contribution over union-evidence single learner;
- residual recoverability after deletion;
- calibration and safety retention;
- hidden artifact leakage rate;
- recovery cost and latency;
- performance under shared hypernetwork, data, codec and evaluator compromise.

## Required controls
- sham deletion;
- no-peer recovery;
- same-model peer recovery;
- heterogeneous peer recovery;
- best-of-K;
- MoE/shared-backbone+adapter;
- backup restore;
- teacher available/unavailable;
- public-prior-only;
- evidence ownership swaps.

## Falsification criteria
The distinct peer-regeneration claim fails in a tested regime if peer recovery is not better than the union-evidence single learner at matched cost, depends on undeclared residual artifacts, or loses rare/OOD/safety performance despite common-task recovery.

Do not interpret a finite benchmark failure as a proof of universal impossibility.