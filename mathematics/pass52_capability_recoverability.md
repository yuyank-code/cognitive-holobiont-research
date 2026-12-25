# Mathematics — Capability Recoverability and Information Survival
**Pass 52 · 2026-12-25**

## 1. Behavioral rather than weight recovery
Let target specialist be f*, reconstruction procedure R, surviving information S, and held-out task distribution D.

BR(R,S;D) = 1 - E_{x~D}[d(f*(x), R(S)(x))]

The discrepancy d should include task outputs, uncertainty/calibration, and action consequences where applicable. Report safety and utility separately; do not let a weighted average hide catastrophic regression.

## 2. Identifiability boundary
If two possible target capabilities C1 and C2 yield identical surviving-information distributions, P(S|C1)=P(S|C2), no procedure that observes only S can reliably distinguish them beyond its prior. A reconstruction algorithm cannot recover arbitrary distinctions absent from its inputs.

I(C;S) is a useful information-survival diagnostic, but it is not by itself a complete measure of practical learnability or sample complexity.

## 3. Unique-information ablation
For organ j, define U_j = M(S) - M(S without Desc(j)), where Desc(j) includes every artifact causally derived from j: summaries, embeddings, adapters, traces, caches, checkpoints, generated datasets and copies. M may be held-out capability score or task-relevant information estimate.

A valid deletion test must remove descendants and close hidden channels, not merely delete the original model file.

## 4. Recovery tiers
T0 restore; T1 repair surviving lineage; T2 transfer from teacher/data/traces; T3 reconstruct from distributed survivors; T4 recover after all unique artifacts are removed. Report tier explicitly.

## 5. Resource-matched recovery
For method m, report utility U_m, safety S_m, calibration K_m, wall time T_m, compute C_m, memory M_m, bytes B_m, and verifier budget V_m. A method is not superior if it wins only by using more hidden information or substantially greater resources.

## 6. Byzantine influence
Model recovery is itself a multi-agent learning protocol. Measure how much a malicious peer changes the replacement's behavior and bound the attack surface using explicit communication topology, source lineage, independent validation and abstention. Quorum agreement is not semantic truth.
