# Source Ledger — Pass 43

## New sources

### PANDA: A Decentralized Architecture with Flexible Orchestration for Scalable, Fault-Tolerant Multi-Agent Systems
- Authors: Matthew D. Laws, Cristina Nita-Rotaru.
- Date/status: arXiv preprint, 29 September 2026; not peer-reviewed in this pass.
- URL: https://arxiv.org/abs/2609.38482
- Use: decentralized local registries, GossipSub collective communication, team TCP, star/chain/mesh orchestration, redundant capability pools, swap/replanning, web-of-trust governance, TLA+ model checking.
- Important details: task benchmark uses 10 GPT-5.4-mini workers, 200 HotPotQA tasks, concurrency five; crash tests guarantee at least one crash per task; completion reaches 100% in the tested PANDA configurations but F1 remains below 100. Governance uses 1,000 agents with join/churn simulation; >99% trusted precision means alive-peer precision, not semantic trustworthiness.
- Limitations: one QA benchmark; not independently trained heterogeneous organs; crash/misconfiguration tests do not establish Byzantine or split-brain safety; TLA+ verifies modeled protocol properties under fairness assumptions, not LLM correctness.

### Attacks and Defenses in Decentralized Multi-Agent Systems with Hop-by-Hop Task Decomposition and Delegation
- Authors: Matthew D. Laws, Maria Lazou, Alina Oprea, Cristina Nita-Rotaru.
- Date/status: arXiv preprint, 18 November 2026; not peer-reviewed in this pass.
- URL: https://arxiv.org/abs/2611.25056
- Use: integrity, availability, confidentiality attacks against hop-by-hop delegation; signed hash-linked verified execution traces; semantic auditor and blame attribution.
- Reported maxima: selected attacks reach up to 100% attack success when the malicious agent is visited, up to 7.7× tokens, 3.2× runtime, and 94% leakage of relevant prior tasks.
- Defense: average attribution recall 98%, precision 83%; crypto overhead about 1 ms in the reported benchmark; auditor uses GPT-6.1-sol.
- Limitations: AgentNet-style evaluation, not direct PANDA implementation; non-colluding attackers; no identity forgery or connection tampering; assumes honest users, reliable delivery between honest agents, bounded clock/delivery uncertainty, and trusted auditor. Signed content can still be false.

### Can AI Agents Agree?
- Authors: Frédéric Berdoz, Leonardo Rugli, Roger Wattenhofer.
- Date/status: arXiv preprint, v2 dated 12 March 2026.
- URL: https://arxiv.org/abs/2603.01213
- Use: controlled LLM-agent scalar consensus game.
- Reported: 41.6% valid consensus in benign settings; Qwen3-14B outperforms Qwen3-8B; valid consensus falls from 46.6% at N=4 to 33.3% at N=16; failures are mostly liveness/timeouts.
- Limitations: one model family, scalar no-stake task, synchronous all-to-all network, one restricted Byzantine strategy, 25 runs per configuration.

### Position: Multi-Agent Systems Should Prioritize Concurrency Control
- Authors: Xin Yang, Letian Li, Zimo Ji, Terry Jingchen Zhang, Wenyuan Jiang.
- Date/status: peer-reviewed ICML 2026 position paper, PMLR 306.
- URL: https://proceedings.mlr.press/v306/yang26dy.html
- Use: stale reads, lost updates, isolation and conflict detection in shared multi-agent state.
- Limitation: position paper; architectural argument, not a Holobiont-scale end-to-end benchmark.

## Foundational distributed-systems sources

### Impossibility of Distributed Consensus with One Faulty Process (FLP)
- Authors: Michael J. Fischer, Nancy A. Lynch, Michael S. Paterson.
- Venue: Journal of the ACM 32(2), 1985.
- DOI: https://doi.org/10.1145/3149.214121
- Use: deterministic consensus termination cannot be guaranteed in a fully asynchronous message-passing system with one crash fault.

### Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services
- Authors: Seth Gilbert, Nancy Lynch.
- Venue: ACM SIGACT News 33(2), 2002.
- DOI: https://doi.org/10.1145/564585.564601
- Use: formal CAP result for replicated read/write objects under message-loss partitions.

### In Search of an Understandable Consensus Algorithm (Raft)
- Authors: Diego Ongaro, John Ousterhout.
- Venue: USENIX ATC 2014.
- URL: https://www.usenix.org/conference/atc14/technical-sessions/presentation/ongaro
- Use: terms, leader election, replicated log, safety, and overlapping-majority membership changes; crash-fault baseline, not Byzantine consensus.

## Related prior evidence
- Robust Multi-Agent LLMs under Byzantine Faults, EMNLP 2026: https://aclanthology.org/2026.emnlp-main.1960/
- Position and evidence for concurrency control in MAS are integrated with the Pass 35 shared-memory research, but the ICML 2026 paper is directly relevant here.
- The originating source remains The_Cognitive_Holobiont_Treatise.pdf in the user's Library; it is a hypothesis/specification source, not scientific evidence.
