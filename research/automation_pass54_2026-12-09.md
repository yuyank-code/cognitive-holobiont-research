# Research Pass 54 — Byzantine-resistant cognition and protocol-level resilience
**Date:** 2026-12-09

## Question
Can the Holobiont's organs resist faulty or malicious peers without relying on majority vote, self-reported confidence, or one trusted coordinator? This investigates the immune system and connective tissue together: an organ can be honest yet mistaken, malicious, compromised through received messages, or locally correct but unable to validate a peer.

## New evidence

### 1. Robust Multi-Agent LLMs under Byzantine Faults — EMNLP 2026, peer-reviewed
Lee et al. introduce Self-Anchored Consensus (SAC), a decentralized filter-and-refine protocol. Each receiver scores peer responses itself rather than trusting sender-reported confidence, filters up to F low-scoring neighbors, and iteratively refines its own answer. The paper gives (F+1)-robustness conditions for the communication graph under an F-local Byzantine model.
- ACL Anthology: https://aclanthology.org/2026.emnlp-main.1960/
- PDF: https://aclanthology.org/2026.emnlp-main.1960.pdf
- DOI: https://doi.org/10.18653/2026.emnlp-main.1960

The empirical comparison is meaningful: on MATH-500, with seven agents (four stronger honest, two weaker faulty, one adversarial) and F=3, SAC improves final agent accuracy from roughly 56% to 62% across tested topologies, while the confidence-weighted baseline degrades. On five commonsense benchmarks it limits degradation and improves several settings. On AIME 2025 it largely preserves strong-agent accuracy where the comparator collapses.

**Critical limitations stated by the authors:** networks are only n=7 or n=9; one adversarial behavior is tested (weak-model replay with falsified confidence); evaluation is single-turn; tool use, dynamic networks and long-horizon tasks are out of scope. The scoring function is itself an LLM judgment: an overconfident faulty agent can reject correct peers and remain trapped. Robustness also costs denser graphs, extra model calls and more tokens. The authors explicitly do not establish a universal truth oracle.

### 2. ProtocolBench — ICML 2026, peer-reviewed
Du et al. compare multi-agent communication protocols on task success, latency, byte/message overhead and failure robustness. Protocol choice changes streaming-queue completion time by up to 36.5%; ProtocolRouter reduces Fail-Storm recovery time by up to 18.1% against the best single-protocol baseline in the tested setting.
- https://proceedings.mlr.press/v306/du26l.html

This adds an important design variable: protocol selection should be task- and failure-regime-conditioned. One protocol need not serve latent exchange, durable memory commits, tool effects, and peer review equally well.

### 3. MAS-FIRE — 2026 preprint
Jia et al. define 15 intra-agent and inter-agent fault types and inject them by prompt modification, response rewriting and message-routing manipulation. Their three-architecture study reports that closed-loop iterative designs neutralize over 40% of faults that collapse linear workflows. Stronger base models do not uniformly improve robustness.
- https://arxiv.org/abs/2602.19843

Treat as preprint evidence; its benchmark taxonomy is useful, but its reported percentages are architecture/task-specific.

### 4. Agent Error Simulator — IEEE eScience 2026, peer-reviewed
Bateman et al. inject format, logic and tool-call faults into planner-worker-aggregator workflows. Across four models and 194 jobs, aggregator-level logic injection caused catastrophic failure in the tested hierarchical workflow.
- https://ieeexplore.ieee.org/abstract/document/11761382
- https://grc.iit.edu/gnosis/publications/bateman-2026-agent-error-simulator-3c7d/

This confirms that protecting workers while trusting Heart/aggregator is an incomplete immune design.

### 5. Endogenous Byzantine faults — ICLR 2027 submission, not peer-reviewed
A newly surfaced submission models fault contagion: an initially honest organ may become compromised by reading malicious protocol content. Its proposed quantities include per-hop infection, payload replication and replica correlation.
- https://openreview.net/

This is a useful threat-model hypothesis only; the submission is under review and its quantitative claims are not treated as established.

## Revised architecture: Byzantine-Aware Evidence Protocol (BAEP)
Separate two planes:
- **Epistemic plane:** organs propose, critique, score evidence, retain dissent, abstain and refine task claims.
- **Authority plane:** deterministic mechanisms commit membership, permissions, revocations, budgets and external effects. LLM consensus cannot commit these.

BAEP uses receiver-side checks, typed evidence/provenance, bounded message influence, topology-aware redundancy, independent verifiers, quarantine with appeal/recovery, and explicit uncertainty. It must distinguish accidental error, adversarial behavior, compromised execution, out-of-distribution expertise and legitimate minority evidence. Disagreement alone is never a quarantine trigger.

Protocol selection is per interaction class: structured authenticated RPC for control and action contracts; event log for durable state; selective latent/text channels for cognition; independent verifiers for claims; and quorum/consensus protocols only for deterministic authoritative state.

## Mathematical framing
Let H be honest organs, B Byzantine/faulty organs, G=(V,E) the communication graph, and F the declared local fault bound. A graph robustness condition can limit the ability of B to isolate an honest subset under the paper's assumptions. It does **not** prove semantic truth. Add:
- p_infect: probability an honest receiver adopts a harmful unsupported claim after exposure;
- p_reject: probability a valid minority claim is discarded;
- p_detect: probability a compromised organ is detected before an unsafe action;
- C_protocol: total model, communication, verification and control cost.

The practical objective is not agreement alone. Minimize unsafe accepted claims and missed valid evidence subject to bounded cost, while preserving independent abstention when evidence is insufficient.

## Decisive experiment
Use 4–9 heterogeneous organs over static, sparse robust, complete and adaptive graphs. Inject: falsified confidence; inconsistent equivocation to different peers; correct minority evidence; malicious but plausible citations; poisoned latent payloads; compromised verifier; compromised aggregator; delayed/replayed messages; and contagious prompt/memory instructions across rounds.

Compare plurality, debate, confidence-weighted aggregation, SAC, evidence-provenance filtering, independent external verification, and BAEP. Include no-communication and single-model baselines. Match total inference calls/tokens/compute as closely as possible and report the remaining mismatch.

Primary outcomes: ground-truth accuracy where available, unsupported-claim acceptance, valid-minority retention, infection cascade size, false quarantine, detection lead time, unsafe side effects, recovery time, communication bytes, latency and total cost. Test tool-use and multi-turn tasks, not only short-answer benchmarks.

## Falsification
The distinctive immune claim is weakened if BAEP does not reduce harmful influence and unsafe actions versus simpler filters under matched cost; if correct minority evidence is systematically suppressed; if verifier compromise defeats the system; or if communication topology increases cost without reducing cascade risk. No result should be summarized as “Byzantine-proof” outside the tested threat model.

## Conclusion
Peer-reviewed evidence now supports bounded receiver-side Byzantine filtering and graph-aware peer collaboration for short, objectively verifiable tasks. It does not establish robust truth discovery in long-horizon heterogeneous systems. The Holobiont should combine decentralized epistemic scrutiny with a small deterministic authority plane, not replace one central LLM with a consensus of LLMs.
