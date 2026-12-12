# Contradictions and Open Problems — Pass 57

## New contradictions
1. **More agents do not guarantee adversarial robustness.** A persuasive Byzantine participant can steer debate even when other agents are honest.
2. **Syntactic validity does not guarantee message completeness.** Partial-content faults may leave processable messages and silent downstream errors.
3. **More network paths do not necessarily mean independent evidence.** Paths may share source, credentials, codec, memory or upstream sensor.
4. **Decentralized filtering is not truth verification.** SAC's graph conditions and benchmark assumptions bound its guarantees.
5. **Topology and model diversity recover different failures.** Changing the model alone may not repair a missing or corrupted evidence path.

## Open questions
- What exact graph assumptions underlie SAC's (F+1)-robustness, and how do they map to heterogeneous model endpoints?
- Can an agent reliably detect its own evidence gaps or a peer's strategic withholding?
- How should evidence lineage be represented across latent messages where payload semantics are opaque?
- Can content digests and typed envelopes detect semantic truncation or substitution rather than byte-level corruption alone?
- What constitutes an independent source when organs share training data, retrieval indexes, sensors or hypernetwork parameters?
- How does the system detect a compromised verifier or identity provider?
- Does adaptive topology route around failures or simply route around dissent?
- Can local filtering preserve a correct minority view without allowing one honest but mistaken organ to dominate?
- How do adversaries poison long-term memory through individually plausible messages?
- What is the safe degraded mode when no independent evidence path survives?

## Negative-result requirements
Record false acceptance of persuasive falsehoods, false rejection of valid minority evidence, silent partial-message propagation, false independence claims, topology reroutes that amplify a common source, and verifier compromise. Report abstention and task-utility loss alongside attack suppression.
