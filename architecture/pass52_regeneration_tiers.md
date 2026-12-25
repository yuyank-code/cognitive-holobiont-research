# Architecture — Regeneration Tiers and Recovery Admission
**Pass 52 · 2026-12-25**

## Design rule
The Holobiont should label every recovery operation by its information source and recovery tier. Do not use “regeneration” as an umbrella label.

| Tier | Operation | Required surviving information |
|---|---|---|
| T0 | Restart/restore | Exact checkpoint or backup |
| T1 | Repair | Surviving target/lineage artifacts, base, adapter or fingerprints |
| T2 | Transfer | Teacher, demonstrations, traces or informative dataset |
| T3 | Reconstruct | Distributed surviving evidence; no original target checkpoint or live teacher |
| T4 | Post-deletion recovery | No target-unique artifacts remain; capability must be identifiable from other surviving information |

## Recovery workflow
1. Detect and characterize the failed capability.
2. Freeze and preserve evidence; isolate compromised artifacts.
3. Build a complete artifact-lineage inventory.
4. Declare the allowed surviving information and recovery tier.
5. Select candidate recovery methods and resource budgets.
6. Train/repair in a sandbox with no production write access.
7. Evaluate on sealed task, safety, calibration and OOD suites.
8. Red-team for poisoned peer inputs, backdoors and evaluator manipulation.
9. Compare against incumbent, backup, teacher-transfer, retrieval, merge and retraining baselines.
10. Canary, monitor, and allow rollback; preserve lineage and exact source provenance.

## Security constraints
- Reconstruction agents do not control acceptance tests.
- Peer claims pass through bounded, auditable communication; no unrestricted direct privilege propagation.
- Every training datum and latent/summary derivative carries lineage and taint.
- Shared hypernetwork, codec, evaluator and registry are common-mode failure domains.
- Failed or uncertain recovery results in degraded capability/abstention, not fabricated confidence.

## Current decision
Keep Hypernetwork DNA as a research hypothesis. Prioritize a controlled deletion/recovery benchmark before designing a universal generative regeneration subsystem.
