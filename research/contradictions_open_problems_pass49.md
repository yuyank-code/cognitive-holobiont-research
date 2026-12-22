# Contradictions and Open Problems — Pass 49

## Contradictions / negative findings
1. Functional stitching can succeed without meaningful representational or semantic similarity (Smith et al., ICML 2025).
2. A latent channel's information density does not guarantee task-relevant information transfer.
3. A compression method can improve speed and token use while producing only a small accuracy change (LatCom's reported +0.46 average accuracy).
4. Hybrid latent/text protocols challenge the idea that the full cognitive bloodstream should be hidden-state-only.
5. Collaboration can become net-negative as the single-agent baseline strengthens; communication quality cannot remove coordination cost.

## Open problems
- Establish whether transferred features are private to the sender and absent from the receiver.
- Distinguish a sender's contribution from extra context length, compute, cache, or stochastic perturbation.
- Validate interfaces under model upgrades, quantization, layer changes and heterogeneous modalities.
- Define a safe, auditable way to bind opaque latent payloads to typed claims and provenance.
- Determine whether latent channels increase prompt/activation injection, data-exfiltration or cross-organ contamination risk.
- Measure the task-specific collaboration threshold rather than importing the ~45% benchmark-specific rule.
- Compare learned pairwise adapters with a shared interlingua, typed message bus, retrieval and common representation training.

## Revised rule
Do not call a bridge “semantic” because it aligns activations or improves a downstream score. Reserve that claim for a validated causal transfer of task-relevant information, and reserve “Holobiont synergy” for gains beyond matched single-agent, best-of-K, ensemble and structured collaboration baselines.
