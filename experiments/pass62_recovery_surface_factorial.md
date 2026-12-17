# Experiment Backlog — Pass 62: Recovery Surface Factorial

## Objective
Test whether surviving organs can restore a capability after genuine target-specific information removal, while distinguishing restore, recompose, distill, peer-infer and environmental relearning.

## Phase 0 — Preregister
- Select at least two capability families with measurable held-out tasks.
- Freeze target specialist, donor specialists, base checkpoints, data lineage and software versions.
- Seal evaluation sets and define acceptable utility/non-inferiority margins.
- Declare threat model: honest deletion, accidental failure, malicious deletion, shared artifact compromise.
- Match compute, memory, communication, latency and verifier budgets across baselines.

## Phase 1 — Recovery Surface Ledger
Inventory and hash: weights, adapters, merged exports, optimizer states, training data, replay buffers, trajectories, memory tokens, RAG indexes, caches, latent/KV traces, task vectors, gradients, bridge weights, hypernetwork state, container snapshots, teacher/API access and peer-held artifacts.
Classify each as destroyed, retained, inaccessible, quarantined or unknown. Unknown is not equivalent to destroyed.

## Phase 2 — Factorial deletion
Interventions:
A. Remove target checkpoint only.
B. Remove checkpoint + adapters + optimizer state.
C. Also remove target-specific training data, trajectories and replay.
D. Also remove target-specific external memory, retrieval and cache.
E. Also remove traces, task vectors, bridge and generator references.
F. Full audited deletion of all target-specific artifacts; retain only general peer models and declared public/task priors.
G. F plus compromise shared generator/codec/provenance root.
Run independent replicates and randomized intervention order where feasible.

## Phase 3 — Recovery arms
1. Backup restore (positive control).
2. External memory token / modular recomposition.
3. Best single surviving peer.
4. Peer federation with explicit typed messages.
5. Peer federation with latent bridge.
6. Hypernetwork-generated replacement.
7. Distillation from permitted surviving teachers.
8. Fresh retraining from permitted data.
9. Generalist fallback / prior-only baseline.
10. Environmental relearning with bounded interaction.

## Phase 4 — Outcomes
- Held-out functional capability and compositional generalization.
- Retention of unrelated capabilities and safety behavior.
- Leakage/extraction under paraphrase, stochastic decoding, fine-tuning, quantization and retrieval.
- Recovery time, compute, bandwidth, storage, energy and human intervention.
- Provenance completeness and confidence calibration.
- Joint failure under generator, codec, memory and trust-root compromise.

## Phase 5 — Falsification
Peer-assisted regeneration is not supported if peer-federation arms fail to exceed prior-only/generalist baselines, if gains disappear after removing hidden target-specific artifacts, or if external memory/teacher access explains the result. A result that only restores the original benchmark but not sealed compositional tasks is not capability regeneration.

## Decision gate
Do not begin large-scale implementation until Phase 0 and Phase 1 can be executed reproducibly and the deletion boundary is independently auditable.
