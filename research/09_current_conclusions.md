

## Pass 51 update — 2026-12-06: compositional communication security

1. Internal federation channels must be audited, not only final outputs. AgentLeak reports 68.8% inter-agent-message leakage and 68.9% OR-aggregated exposure across selected channels in its benchmark; these are benchmark-specific rates, not universal deployment probabilities.
2. Communication topology is itself sensitive. CIA (ACL 2026) reports average AUC 0.87 and peak 0.99 for black-box topology inference in tested optimized MAS. Do not assume encrypted/opaque payloads hide graph structure, roles, fan-out or dependencies.
3. Latent channels can carry attack-associated effects beyond visible text. Out of Sight, Not Out of Mind (accepted EMNLP 2026) reports persistent effects from latent interventions, especially inter-agent KV-cache handoffs.
4. Contextual privacy is cumulative and task-dependent. AgentCIScope reports 12 agents across 936 tasks and increased leakage when tasks are repeated; the result motivates multi-round and cross-task tests, not a universal leakage estimate.
5. ICLC (EMNLP 2026) reduces an empirical leakage metric from 0.747 to 0.398 in its tested settings. This is not differential privacy and does not prove zero reconstruction or leakage.
6. Separate identity, integrity, confidentiality, authorization, semantic validity and safety. Signatures authenticate origin/integrity; encryption protects transport; neither guarantees the receiver is authorized or that the content is true/benign.
7. Revocation must cover controlled stores, caches, summaries and derived records by lineage/version. It cannot be represented as erasure of information already observed or learned by an unconstrained receiver.
8. Extend the Selective Auditable Latent Fabric with a Communication Security Envelope: deterministic purpose/scope checks, minimum-sufficient disclosure, authenticated transport, topology-aware controls, cumulative transcript budgets, receiver isolation, lineage-aware revocation and independent audit instrumentation.
9. Evaluate per-channel leakage and end-to-end any-channel exposure separately. Declare attacker knowledge, query budget, prior, sensitive attributes and aggregation denominator. Do not compare unlike leakage estimands.
10. The next decisive experiment combines latent receiver-utility/causal tests with black-box topology inference, multi-round privacy attacks, latent intervention replay, cache/memory revocation and model-upgrade tests across independent model families.
11. No current evidence establishes end-to-end privacy, secure universal latent communication, perfect revocation, or a Holobiont-specific privacy advantage.
