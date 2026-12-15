# Contradictions and Open Problems — Pass 59

## New contradictions / negative evidence
- Multi-agent evidence pooling can perform far below a single agent with complete information (HiddenBench).
- Consensus can converge on incomplete shared evidence while private decisive evidence remains unspoken.
- One persuasive adversary can shift peers and defeat majority aggregation in evaluated debate systems.
- Multi-round debate can drift away from the task.
- Robustness is conditional on communication graph and adversary assumptions; protocol-level Byzantine results do not imply unrestricted resilience.

## Open questions
1. What is the right unit of independence: model weights, training lineage, evidence source, retrieval corpus, tool observation, or provenance root?
2. Can a federation estimate which organ possesses unspoken relevant evidence before it is surfaced?
3. How should dissent be represented without turning every disagreement into a costly debate?
4. Can SAC-style local filtering be made robust to collusion and common-mode poison?
5. Does latent communication help private-fact elicitation, or does a typed structured evidence protocol suffice?
6. How does memory poisoning propagate across episodes, organ replacement and topology rewiring?
7. What is the cost of preserving dissent in context, latency and verifier workload?
8. Can a compromised Heart suppress evidence despite healthy peer-to-peer channels?

## Updated caution
Do not call a system Byzantine tolerant merely because it rejects one noisy answer. State the maximum faulty fraction, graph assumptions, identity assumptions, provenance trust, task scope and failure detector assumptions. Safety claims require both epistemic and operational fault injection.
