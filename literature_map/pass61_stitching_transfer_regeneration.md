# Literature Map — Pass 61

## Representation alignment and stitching
- Smith et al. (ICML 2025): counterexamples to interpreting stitchability as informational similarity.
- Chen et al. (NeurIPS 2025): selected linear feature/probe/SAE transfer across language models.
- Traft (UniReps/PMLR 2026): engineering techniques for stitching across large representational gaps in vision models.
- Mai et al. (provisional OpenReview manuscript): foundation-model stitch results depend strongly on protocol and depth.

## Capability deletion and recoverability
- Xu et al. (ICML 2026): apparent unlearning may be reversible; representation-level analysis exposes hidden retained information.
- Chourasia & Shah (ICML 2023): deletion guarantees must account for record dependencies and cached intermediate computations.
- Pass 40 remains the baseline taxonomy for local repair, hypernetwork repair, procedural adapters, merging, teacher-based distillation and the still-open peer-regeneration claim.

## Research gap
No source in this pass demonstrates full capability regeneration from heterogeneous peers after removing target-specific checkpoints, data, teacher access, traces and memory. This is the highest-value unresolved empirical question.
