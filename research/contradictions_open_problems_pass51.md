# Pass 51 — contradictions, negative results and open problems

## Corrections to prior architecture assumptions
1. Pass 50's “typed provenance envelope + latent payload” is necessary but insufficient. The envelope itself may reveal routing, topology, timing and task relationships.
2. ICLC's reported leakage metric reduction is not differential privacy. Do not describe it as a formal bound or guarantee.
3. Encryption in transit does not prevent an authorized receiver from extracting information or using it outside the declared purpose.
4. Message authentication does not certify semantic truth or benign behavior.
5. Revocation can block future retrieval and controlled derivatives; it cannot reliably erase information already observed, copied or learned by an unconstrained recipient.
6. Output safety does not imply internal-channel privacy. AgentLeak reports substantially higher inter-agent leakage than final-output leakage in its tested coordinator-worker configurations.
7. A topology that is not explicitly disclosed may still be inferred from black-box behavior; CIA demonstrates this in its evaluated systems.
8. Latent payloads can carry persistent attack-associated effects; text-only inspection cannot fully inspect a hidden-state handoff.

## Negative / cautionary evidence
- AgentLeak's 68.8% C2 and 68.9% OR-aggregated exposure are benchmark-specific trace rates, not universal risk probabilities.
- CIA's AUC results are specific to tested optimized topologies and its query setting.
- Out of Sight, Not Out of Mind is accepted to EMNLP 2026 but the accessible full-text evidence is an arXiv preprint; transfer to arbitrary bridges is unknown.
- AgentCIScope's leakage rates depend on attributes, applications and policies; its repeated-task result is not a universal monotonic law.
- ICLC's empirical metric is not an information-theoretic privacy guarantee.

## Open questions
1. What information is inferable from edge existence, timing, fan-out, retries and topology changes alone?
2. Can privacy budgets compose across latent messages, summaries, memory writes and downstream actions?
3. How should a receiver prove that a payload contains only the authorized sufficient statistic?
4. Can latent poisoning be detected without a reliable decoder or trusted semantic verifier?
5. What does revocation mean after an organ has already incorporated information into weights, cache or private notes?
6. How do shared adapters and common codecs create correlated privacy or integrity failures?
7. Can an organ be honest-but-curious, compromised, or merely over-permissive, and can the controls distinguish these cases?
8. Does topology randomization reduce inference without damaging reliability and auditability?
9. What privacy/utility trade-off remains when the receiver is itself an authorized specialist but not authorized for all source attributes?
10. Does a federation increase total exposure relative to a single model once every internal channel is counted on the same denominator?