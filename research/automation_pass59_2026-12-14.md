# Research Pass 59 — Collective reasoning, Byzantine resilience and information elicitation
**Date:** 2026-12-14  
**Project scope:** Cognitive Holobiont federation, immune system, connective tissue and distributed memory.

## Question
Can heterogeneous specialist organs reliably combine private/distributed evidence when some agents are faulty, persuasive, compromised or simply silent? This is not a generic MAS survey: it tests the Treatise's claim that autonomous organs can collectively produce more reliable cognition than one model, while preserving dissent and surviving compromised members.

## New evidence
1. **HiddenBench, Li, Naito & Shirado, ICML 2026 (peer-reviewed).** Across 65 hidden-profile tasks and 15 frontier LLMs, the reported multi-agent accuracy under distributed information was 30.1%, versus 80.7% for a single agent supplied complete information. The authors trace the gap to failure to reason about information asymmetry and unspoken private facts; failures persist across group sizes and communication depths, while a lightweight structured protocol improves results. This directly tests information pooling, not broad AGI or all possible federations. https://proceedings.mlr.press/v306/li26ej.html
2. **Robust Multi-Agent LLMs under Byzantine Faults, Lee et al., EMNLP 2026 (peer-reviewed).** Self-Anchored Consensus (SAC) uses local filtering/refinement and graph robustness conditions to limit Byzantine influence. Results span open/closed models, topologies, math and commonsense tasks. It is a concrete protocol-level improvement, not a proof of truth or long-horizon safety. https://aclanthology.org/2026.emnlp-main.1960/
3. **Why Do Multi-Agent LLM Systems Fail?, Cemri et al., NeurIPS 2025 (peer-reviewed).** MAST-Data contains 1,600+ traces across seven frameworks; a 14-mode taxonomy groups failures into design, inter-agent misalignment and verification/termination. This supports trace-level diagnosis rather than final accuracy alone. https://papers.nips.cc/paper_files/paper/2025/hash/b1041e52d3be19f0a9bc491657488e4a-Abstract-Datasets_and_Benchmarks_Track.html
4. **When collaboration fails: persuasion driven adversarial influence in multi-agent LLM debate, Scientific Reports 2026.** In evaluated settings, one persuasive adversary reduced group accuracy by 10–40% depending on model and overrode majority mechanisms. The authors note model-size and repetition limits. Treat as a bounded empirical warning, not a universal adversary bound. https://www.nature.com/articles/s41598-026-42705-7
5. **Stay Focused: Problem Drift in Multi-Agent Debate, Findings of EACL 2026.** Multi-round debate can drift from the original task across ten evaluated tasks, harming performance. https://aclanthology.org/2026.findings-eacl.268/

## Interpretation
- More agents do not automatically create more evidence. If all agents inherit one upstream claim, replication increases message count, not independent support.
- Private evidence must be explicitly elicited before synthesis. A coordinator cannot integrate facts it never asks for.
- Consensus is an output aggregation rule, not an epistemic guarantee. Persuasiveness, correlated priors, hidden-profile omissions and task drift can defeat naive majority.
- Local Byzantine filtering is promising, but its assumptions (graph, adversary budget, independence, task family and verification) must be recorded and stress-tested.
- The best architecture is likely hybrid: structured evidence objects for claims/provenance/uncertainty; bounded peer-to-peer critique; deterministic admission and effect gates; and optional latent exchange only where receiver utility is measured.

## Treatise / evidence / inference / unknown
- **Treatise hypothesis:** organs can share cognition, correct one another and remain resilient when a component is compromised.
- **External evidence:** distributed-information collaboration is currently fragile; peer-reviewed SAC provides bounded Byzantine mitigation; persuasion and problem drift are measurable failure modes.
- **Inference:** Holobiont needs an explicit evidence-elicitation phase and provenance-aware local filtering, not only Heart-led synthesis or majority vote.
- **Unknown:** whether heterogeneous organs with independently sourced evidence and the proposed protocols can beat the strongest single-agent union-evidence baseline under equal compute, context, latency and verifier budgets.

## Updated architecture conclusion
Adopt **Elicit → Validate → Synthesize → Challenge → Commit** as a candidate protocol. Each evidence item carries source, author, observation time, task scope, lineage, confidence basis and whether it is first-hand or copied. Preserve minority evidence until a verifier resolves it or the task is explicitly marked unresolved. The Heart coordinates; it does not certify truth. The Amygdala can quarantine channels but must not silently erase dissent. The external-effect gateway remains independent.

## Falsification
The distinctive collective-cognition claim weakens or fails if:
1. federation gains vanish against a single model receiving the same union of evidence;
2. evidence elicitation does not improve recall of private decisive facts;
3. SAC-like filtering fails under correlated identities, colluding organs, copied upstream poison or compromised provenance;
4. minority preservation increases false positives without improving correct minority recovery;
5. adding rounds predictably increases problem drift or degrades correct initial answers;
6. the coordinator/verifier becomes a single point of epistemic or operational failure.

## Next work
Run matched-budget HiddenBench-style experiments with (a) no elicitation, (b) structured round-robin elicitation, (c) SAC-like local filtering, (d) debate, (e) best-of-K, and (f) single-model union-of-evidence. Inject one persuasive Byzantine organ, colluding pair, copied poison, silent organ, false provenance and task drift. Measure private-fact recall, correct minority retention, calibration, decision accuracy, attack success, cost and latency.
