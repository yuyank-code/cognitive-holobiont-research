# Contradictions and Open Problems — Pass 62

## Contradictions / negative evidence
1. A low target-task score after unlearning does not establish deletion; modest fine-tuning may restore behavior (Xu et al., ICML 2026).
2. External memory tokens can restore deliberately externalized knowledge (Li et al., ICLR 2026). This is modular storage/retrieval, not evidence of peer regeneration.
3. Deletion may fail after quantization, sampling, benign query changes, alternate references or retrieval paths (Kim et al., 2026 review).
4. Hypernetwork weight generation is established for selected regimes, but scaling to large target networks remains challenging (Chauhan et al., 2024 review).

## Unresolved
- Can all target-specific copies and indirect traces be enumerated in a distributed cognitive system?
- How do we independently audit that a surviving peer does not contain the target's privileged training data?
- What is a practical operational definition of "unique capability" when representations and behaviors are distributed?
- Can the Hypernetwork DNA be made fault-domain independent from the organs it regenerates?
- How should recovery be attributed when external memory, latent bridges and peers jointly contribute?
- Can modular memory be revoked without collateral loss or covert replicas?
- What is the minimum peer-held information needed for useful capability reconstruction?

## Required caution
The 2026 scoping review is a synthesis, not prospective validation of its proposed audit lifecycle. The ICLR 2026 externalization result is a specific framework, not a universal property of all multimodal models. Do not generalize beyond tested architectures and tasks.
