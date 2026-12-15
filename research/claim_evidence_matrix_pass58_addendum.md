# Claim–Evidence Matrix — Pass 58

| Claim | Evidence | Status | Boundary / decisive test |
|---|---|---|---|
| Output-level forgetting proves information deletion | ICML 2026 Xu et al.; AISTATS 2026 Gao et al. show reversibility/hidden-feature recovery in tested methods | Contradicted as a general inference | Representation probes, relearning, alternate prompts and adversarial elicitation |
| Hypernetworks can generate task-conditioned parameters | UnCLe, *Machine Learning* 2026 | Supported in bounded sequential-vision task setting | Test independent heterogeneous organs, rare capability transfer and common-mode compromise |
| Distillation transfers desired behavior while removing latent capability | NeurIPS 2025 UNDO | Conditional; behavior and capability differ | Probe hidden capability and post-distillation recovery |
| Neural weights can sometimes be identified from I/O behavior | Expand-and-Cluster, ICML 2024 | Supported for studied architectures/activations | Extend to transformers, finite queries, stochasticity and symmetry classes |
| Peers can regenerate a deleted specialist after unique information is removed | No direct evidence in this pass | Unproven | Strict artifact deletion plus peer-only recovery against union-evidence single learner |
| Parameter equality is required for functional recovery | Functionally equivalent networks can differ by symmetries; E&C identifies modulo transformations | Rejected | Score parameters only after symmetry-aware alignment |
| High aggregate accuracy establishes specialist recovery | Not supported; unlearning work shows task metrics can hide residual or missing representations | Rejected | Rare/OOD/adversarial/calibration/safety slices and residual-recovery attacks |
| A shared hypernetwork is a fault-independent repair mechanism | No evidence; shared generator is itself a common dependency | Open/high risk | Compromise generator, embeddings, data and codec independently and jointly |

## Interpretation discipline
Label every recovery result by source of information: backup, retained base, data, teacher, peer, shared generator, memory, public prior or new interaction. “Data-free” is not “information-free.”