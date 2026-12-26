# Pass 65 experiment backlog — redundancy and recovery

## Preregistered study
**Primary question:** does redundancy preserve capability after a specialist failure, and at what storage/compute/communication cost?

### Conditions
1. No redundancy.
2. Full checkpoint replica.
3. Selective checkpoint/log replay.
4. Output-level erasure-coded ensemble.
5. Distributed task demonstrations and procedural traces.
6. Peer-trained substitute/reconstruction model.

### Deletion/fault factors
- Remove target weights, adapters, private data, teacher/query access, target traces, bridge and anchor set, evaluator, shared base lineage, and selected infrastructure roots independently and in combinations.
- Inject crash/omission, silent corruption, adversarial updates, memory poisoning, bridge poisoning, evaluator compromise and common-provider/common-data failures.

### Baselines and controls
Single specialist; best-of-K; ensemble; MoE/router; task-queue federation; backup/restore; retrieval; distillation with teacher; fine-tuning/retraining. Match compute, memory/storage, bandwidth, latency, information access and verifier budget. Keep an explicit resource vector rather than token-only parity.

### Outcomes
Behavioral fidelity on sealed tasks; capability coverage; calibration; safety regressions; time to recovery; service availability; storage, compute, energy and network overhead; privacy leakage; joint/co-failure probability; false quarantine and reintegration failure.

### Decision rule
A recovery path is called regeneration only if target-unique artifacts and privileged channels are removed, surviving peers reconstruct the predeclared behavioral capability on sealed tasks, independent evaluators validate it, and all resource and dependency paths are audited. Otherwise classify as restore, repair, substitute or transfer.
