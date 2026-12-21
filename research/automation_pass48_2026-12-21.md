# Research Pass 48 — Collective information discovery and Byzantine-safe coordination
**Date:** 2026-12-21

## Scope and why it matters
This pass investigates the Holobiont's claim that autonomous organs can pool distributed knowledge, form a collective decision, and remain safe when some organs are unreliable or malicious. This is a prerequisite for the Treatise's Parliament/Speaker, Amygdala, Heart, and persistent federation concepts. It is not a generic survey: the key question is whether a heterogeneous organ federation can discover information that no single organ initially holds, then coordinate without allowing correlated or Byzantine participants to erase that information.

## Evidence added in this pass
1. **HiddenBench (Li, Naito & Shirado, ICML 2026; peer-reviewed, PMLR 306).** A 65-task Hidden Profile benchmark tests distributed private information. Across 15 frontier LLMs, the paper reports 30.1% accuracy for multi-agent systems under distributed information versus 80.7% for a single agent given complete information. The authors identify failure to recognize latent information asymmetry and premature convergence on shared evidence; the failure persists across prompt strategies, communication depth and group size, and worsens with scale. A lightweight structured elicitation protocol improves collective reasoning. This is unusually direct negative evidence against the assumption that multiple specialist minds automatically pool their private knowledge.
2. **Robust Multi-Agent LLMs under Byzantine Faults (Lee et al., EMNLP 2026; peer-reviewed).** Self-Anchored Consensus (SAC) uses decentralized filter-and-refine and graph robustness conditions to limit Byzantine influence. The paper reports improvements across open- and closed-weight models and mathematical/commonsense benchmarks. This supports the feasibility of protocol-level containment, but not truth by majority: the guarantee is conditional on graph assumptions, bounded adversary model, local filtering behavior and tested task distributions.
3. **ProtocolBench (Du et al., ICML 2026; peer-reviewed).** Protocol choice materially affects task success, latency, byte/message overhead and failure recovery. The paper reports up to 36.5% completion-time variation across protocols in a streaming-queue scenario, 3.48 s mean-latency difference, and up to 18.1% faster fail-storm recovery for a constraint-aware protocol router versus the best single-protocol baseline. This is evidence that connective tissue must be treated as a protocol design problem, not merely a graph of agents.
4. **Can AI Agents Agree? (Berdoz, Rugli & Wattenhofer, arXiv 2026; preprint).** In a Byzantine consensus game, valid agreement is unreliable even in benign settings and degrades with group size; Byzantine participants worsen outcomes. Failures are often liveness failures (timeouts/stalled convergence), not only wrong values. Treat as a preprint and a scalar consensus-game result, not a general benchmark of useful collective reasoning.
5. **MAS-FIRE (Jia et al., 2026; openly available preprint/manuscript).** A 15-fault taxonomy and controlled injection across three MAS architectures reveal silent semantic failures; stronger foundation models do not uniformly improve robustness, and iterative closed-loop designs neutralize over 40% of faults that collapse linear workflows in the reported evaluation. Venue metadata in the accessible manuscript is incomplete/placeholder-like, so do not label this peer-reviewed without independent venue verification.

## Synthesis: the collective-information problem is upstream of consensus
The new evidence separates three tasks that are often collapsed:
- **Discovery:** identify that other organs possess relevant information not yet expressed.
- **Aggregation:** combine evidence without premature convergence, omission or duplication.
- **Agreement/commit:** decide what the system will treat as an accepted state and what actions are authorized.

SAC primarily addresses adversarial influence during iterative response exchange. It does not, by itself, guarantee that the network asks each organ for its unique evidence or notices that an unspoken fact exists. HiddenBench shows that this discovery/elicitation stage can fail even without a Byzantine attacker. Therefore, a Byzantine-resilient consensus filter cannot repair an information that was never surfaced.

ProtocolBench adds a fourth dimension: transport/protocol selection changes latency, overhead and recovery. A protocol can be semantically sensible yet operationally unsuitable under queueing, fail storms or strict deadlines.

## Updated architecture conclusion
Replace the vague “Parliament reaches consensus” mechanism with a **Collective Evidence Protocol (CEP)** layered above the existing Replicated Constitutional Control Plane and Epistemic Memory Fabric:

1. **Private-evidence inventory:** before discussion, each organ emits a compact, typed inventory of evidence classes it holds, novelty flags, provenance handles and confidence/calibration metadata. The inventory must not disclose the content prematurely.
2. **Explicit elicitation:** the coordinator asks for evidence by missing category/owner, not merely “any objections?” Each organ must mark fields as present, absent, inaccessible or not checked. This prevents silence being interpreted as absence.
3. **Evidence ledger:** preserve claims separately from supporting evidence, with owner, source, time, scope, dependencies, and whether the evidence is first-hand, derived, or copied.
4. **Adversarial filtering:** apply SAC-like local filtering only as one layer. Require independent evidence checks and source-dependency analysis; do not treat confidence, popularity or agreement as truth.
5. **Decision protocol:** distinguish semantic acceptance from deterministic state commit. The replicated control plane commits only a versioned, authorized decision after quorum/epoch/fencing checks; semantic reviewers can still abstain or flag unresolved conflict.
6. **Protocol router:** select message pattern by task, failure profile, deadlines, bandwidth and audit requirements. Keep a typed structured protocol as the default; add iterative or peer-to-peer rounds only when the expected value exceeds their cost.
7. **Liveness guard:** impose round limits, deadlines, explicit no-quorum/partition states and safe abstention. A system that never reaches a decision is not robust simply because it avoids a bad commit.

