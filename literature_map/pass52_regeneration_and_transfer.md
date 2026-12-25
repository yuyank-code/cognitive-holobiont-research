# Literature Map — Pass 52: Regeneration, Transfer and Model Composition
**Date:** 2026-12-25

## Capability repair
- HyperRepair (arXiv:2610.41147): hypernetwork-generated repair side-net; shared pretrained-backbone lineage. Relevant to T1.
- Spectral Unforgetting and other prior repair work: preserve base/checkpoint lineage; not T3/T4.

## Teacher-mediated transfer
- On-Policy Distillation (arXiv:2612.13544v2): high recovery of teacher expertise on distilled domain, partial transfer to unseen domains in tested conditions. Relevant to T2.
- Distillation requires an informative teacher, data, or trace channel.

## Model composition
- On Emergent Capabilities and Model Merging (arXiv:2609.24504): emergent behaviors may persist, dilute, or fail to emerge under merging.
- Model Merging Scaling Laws (ICML 2026): diminishing returns with more merged experts.
- ProDistill (ICML 2025): domain-specific data matters; data-agnostic merging can fail arbitrarily badly in worst case.

## Robust collaboration during reconstruction
- SAC (EMNLP 2026): decentralized filter/refine under graph robustness conditions.
- Certified Agentic Integrity (CWI 2026): bounds malicious influence with mediated communication; direct unrestricted peer reachability blocks the stated certificate.

## Missing evidence
No located source in this pass demonstrates recovery of a deleted heterogeneous specialist using only surviving peers after all target-specific checkpoints, data, teachers, traces, memories and derived artifacts are removed. This is the key literature gap.
