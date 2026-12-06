

## Latest research update — Pass 51 (2026-12-06)

Pass 51 investigates communication security beyond visible text: latent payload extraction, black-box topology inference, latent-state attack persistence, and cumulative contextual disclosure. New evidence includes AgentLeak (internal-channel benchmark), CIA (ACL 2026 topology inference), Out of Sight, Not Out of Mind (accepted EMNLP 2026 latent attack study), and AgentCIScope (October 2026 preprint). The key correction is that a communication edge exposes more than its message: topology, timing, fan-out, caches, shared memory and multi-round transcript composition are also privacy/security surfaces. ICLC's empirical leakage reduction is not a differential-privacy guarantee. The proposed Communication Security Envelope adds deterministic purpose/scope checks, minimum-sufficient disclosure, authenticated transport, topology-aware controls, cumulative transcript budgets, receiver isolation, lineage-aware revocation and independent channel auditing. Already-observed information cannot be assumed recallable. See the Pass 51 report and experiment backlog.

Pass 51 artifacts:
- research/automation_pass51_2026-12-06.md
- research/claim_evidence_matrix_pass51_addendum.md
- research/contradictions_open_problems_pass51.md
- mathematics/pass51_compositional_information_flow.md
- experiments/pass51_communication_security_backlog.md
- falsification/pass51_communication_privacy_and_integrity.md
- sources/pass51_source_ledger.md
- literature_map/pass51_internal_channel_security.md
- architecture/pass51_communication_security_envelope.md
