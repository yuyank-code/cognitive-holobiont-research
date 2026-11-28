# Contradictions, Negative Results, and Open Problems — Pass 43

## New contradictions and corrections

1. **Replaceable Speaker versus no split-brain protocol.** The Treatise says the parliament elects a new Speaker when the old one fails. It does not specify epochs, quorum intersection, durable committed state, or fencing. Election alone permits competing leaders under a partition.
2. **Centrality versus safety.** Betweenness centrality is a graph statistic, not a distributed consensus protocol. Partitions can yield different local rankings; a high-centrality node may be stale, malicious, or overloaded.
3. **Semantic consensus versus protocol consensus.** LLMs may compare hypotheses, but the new scalar-consensus preprint reports weak liveness even in a benign setting. Critical state transitions need explicit protocol semantics.
4. **PANDA's completion result versus correctness.** PANDA reports 100% task completion in its injected-crash HotPotQA setup, while F1 remains below 100. Completion and correctness must not be merged into one reliability metric.
5. **PANDA's trust precision versus honesty.** Its >99% trusted precision is the fraction of trusted peers that are alive. It is not a measure of competence, truthfulness, or benign behavior.
6. **Cryptographic provenance versus semantic truth.** A valid signature proves which key signed a message; a hash chain detects tampering. Neither proves that the signed claim is true.
7. **Decentralization versus complete absence of critical roles.** PANDA removes a global registry/authority but still has task entrypoints and supports star orchestrators; its web-of-trust can use genesis anchors. Decentralization is a spectrum with explicit bootstrap assumptions.
8. **Local safety gateway versus stale state.** A local gateway cannot enforce a revocation it has not received. During a partition, critical side effects must require a current quorum-backed epoch or be blocked.
9. **Availability versus strong consistency.** CAP's impossibility result applies to a replicated read/write object during message-loss partitions under its formal definitions. The system must specify which data can be provisional/eventual and which commits must stop.

## Limitations of the new evidence

### PANDA (arXiv:2609.38482)
- Preprint, not peer-reviewed in this pass.
- Task benchmark uses 10 GPT-5.4-mini workers, not independently trained heterogeneous organs.
- Main task evaluation is HotPotQA with 200 tasks and concurrency five.
- Crash injection guarantees at least one crash per task; it does not establish arbitrary multi-region partition safety.
- Orchestration fault is a misconfigured agent returning unrelated search results; it is not an adaptive Byzantine attacker.
- Governance measures liveness of trusted peers, not their semantic honesty.
- TLA+ verification covers specified protocol properties under fairness assumptions, not LLM correctness.

### Attacks and Defenses in Decentralized MAS (arXiv:2611.25056)
- Preprint, not peer-reviewed in this pass.
- Evaluates an AgentNet-style hop-by-hop system; the threat model applies to the architecture class but is not a direct evaluation of PANDA's implementation.
- Malicious agents do not collude, cannot forge identities or alter connections, and cannot attack physical infrastructure or the user.
- Assumes honest users, reliable delivery between honest agents, bounded clock/delivery uncertainty, and a trusted auditor.
- Defense evaluation uses 20 tasks × 5 trials; the auditor is GPT-6.1-sol.
- Average attribution recall is 98%, but precision is 83%; link-blame cases can be only 50% precise.
- Cryptographic trace integrity does not prove semantic truth.

### Can AI Agents Agree? (arXiv:2603.01213)
- Preprint; one model family (Qwen3-8B/14B), scalar no-stake consensus game, synchronous all-to-all simulation.
- One restricted Byzantine strategy; no equivocation or message suppression.
- 25 runs per configuration.
- It tests prompted LLM behavior, not a formal distributed consensus protocol.

## Open questions

1. What is the smallest replicated control plane that preserves safety without creating a new bottleneck?
2. Which Holobiont state must be linearizable, and which can be eventually consistent?
3. Can a task-local coordinator be replaced without losing in-flight work or replaying external effects?
4. How should minority partitions expose provisional results without making them look authoritative?
5. What is the appropriate Byzantine threat model for independently administered organs?
6. How are genesis trust anchors rotated, revoked, or recovered if compromised?
7. Can a semantic auditor be made independently verifiable, or must it remain a fallible external service?
8. How do memory revocations propagate across offline organs and summaries?
9. What does “identity continuity” mean operationally beyond preserving logs, capabilities, and memory versions?
10. Does a replicated control plane improve the Holobiont over a simpler single coordinator plus durable event log and peer failover?

## Revised conclusion

A replaceable Speaker is feasible only when the authority and committed state it represents are themselves recoverable and protected against stale leaders. The Treatise's parliamentary metaphor remains useful for semantic deliberation, but it must not substitute for a formal control protocol.