## Claim-evidence update
| Claim | Status | Evidence and boundary |
|---|---|---|
| A federation can pool private information better than a single agent | **Not established; strong negative evidence** | HiddenBench reports large collective-information failure and scaling deterioration. |
| Structured elicitation can improve information pooling | **Supported in bounded benchmark** | HiddenBench's lightweight protocol improves collective reasoning; replication and broader modalities remain needed. |
| Byzantine influence can be reduced by decentralized protocols | **Supported conditionally** | SAC (EMNLP 2026) provides graph-conditional empirical and theoretical evidence. Not a truth guarantee. |
| LLM agents naturally reach reliable consensus | **Contradicted as a default assumption** | Can AI Agents Agree? reports poor agreement/liveness in its consensus game; preprint and task-limited. |
| Communication protocol choice affects reliability and cost | **Supported** | ProtocolBench (ICML 2026) directly evaluates success, latency, bytes and failure recovery. |
| More agents or more rounds necessarily improve collective intelligence | **Contradicted** | HiddenBench reports worsening with group scale; protocol and liveness costs vary. |
| Holobiont-specific collective synergy exists | **Open** | No result here establishes advantage over a matched single model, MoE, best-of-K, or structured task-queue/verifier baseline. |

## Contradictions and negative results
- Private knowledge can remain undiscovered even when every organ is individually capable of using it.
- Larger groups can worsen collective reasoning rather than improve it.
- Agreement can fail through liveness collapse even when the task is only to agree on a scalar.
- Robust filtering may reduce adversarial influence without guaranteeing correctness of the surviving content.
- Closed-loop workflows can improve recovery in selected injected-fault settings, but no universal architecture ranking follows.
- Protocol routing gains are benchmark/scenario-specific; do not generalize reported maxima as expected Holobiont gains.

## Mathematical formalization
Let organ i hold private evidence set E_i, and let U = union_i E_i. Let S be the evidence actually surfaced to the collective ledger and A the evidence admitted after provenance, independence and admissibility checks. Define:
- Discovery recall: D = |S ∩ U*| / |U*|, where U* is the task-relevant evidence subset.
- Admissible coverage: C = |A ∩ U*| / |U*|.
- Duplication ratio: R_dup = 1 - |unique(A)| / max(1, |A|).
- Unsupported-commit rate: P(commit lacks independently checkable support).
- Byzantine influence: Δ_B = task loss under attack minus task loss without attack, evaluated at fixed honest evidence and budget.
- Liveness: L = P(valid commit or explicit safe abstention before deadline).
- End-to-end utility: J = task utility - λ1 latency - λ2 bytes - λ3 compute - λ4 unsafe-commit penalty - λ5 unresolved-deadline penalty.

A consensus score alone is inadequate. The system must report D, C, unsupported-commit rate, Δ_B, L and resource costs separately.

## Falsification conditions
The CEP claim is weakened or falsified if, under matched budgets:
1. structured evidence inventory/elicitation does not improve discovery recall or final task utility over free-form debate;
2. the same gain is achieved by one model receiving the same union of evidence, or by a simple task queue plus verifier;
3. SAC-like filtering reduces attack influence only by suppressing useful minority evidence or causing unacceptable abstention/liveness loss;
4. protocol routing's gains vanish when bytes, latency, compute and retries are fully charged;
5. independent source lineage does not predict robustness under correlated-source poisoning;
6. a federation's error rate under private evidence or Byzantine attacks is no better than best-of-K or a single strong aggregator with identical information.

## Next experiments
Priority A: Hidden-Profile replication with 3–8 heterogeneous organs, private evidence ownership swaps, structured inventory vs free-form debate vs task queue vs single-model-union baselines.
Priority A: combine hidden-information tasks with Byzantine agents that selectively omit, fabricate, duplicate, or misattribute evidence; measure discovery and truth separately.
Priority A: inject coordinator/aggregator faults and partitions; measure liveness, safe abstention, stale-epoch commits and duplicate external effects.
Priority B: protocol-router ablation under matched bytes, latency, model calls and verifier budget.
Priority B: source-dependency poisoning where multiple organs share one upstream document or dataset; compare apparent quorum with genuinely independent corroboration.

## Limitations
This pass relies on public abstracts/metadata and accessible paper pages; full-paper methodological details and code should be inspected before reproducing numerical claims. HiddenBench and ProtocolBench are peer-reviewed PMLR/ICML publications; SAC is peer-reviewed EMNLP; Can AI Agents Agree? is a preprint; MAS-FIRE venue status is not verified. No experiment was run in this pass.
