# Pass 63 — Contradictions and Open Problems
**Date:** 2026-12-18

## Contradictions / negative constraints
1. **Teacher transfer is not truth transfer.** TKRL directly treats teacher-originated gaps and biases as defects that must be probed and corrected.
2. **Output correctness is not capability correctness.** SEFE distinguishes superficial style/format forgetting from essential factual forgetting.
3. **Modular reuse is not regeneration.** CABLE and Recurrent-KIF reuse/fuse available adapters or model information; neither demonstrates recovery after all target-specific information is removed.
4. **More teachers are not necessarily more independent.** Shared lineage, tokenizer, data, objective, evaluator and prompt policy can create correlated errors.
5. **Generator availability is not sufficient evidence.** A compromised generator can efficiently reproduce a systematic defect across many organs.
6. **A verifier may share the failure domain.** Independence must be audited across data, implementation, policy, credentials and infrastructure.

## Open questions
- What is the minimum independent information needed to recover a target capability above a generalist baseline?
- Can the system estimate teacher lineage and correlated defect risk from behavior when provenance is incomplete?
- Can probe generation uncover teacher blind spots without leaking the held-out test distribution?
- How should recovery be evaluated when exact weight identity is irrelevant but safety behavior must remain invariant?
- Can a distributed hypernetwork avoid a single shared latent codec or trust-root dependency?
- What is the best verifier diversity measure: separate data, model, evaluator, formal oracle, execution sandbox, or a combination?
- How does recovery behave under sequential compromise, where an attacker poisons memory first and then generator training?
- What is the compute/latency threshold at which regeneration is worse than a safe generalist fallback?

## Revision to prior conclusion
Pass 62's Recovery Surface Ledger is necessary but not sufficient. Pass 63 adds Recovery-Root Independence: enumerate not only information-bearing artifacts but also the lineage and trust dependencies of the recovery mechanism and its validator.
