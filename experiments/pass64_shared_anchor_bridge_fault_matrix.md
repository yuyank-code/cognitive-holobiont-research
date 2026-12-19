# Experiment Backlog — Pass 64: SABFM

## Objective
Test whether latent bridges improve task performance and whether the bridge ecosystem retains independent recovery paths under shared dependency compromise.

## Design
- At least two model families and two modalities/tasks where available.
- Train bridges on disjoint and shared anchor sets.
- Inject anchor poisoning, distribution shift, bridge-weight compromise, evaluator compromise and common-code compromise.
- Include typed-message, no-communication, best-of-K, same-family ensemble, MoE and union-of-evidence single-model baselines.
- Match total compute, information, memory, bandwidth, latency and verifier budget.

## Required controls
- True versus shuffled/deranged anchors.
- Same task information but no latent bridge.
- Receiver self-generation.
- Bridge retraining with clean independent anchors.
- Bridge retraining using contaminated anchors.
- Independent evaluator and compromised-evaluator conditions.

## Outcomes
Task success and calibration; error correlation; conditional co-failure lift; rare/OOD retention; anchor leakage; recovery time; total cost; fallback rate; false quarantine.

## Preregistered interpretation
A bridge is useful only if net utility exceeds typed baseline on held-out tasks. A recovery path is independent only if it retains performance after interventions on the shared dependencies claimed to be absent. Report per-task and per-fault results with confidence intervals.
