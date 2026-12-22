# Claim–Evidence Matrix Addendum — Pass 49 (2026-12-22)

| Claim | New evidence | Status | Boundary / decisive test |
|---|---|---|---|
| Hidden-state payloads can support cross-agent collaboration | Interlat, ACL 2026 | Bounded support | Replicate across unrelated families, tasks and private-evidence settings |
| Latent compression can reduce receiver burden | LatCom, EMNLP 2026: 2.46× speed, 70.3% token reduction, +0.46 average accuracy in reported Qwen-4B tests | Bounded support, efficiency-led | Report end-to-end wall-clock, bytes, memory and accuracy with matched hardware |
| Hybrid latent/text communication is viable | HyLaT, EMNLP 2026 | Bounded peer-reviewed support | Compare against typed structured messages and all-latent under same training/inference budget |
| Successful model stitching proves shared meaning | Smith et al., ICML 2025 show stitching can succeed across very different information/task sources | Rejected | Require information-specific causal interventions, not only downstream accuracy |
| Latent communication is inherently superior to text | No general evidence; hybrid work and task dependence argue against universal claim | Unsupported | Per-task channel ablation with identical compute and verifier budget |
| Collaboration always adds value if communication improves | 2026 Nature Machine Intelligence study across 260 configurations finds gains depend on single-agent capability and coordination cost | Contradicted as a universal rule | Task-conditioned router must beat a strong single agent and best-of-K |
| Holobiont has a universal shared latent language | No evidence | Speculative | Cross-family, cross-modality, checkpoint-shifted interoperability test |

