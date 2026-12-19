# Contradictions and Open Problems — Pass 64

1. **Diversity versus competence:** diversity is not monotonic benefit. Ensemble theory and deep-ensemble pathology warn that deliberately increasing disagreement may reduce member accuracy and collective performance.
2. **Alignment versus independence:** successful latent alignment can make heterogeneous models interoperable while also creating a shared dependency on anchors, projection code, calibration data and evaluation.
3. **Distillation versus regeneration:** student imitation is neither exact weight recovery nor proof of recovered rare/OOD capability. Distillation itself can be optimization-limited and dataset-dependent.
4. **Hypernetwork promise versus scaling:** hypernetworks can provide conditional weight generation and soft sharing, but task dependence, initialization and scaling constraints remain.

Open questions:
- What constitutes operational independence of two latent bridges when anchor provenance is shared?
- Can a bridge be independently reconstructed from different anchor sources and separately governed evaluators?
- What is the minimum evidence required to claim a bridge transfers causal task information rather than generic features?
- How do we detect a poisoned anchor set without relying on the same compromised evaluator?
- What fault-domain diversity improves resilience without sacrificing specialist competence?
