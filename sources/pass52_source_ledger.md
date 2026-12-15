# Pass 52 — source ledger

## Peer-reviewed
1. Salman et al. (2025), “Knowledge distillation in federated learning: a comprehensive survey,” *Discover Computing*, published 9 July 2025. https://link.springer.com/article/10.1007/s10791-025-09657-4. Open-access survey of heterogeneous federated distillation, proxy-data dependence, privacy and communication limitations.
2. Du et al. (2025), “FedFree: Breaking Knowledge-sharing Barriers through Layer-wise Alignment in Heterogeneous Federated Learning,” NeurIPS 2025 main conference. https://papers.nips.cc/paper_files/paper/2025/hash/7644353d580a9e027e0069d6480d971b-Abstract-Conference.html. Data-free, model-heterogeneous knowledge transfer using Gaussian pseudo-data and layer-wise alignment.
3. “FedAK: a semi-supervised one-shot framework for heterogeneous federated learning via feature-level attention-based knowledge distillation,” *Scientific Reports* (2026). https://www.nature.com/articles/s41598-026-52408-8. Feature-level attention and one-shot heterogeneous FL; identifies continuing heterogeneity and privacy challenges.
4. Ma et al. (2026), “ReTrace: Reinforcement Learning-Guided Reconstruction Attacks on Machine Unlearning,” ICLR 2026. https://proceedings.iclr.cc/paper_files/paper/2026/hash/390add18bf52537f1cff222285e426bd-Abstract-Conference.html. Residual-trace reconstruction attack; relevant to deletion assurance, not clean-erasure regeneration.
5. “Improving Generalization and Personalization in Model-Heterogeneous Federated Learning” (FedTED), *IEEE Transactions on Neural Networks and Learning Systems*, 36(1), 2025. https://doi.org/10.1109/TNNLS.2024.3405190.

## Evidence-quality notes
- The survey is secondary evidence; primary studies should be retrieved before using any individual reported improvement as a headline claim.
- FedFree results are bounded to its stated vision datasets and protocol.
- FedAK is a 2026 peer-reviewed journal paper, but this pass uses the accessible article summary/context; detailed numerical claims should be extracted from the full text before formal synthesis.
- ReTrace demonstrates attack recovery from residual unlearning signals, not recovery after all distinguishing information has been eliminated.
- None of these sources demonstrates autonomous regeneration of a heterogeneous AI organ after strict removal of all capability-bearing information.
