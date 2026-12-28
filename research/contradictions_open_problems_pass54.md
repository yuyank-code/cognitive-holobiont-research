# Contradictions and Open Problems — Pass 54

## Changed evidence
1. Pass 53 retained latent channels as a plausible optional transport. LatentCommBench (2026-12-02) now supplies a controlled negative result: no tested latent method beats single-model or text baselines on average in its two settings; payload and score trade-offs can be severe. Keep latent communication experimental, not presumed superior.
2. Pass 48/53 identified private-information pooling failures. HiddenBench's peer-reviewed ICML results provide a concrete severe gap (30.1% MAS versus 80.7% complete-information single agent).
3. Memory governance moves from broad principle to diagnostic decomposition: COLLABMEM isolates visibility, routing, provenance, authority, conflict resolution and retention.
4. Cryptographic integrity of latent payloads does not imply semantic trust.

## Open questions
- Do latent channels help after controlling for payload bytes, FLOPs, context, latency, and a text sidecar?
- Can receiver-specific bridge training make the receiver use genuinely new evidence rather than generic activation patterns?
- Which memory governance operations are deterministic, and which still depend on fallible model judgments?
- Can role-filtered memory preserve useful cross-organ discovery without unauthorized disclosure?
- How should a federation elicit minority/private evidence before convergence?
- Can revocation invalidate all derived memories, cached latent states and downstream summaries?
- Does a distributional hypernetwork provide useful model diversity without correlated blind spots?
- How does a cryptographically authentic but false or poisoned source affect collective memory?

## Negative-result log
- LatentCommBench: no average latent-method win over single-model or text baselines in tested settings; large payload penalty for its best learned interface.
- HiddenBench: distributed-information multi-agent reasoning substantially underperforms a complete-information single agent; scale and more rounds do not solve it.
- COLLABMEM: shared archives alone do not guarantee correct access, routing, provenance, authority or retention.
- KV-cache integrity preprint: visible text commitments do not expose all hidden-state tampering; cryptographic binding protects integrity, not truth.

## Falsification triggers
The latent-bridge thesis weakens if no latent method beats text / single-model baselines on a preregistered private-evidence task at matched end-to-end budgets, or if gains vanish under receiver-generated-message controls.
The collective-memory thesis weakens if governed memory fails to improve evidence discovery and correct role access over a shared archive without increasing leakage or stale-belief propagation.
