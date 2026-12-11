# Pass 56 — Information elicitation, protocol selection, and effect finality
**Date:** 2026-12-11

## Vision slice investigated
This pass tests a central promise of the Cognitive Holobiont: independent organs possess complementary private evidence, can recognize what other organs may know, elicit that evidence before convergence, and then act through reliable external-effect contracts. It joins the federation-advantage work (Pass 49), latent connective tissue (50–51), fault diversity (53), Byzantine collaboration (54), and Contracted Effect Gateway (55).

## New evidence

### 1. HiddenBench: distributed information is not automatically pooled
Li, Naito & Shirado, *Systematic Failures in Collective Reasoning under Distributed Information in Multi-Agent LLMs*, ICML 2026, PMLR 306. [Paper](https://proceedings.mlr.press/v306/li26ej.html).
The 65-task HiddenBench evaluates 15 frontier LLMs in Hidden Profile settings. The paper reports 30.1% accuracy for multi-agent systems with distributed information versus 80.7% for a single agent given complete information. The diagnosed failure is failure to reason about latent information asymmetry: agents converge on already-shared facts and do not ask what unexpressed facts other organs might hold. Failures persisted across tested prompting strategies, communication depths and group sizes, worsening as groups scaled. A lightweight structured protocol improved performance across model families.
**Interpretation:** the federation's core operation is not merely message passing; it is active information discovery. Each organ must expose an inventory of evidence it can contribute, and the group must track which decision-relevant facts remain unelicited.
**Limitations:** benchmark tasks and hidden-profile construction bound the result; the 80.7% complete-information single-agent condition is an upper-information comparison, not a compute-matched proof that one agent is the best deployment architecture.

### 2. Exactly-once effects: model intelligence cannot replace tool contracts
Li, *Where Does Exactly-Once Live? Model, Harness, and Tool-Contract Effects on Duplicate Side Effects in LLM Agents*, September 2026 preprint. [Microsoft Research summary](https://www.microsoft.com/en-us/research/publication/where-does-exactly-once-live-model-harness-and-tool-contract-effects-on-duplicate-side-effects-in-llm-agents/) · [arXiv](https://arxiv.org/abs/2609.29095).
LIMBO evaluates 25,930 episodes, six services, nine models, three harnesses, two contract variants and fifteen recovery conditions. When immediate read-back can reveal whether a write committed, frontier models instructed to act exactly once duplicated only 0.5% of acknowledgement-loss cases. When the request remained in flight or transport redelivered it, duplication rose to 56% and 74%. The authors prove verification-only policies cannot guarantee exactly-once under late commits without a known in-flight bound. Idempotency keys reduced duplicate rate from 28% to 4% in the reported comparison. Agents reported success in 90% of episodes in which they had duplicated an effect.
**Interpretation:** the Pass 55 CEG must rely on destination-enforced idempotency or transactional semantics, not model self-report, blind retries, or read-back alone. An external effect is a distributed-systems state transition.

### 3. Protocol selection is itself difficult
Yang et al., *LLMs Can Predict Failure Risk, But Struggle to Predict Which Collaboration Protocol Pays Off*, Findings of EMNLP 2026. [ACL Anthology](https://aclanthology.org/2026.findings-emnlp.1275/).
Across 4,181 competition-level math problems and robustness checks on four benchmarks, a post-answer probe predicted baseline failure risk well (AUROC 0.8847) and whether any collaboration helped (AUPRC 0.7683), but was much weaker at identifying whether planner–executor–reviewer or broadcast collaboration specifically paid off (AUPRC 0.1674 and 0.1041). A self-confidence gate reached 78.0% solve at 45K tokens versus 73.8% at 71.3K for a frozen router, while a retrospective oracle reached 92.4%.
**Interpretation:** “this looks hard” is not the same as “this protocol is worth its cost.” Protocol choice needs task-family-specific, held-out estimates of incremental utility and cost.

### 4. Orchestration correctness should be separated from generative reasoning
The 2026 IEEE DSN-S paper *RO: Reliable Orchestration of LLM Programs via Deterministic-Generative Separation* reports an analysis of 1,600+ traces across seven frameworks, attributing many failures to plan abandonment, state corruption and tool management. It proposes a stored typed program with deterministic control/state nodes and bounded generative nodes. [IEEE record](https://ieeexplore.ieee.org/abstract/document/11664677/).
This is relevant but treated cautiously: the available abstract is not enough to independently validate all implementation and performance claims. It supports the design hypothesis, not a general theorem.

## Claim separation
- **Treatise hypothesis:** organs with distinct expertise and local knowledge can pool information, coordinate actions and remain useful despite component failure.
- **External evidence:** HiddenBench shows current agents often fail to elicit distributed private facts; protocol-specific escalation is difficult; exactly-once side effects depend critically on tool contracts.
- **Inference:** the Holobiont needs an explicit information-elicitation protocol before synthesis and a transactional effect protocol after synthesis. These are distinct control loops.
- **Unresolved:** whether heterogeneous specialist organs can outperform a single model given the same union of evidence, inference budget, latency and verification; whether learned latent messages improve elicitation beyond typed evidence inventories; whether this remains robust under Byzantine withholding and poisoned evidence.

## Architecture update — Elicit–Synthesize–Commit (ESC)
1. **Elicit:** each organ declares a typed inventory of potentially relevant evidence, its provenance, scope, confidence basis and known gaps. The coordinator asks targeted questions rather than requesting generic summaries.
2. **Coverage ledger:** represent decision-relevant propositions and their evidence owners; mark each as unseen, requested, disclosed, contradicted, independently verified or unavailable.
3. **Synthesize:** compare claims and provenance, preserve dissent, and test whether the decision changes under omission/counterfactual evidence. Do not treat message count as evidence coverage.
4. **Authorize:** produce a typed action contract with principal, delegation chain, policy epoch, preconditions, postconditions, expiry, budget, approval and idempotency identity.
5. **Commit:** send writes through destination-enforced idempotency/transaction support. On ambiguous timeout, query by operation key or reconcile authoritative receipts; never infer non-commit from missing acknowledgement.
6. **Reconcile:** compare durable external receipts with the internal event log. Report unknown effect state honestly; use compensation only when separately authorized and safe.

The coordinator is replaceable, but the coverage ledger, policy epoch and effect receipts require durable, versioned semantics. A language model may propose questions and claims; deterministic code owns state transitions and write semantics.

## Decisive experiments
- Hidden Profile tasks with randomized evidence ownership, evidence inventories on/off, generic-summary versus targeted-elicitation, and structured versus latent messages.
- Single model given the union of evidence, same total inference compute and same evidence bandwidth.
- True evidence versus shuffled/withheld/contradictory evidence; ask whether the final decision changes when a decisive fact is removed.
- Byzantine withholding, equivocation, false inventory declarations and colluding organs.
- LIMBO-like tool boundary faults: lost acknowledgements, late commits, redelivery, partial batches, eventual consistency, absent read paths and idempotency-key support.
- Protocol router trained on development task families and evaluated on held-out families; compare confidence-only, learned policy-specific router, static best protocol, oracle upper bound and no-escalation baseline.

## Primary metrics
Evidence coverage and recall; proportion of unique decision-relevant facts elicited; premature convergence; decision accuracy; counterfactual sensitivity to decisive evidence; causal marginal contribution by organ; duplicate committed effects; unresolved-effect duration; safe-and-correct completion; total tokens/compute/bytes; end-to-end latency; verifier and tool-contract overhead.

## Falsification criteria
The distinctive collective-information claim is weakened if targeted elicitation does not improve over generic structured summaries, or if a single model given the same evidence and compute matches the federation. The latent-bridge claim is weakened if true payloads do not outperform deranged payloads and receiver self-generation. The reliable-action claim is falsified if the gateway cannot prevent duplicate non-idempotent effects under late commit/redelivery, or if safe blocking collapses task completion without viable recovery.

## Conclusion
The most consequential refinement is to make information elicitation a first-class protocol, not an emergent side effect of conversation. A federation must know not only what has been said, but what remains known privately and has not yet been requested. Once a decision is made, external effects must be governed by transaction semantics rather than conversational confidence. This strengthens the architecture but does not establish a Holobiont advantage.
