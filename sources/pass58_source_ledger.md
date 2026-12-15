# Source Ledger — Pass 58

## Peer-reviewed
1. Xu, X. et al. (2026). “Unlearning Isn’t Deletion: Investigating Reversibility of Machine Unlearning in LLMs.” ICML 2026, PMLR 306. https://proceedings.mlr.press/v306/xu26cd.html
   - Representation-level analysis; reversible forgetting; recovery depends on data source.
2. Gao, Y. et al. (2026). “An Illusion of Unlearning? Assessing Machine Unlearning Through Internal Representations.” AISTATS 2026, PMLR 300. https://proceedings.mlr.press/v300/gao26e.html
   - Hidden-feature recoverability and feature-classifier misalignment.
3. Lee, B. W. et al. (2025). “Distillation Robustifies Unlearning.” NeurIPS 2025. https://papers.nips.cc/paper_files/paper/2025/hash/800981b7bff06c3feb88c65cc712ba2b-Abstract-Conference.html
   - Distillation can transfer behavior while latent capabilities remain.
4. Martinelli, F. et al. (2024). “Expand-and-Cluster: Parameter Recovery of Neural Networks.” ICML 2024, PMLR 235. https://proceedings.mlr.press/v235/martinelli24a.html
   - Parameter identifiability for studied network classes, up to symmetries.

## Journal article
5. Adhikari, S., Kumaravelu, V. & Srijith, P. K. (2026). “A Hypernetwork Framework for Data-Free Unlearning and Continual Learning.” Machine Learning 115, 219. https://link.springer.com/article/10.1007/s10994-026-07125-8
   - Task-conditioned hypernetwork parameter generation and task-level unlearning on sequential vision benchmarks.

## Evidence quality notes
- ICML/AISTATS/NeurIPS entries are peer-reviewed conference proceedings.
- Springer article is a journal publication; accessible publisher abstract describes sequential vision experiments, while full text is subscription-gated.
- Parameter-recovery results are architecture-specific; do not extrapolate to large heterogeneous transformers without experiments.
- None of these sources directly demonstrates Holobiont peer regeneration after strict deletion.