# Pass 51 — living literature map: internal-channel security

## Latent communication privacy
- ICLC, EMNLP 2026: receiver-conditioned bottleneck, adversarial message/transcript regularization and topology-aware gates; empirical leakage reduction, no blanket formal privacy guarantee.
- AgentLeak, 2026: multi-channel benchmark; internal inter-agent and shared-memory paths expose leakage missed by output-only auditing.
- AgentCIScope, October 2026 preprint: contextual integrity varies by attribute, source, destination and repeated task execution.

## Topology and metadata inference
- CIA, ACL 2026: black-box queries infer communication topology in tested MAS; topology and role relationships are themselves sensitive metadata.
- Open question: timing, fan-out, retry patterns, failure modes and membership changes may reveal graph structure even when payloads are encrypted.

## Latent integrity and attack persistence
- Out of Sight, Not Out of Mind, accepted EMNLP 2026: latent interventions can reactivate attack-associated effects in clean execution; KV handoffs are a notable risk surface.
- Pass 39/50 latent-alignment work remains relevant for compatibility and causal-transfer controls, but is not repeated as new evidence here.

## Governance and formal boundaries
- Authentication ≠ semantic truth.
- Encryption ≠ authorized use by a legitimate receiver.
- Learned information bottleneck ≠ differential privacy.
- Revocation of controlled copies ≠ erasure from a recipient's acquired knowledge.
- Per-message leakage ≠ transcript-level leakage.

## Priority gap
No reviewed source establishes end-to-end privacy, integrity and revocation for a persistent federation of independently trained multimodal specialist organs with latent bridges and distributed memory. The next work should measure this gap rather than infer safety from isolated communication benchmarks.