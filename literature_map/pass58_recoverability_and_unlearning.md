# Literature Map — Pass 58: Recoverability, Unlearning and Hypernetworks

## Cluster A — Deletion and reversibility
- Xu et al., ICML 2026: output-level forgetting can be reversible; representation probes and data-source-dependent relearning matter.
- Gao et al., AISTATS 2026: hidden features can retain discriminative information despite low forget accuracy.
- Lee et al., NeurIPS 2025: distillation may move behavior without removing latent capability.

## Cluster B — Task-conditioned generation
- Adhikari et al., *Machine Learning* 2026 (UnCLe): hypernetwork-generated task parameters and task-level unlearning in sequential vision.
- Supports controllable task-specific generation, not regeneration of an independently trained missing organ.

## Cluster C — Parameter identifiability
- Martinelli et al., ICML 2024: weights can be identified up to symmetries for studied model classes through input-output probing.
- Theoretical/practical scope is bounded; large-transformer black-box extraction remains a separate problem.

## Synthesis
The literature supports a nuanced position: capabilities can sometimes be inferred or transferred from surviving representations, but visible forgetting does not prove deletion and task-conditioned generation does not prove peer regeneration. A credible Holobiont result must identify exactly which information survived and show peer marginal contribution over a union-evidence single learner.