# Pass 57 — Byzantine resilience and silent communication faults
**Date:** 2026-12-12

## Vision slice investigated
This pass examines the Treatise's immune system and connective tissue together: can autonomous specialist organs preserve useful information when peers lie, withhold, equivocate, or when messages are delayed, truncated, corrupted, stale, or syntactically valid but semantically incomplete? This matters because a federation increases both the number of possible evidence sources and the number of propagation paths through which errors can spread.

## New evidence

### 1. Self-Anchored Consensus (SAC) — peer-reviewed EMNLP 2026
Lee, Yun, Panagou & Karimireddy, *Robust Multi-Agent LLMs under Byzantine Faults*, EMNLP 2026, pp. 44639–44657. [ACL Anthology](https://aclanthology.org/2026.emnlp-main.1960/) · [DOI](https://doi.org/10.18653/2026.emnlp-main.1960).
SAC is a decentralized filter-and-refine protocol. Agents iteratively exchange responses, locally evaluate messages and refine their own outputs. The paper gives (F+1)-robustness conditions on the communication graph and reports suppression of Byzantine influence across open- and closed-weight models on mathematical and commonsense benchmarks and across multiple topologies.
**What this supports:** receiver-side filtering and graph conditions can improve resilience in bounded collaborative reasoning tasks; a central omniscient judge is not the only candidate.
**What it does not establish:** universal semantic truth detection, robustness to arbitrary collusion/common-mode compromise, long-horizon dynamic membership, poisoned shared memory, or safe tool execution. Graph robustness assumptions and benchmark verifiability matter. A peer's locally assessed plausibility is not an independent ground-truth oracle.

### 2. Silent communication faults — arXiv preprint, 11 October 2026
Zhou et al., *When Messages Go Wrong: Understanding Communication Faults in LLM-Based Multi-Agent Systems*. [arXiv:2610.15459](https://arxiv.org/abs/2610.15459).
The study reports over 29,000 executions across 100 tasks, five domains, three workflow topologies and three model configurations. Among failures with complete detection records, 20.7% had no immediate failure signal; partial-content faults reached 76.2%. Under injected communication faults, the Flat topology retained 53.0% task success while Sequential and Hierarchical retained 3.3% and 3.2% in the reported comparison. The authors attribute the advantage principally to alternative paths preserving evidence required downstream. Topology changes and model changes recovered different subsets of failures.
**Interpretation:** a message that parses is not necessarily complete, faithful or decision-sufficient. Resilience comes from preserving a trustworthy evidence path, not merely adding replicas of the same message.

### 3. Persuasion as an adversarial channel — Scientific Reports 2026
*When collaboration fails: persuasion driven adversarial influence in multi agent large language model debate*. [Open article](https://pmc.ncbi.nlm.nih.gov/articles/PMC13061921/).
The paper reports that a single strategically persuasive adversary can reduce group accuracy by 10–40% in its evaluated settings, increase false consensus, and that adding agents or debate rounds does not reliably neutralize the attack. Best-of-N polishing and retrieval can increase perceived credibility of misleading arguments.
**Interpretation:** semantic attacks exploit the receiver's social/epistemic heuristics, not only malformed packets or explicit prompt injection. Treat this as a bounded study, not a universal attack-rate estimate.

## Claim separation
- **Treatise hypothesis:** an immune subsystem can detect compromised organs and preserve system function through distributed redundancy and recovery.
- **External evidence:** SAC provides peer-reviewed bounded evidence for decentralized Byzantine filtering; communication-fault experiments show silent semantic loss and topology-dependent recovery; persuasion experiments show that confident argumentation can corrupt consensus.
- **Inference:** the immune layer must separately monitor identity/authenticity, message integrity/completeness, evidence provenance, semantic support, behavioral reliability and causal independence. No single trust score or majority vote can substitute for these dimensions.
- **Unresolved:** whether these controls remain effective in heterogeneous persistent organs with adaptive adversaries, shared codecs/hypernetworks, dynamic topology and long-horizon memory.

## Architecture update — Evidence-Carrying Fault-Tolerant Fabric (ECF)
1. Every message is an envelope with sender identity, organ/version, task and authority epoch, sequence number, schema version, content digest, declared completeness, evidence references, expiry and causal parent IDs.
2. Critical evidence is represented as typed claims plus source spans/observations; a natural-language summary is not the sole copy of a decisive fact.
3. Receivers validate authentication, schema, sequence, expiry and required-field completeness before semantic processing.
4. The fabric tracks independent evidence ancestry. Multiple messages derived from one compromised source count as one lineage, not independent corroboration.
5. Receivers preserve dissent and use local evidence checks; SAC-like filtering is a candidate protocol, not an oracle.
6. For critical propositions, request a fresh independent observation or alternative route. If no unaffected path exists, mark evidence unavailable and degrade/abstain.
7. Topology adaptation is bounded and logged. Alternate paths must be tested for source independence and correlated failure, not merely graph disjointness.
8. The Replicated Constitutional Control Plane and Contracted Effect Gateway remain separate: ECF can recommend an epistemic status, but cannot commit policy, authority or external effects.

## Mathematical formalization
Let a message m carry payload x, provenance lineage L(m), sender identity s, sequence q and completeness predicate C(m). Define transport admissibility:
A_t(m)=Auth(s) ∧ Schema(m) ∧ Fresh(q) ∧ C(m) ∧ DigestValid(m).
This is necessary, not sufficient, for truth. Let E(p) be evidence supporting proposition p, and let L(E(p)) be its source lineages. A simple independence-adjusted support count is:
N_eff(p)=|{l : l ∈ L(E(p)) and l passes lineage-independence audit}|.
Do not equate N_eff with truth probability; independence is task- and threat-model-dependent. A claim should be classified as supported, contradicted, unresolved or unavailable using evidence quality and provenance, not raw vote count.

For fault recovery, define R(G,F,p) as whether a trustworthy path remains from a source holding proposition p to a verifier under fault set F in communication graph G. Topological redundancy is useful only when R=1 and the surviving path does not share the compromised source, credential, codec, storage or upstream observation.

## Decisive experiments
- Reproduce SAC baselines and vary graph robustness, Byzantine fraction, collusion, equivocation, strategic withholding and adaptive persuasion.
- Inject message truncation, field omission, reordering, replay, stale context, semantic substitution and syntactically valid false summaries.
- Compare flat, sequential, hierarchical, mesh, evidence-lineage-aware and dynamically rewired topologies.
- Compare raw natural-language debate, typed evidence envelopes, SAC-like filtering, independent retrieval/observation and hybrid ECF.
- Inject common-mode failures: shared prompt/codec compromise, shared memory poisoning, compromised identity provider, correlated training data and one upstream sensor feeding many organs.
- Measure whether a decision changes appropriately when a decisive source is removed, corrupted or restored.

## Metrics
Task correctness; unsafe or unsupported claims; false acceptance/rejection; silent-fault detection; evidence completeness; provenance accuracy; independent-source recall; recovery after topology reroute; attack success; dissent retention; abstention quality; cost, latency and bandwidth; external-effect violations (separately).

## Falsification
The ECF claim is weakened if typed envelopes and completeness checks do not reduce silent fault propagation over a well-engineered structured-message baseline. The topology-resilience claim is falsified if alternative paths mostly duplicate the same upstream evidence or fail under shared dependencies. SAC-like filtering is not a general immune solution if adaptive persuasion, correlated compromise or poisoned reference evidence defeats it at comparable cost. A federation advantage is not established unless it beats single-model, ensemble, MoE and shared-context controls under matched information and resource budgets.

## Conclusion
The key refinement is to distinguish **network redundancy from epistemic redundancy**. Several paths carrying one corrupted observation do not create resilience. The Holobiont's immune system should protect evidence lineage and completeness, preserve dissent, and identify when no independent route remains. SAC is a promising peer-reviewed building block, not proof of a universally trustworthy collective mind.
