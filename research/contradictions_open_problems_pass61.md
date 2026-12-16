# Pass 61 — Contradictions and Open Problems

## Contradictions / negative evidence
1. Functional stitchability can coexist with very different information content (Smith et al., ICML 2025).
2. Feature transfer is category-dependent; semantic, structural and functional features differ (Chen et al., NeurIPS 2025).
3. Stitching across large representation gaps is possible only with careful adaptation in the evaluated vision setting (Traft, UniReps 2026).
4. Conventional stitch training protocols can fail on heterogeneous foundation models (Mai et al., provisional preprint).
5. Task-level forgetting metrics can overstate deletion because behavior may be restored by minimal fine-tuning (Xu et al., ICML 2026).
6. Caches and repeated releases can preserve or leak information after deletion (Chourasia & Shah, ICML 2023).

## Open questions
- What minimum information must a bridge carry for a recipient to acquire a reusable procedure rather than a finite answer?
- Can a latent bridge transfer computation causally, or does it mostly supply a compressed answer/feature?
- How does capability transfer scale with donor-recipient architecture gap?
- What is the correct unit of deletion when information is distributed through adapters, caches, traces, task vectors and hypernetworks?
- Can peer-only regeneration outperform distillation from surviving organs under matched information and compute?
- How can a bridge be independently audited when latent payload semantics are opaque?
- Can bridge repair be accomplished without relying on the same compromised bridge generator/evaluator?
