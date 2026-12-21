# Contradictions and Open Problems — Pass 48 (2026-12-21)

## Contradictions / negative findings
1. **Information pooling is not automatic.** HiddenBench reports severe underperformance when relevant facts are distributed privately, despite capable individual models.
2. **Group scaling can hurt.** More agents and deeper communication did not solve the HiddenBench failure and could worsen it.
3. **Agreement and correctness are distinct.** A group may converge on a wrong answer; it may also fail to converge at all. The consensus-game preprint highlights liveness loss.
4. **Byzantine filtering is conditional.** SAC offers a promising decentralized method but does not prove semantic truth, detect all common-mode corruption, or eliminate the need for independent evidence.
5. **Protocol-level resilience has measurable trade-offs.** ProtocolBench shows that success, latency, byte overhead and failure recovery move with protocol choice.
6. **Fault recovery is not equivalent to correctness.** MAS-FIRE's closed-loop improvements are bounded to its tested architectures and injected faults; venue metadata requires verification.

## Open questions
- Can organs reliably announce what they know without leaking sensitive evidence or being manipulated into false inventories?
- How should the system detect a relevant fact that no organ knows it has?
- Can evidence ownership and source lineage be cryptographically/structurally bound to claims without making the provenance service a single point of failure?
- How should an evidence ledger handle two truthful but incompatible observations with different temporal scopes?
- What graph and adversary assumptions are realistic when organs share base models, data, prompts, tools, evaluators or a hypernetwork?
- Can an LLM locally judge message reliability when the judge shares the same blind spots as the sender?
- What is the safe response when no quorum exists: abstain, ask for more evidence, switch protocol, or degrade capability?
- Does structured elicitation retain its benefit when private evidence is multimodal or encoded in latent payloads?
- Can a protocol router learn to optimize utility without exploiting the benchmark or hiding failed attempts in retries?

## Revised architecture rule
Never treat a silent organ as an organ with no relevant evidence. Require an explicit evidence inventory state (present / absent / inaccessible / not checked), followed by targeted elicitation and provenance validation. Keep semantic aggregation separate from deterministic commit and service liveness.
