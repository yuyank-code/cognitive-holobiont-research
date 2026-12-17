# Cognitive Holobiont Research — Pass 62
**Date:** 2026-12-17  
**Focus:** information loss, recovery surfaces, and the security boundary between distributed memory and genuine regeneration.

## 1. Project question and motivation
The Treatise's Hypernetwork DNA proposes that surviving organs may help regenerate a failed specialist. Pass 61 separated representational stitching from capability transfer. This pass asks a prior question: after a specialist is declared lost, exactly which information-bearing artifacts still exist elsewhere, and what does successful recovery actually prove?

This is not a generic machine-unlearning survey. It is an audit of the Holobiont's recovery claim across parameters, adapters, training records, external memory, caches, latent traces, shared hypernetworks, bridges, and other organs' learned representations.

## 2. New evidence

### A. Unlearning evaluation can confuse suppression with deletion — ICML 2026, peer-reviewed
Xu et al., *Unlearning Isn't Deletion: Investigating Reversibility of Machine Unlearning in LLMs*, PMLR 306.
https://proceedings.mlr.press/v306/xu26cd.html

The authors show that task-level accuracy/perplexity can suggest forgetting even when modest fine-tuning restores behavior. Their representation-level analysis uses PCA similarity/shift, CKA and Fisher information, and finds multiple regimes of forgetting/reversibility. Relearning efficiency depends on the data source; irreversible, non-catastrophic forgetting is exceptionally challenging.

**Holobiont implication:** suppressing an organ's benchmark score is not a valid deletion intervention. A regeneration experiment must audit all surviving copies, traces, representations and retrieval paths, then test recovery under a stated adversary.

### B. Knowledge externalization can deliberately separate parametric knowledge from removable memory — ICLR 2026, peer-reviewed
Li et al., *Knowledge Externalization: Reversible Unlearning and Modular Retrieval in Multimodal Large Language Models*.
https://proceedings.iclr.cc/paper_files/paper/2026/hash/7e9c2053258b1bdd32ff2654802cd594-Abstract-Conference.html

The paper describes moving targeted knowledge from model parameters into external memory tokens, enabling the base model to forget while the corresponding token restores knowledge; multiple tokens can be composed. This is not evidence of autonomous regeneration. It is evidence that a system can intentionally create modular, portable recovery artifacts.

**Holobiont implication:** if a memory token, adapter, task vector, trace or hypernetwork condition survives, recovery may be artifact retrieval/recomposition rather than reconstruction from surviving peers. That can be a valuable architecture, but it must be labelled correctly and secured as a privileged knowledge-bearing artifact.

### C. System-level deletion is a multi-locus problem — 2026 scoping review
Kim, Moon & Baik, *Machine Unlearning Across AI Systems: A Scoping Review of Evidence, Evaluation, and Deployment Contexts*, Electronics 15(16), 3643 (15 Aug 2026).
https://www.mdpi.com/2079-9292/15/16/3643

The review synthesizes 159 sources and separates guarantees/reference types, update mechanisms and deployment/memory contexts. It highlights weights, adapters, quantized checkpoints, RAG indexes, caches, federated states and temporal windows as possible persistence loci. It reports that apparently successful forgetting may fail after quantization, probabilistic decoding, alternative references, recovery testing or benign query changes. It explicitly says its proposed audit lifecycle still requires prospective validation.

**Holobiont implication:** a failed-organ declaration needs a recovery-surface inventory, not merely deletion of one checkpoint.

### D. Hypernetworks are useful but do not imply arbitrary capability reconstruction — 2024 open-access review
Chauhan et al., *A brief review of hypernetworks in deep learning*, Artificial Intelligence Review 57, 250.
https://link.springer.com/article/10.1007/s10462-024-10862-8

Hypernetworks generate target-network weights and support task-conditioned sharing, adaptation and parameter efficiency. The review also identifies scaling and weight-generation complexity as unresolved challenges for large targets. This supports conditional generation within learned regimes; it does not establish recovery of an arbitrary specialist whose unique training signal and artifacts are absent.

## 3. Revised claim-evidence position

| Claim | Evidence position | Interpretation |
|---|---|---|
| Hypernetworks can generate target weights | Supported in bounded settings | A generator can produce weights within its learned family |
| External memory can preserve removable knowledge | Demonstrated in a specific ICLR 2026 MLLM framework | Modular restoration is possible when the memory artifact survives |
| Apparent forgetting proves deletion | Contradicted | Behavioral suppression can be reversible |
| Deleting one checkpoint removes an organ's knowledge | Not defensible | Knowledge may persist in many loci |
| Surviving peers can reconstruct unique deleted capability | Unproven | Must remove all privileged recovery artifacts |
| Exact original weights are necessary for useful recovery | Not established | Functional equivalence may suffice |
| Exact original weights can be recovered without sufficient information | No general basis | Treat as information-constrained, not as an aspiration that bypasses information loss |

## 4. Key conceptual correction: recovery classes
Classify every recovery result into one of five mutually reported modes:
1. **Restore:** reload an intact checkpoint or replica.
2. **Recompose:** combine surviving adapter, memory token, task vector, bridge or modular component.
3. **Retrain/distill:** use surviving teacher, data, trajectories or demonstrations.
4. **Peer-infer:** surviving organs supply distributed information that was not stored as an explicit target backup.
5. **Relearn from environment:** capability is reacquired through new interaction or observations.

These modes can be mixed, but report each information source and cost. Only mode 4 directly tests the distinctive peer-assisted regeneration hypothesis; mode 5 tests environmental reacquisition.

## 5. Mathematical formalisation
Let Z be the target capability-relevant information before failure. Let S be all information available to the recovery procedure after the declared deletion (including other organs, memory, traces, bridges, hypernetwork, training data and environment). Let A be the allowed recovery algorithm and B its compute/interaction budget.

The relevant question is not whether weights θ can be reproduced, but whether a recovered model g_A(S) reaches target performance on held-out distribution D*:
R(A,S;D*) = E_(x,y)~D*[metric(g_A(S),x,y)].

Information-theoretic ceiling: if Y* is the task-relevant target behavior and the permitted recovery observations S contain no information about Y* beyond task priors, then no algorithm can reliably recover instance-specific behavior above the best prior-only baseline. In an idealized decision setting, the Bayes-optimal risk is bounded by the conditional uncertainty H(Y*|S); zero conditional information is not overcome by architecture branding. This is a conceptual bound, not a claim that real neural capabilities are discrete labels.

Report conditional mutual information I(Z;S|P), where P denotes public/task priors, as an explanatory quantity where estimable. High I does not guarantee usable decoding; low measured I does not prove absence because estimators may be weak. Pair it with controlled interventions and held-out behavioral tests.

## 6. Architecture revision
Add a **Recovery Surface Ledger (RSL)** alongside the existing Fault-Domain and Diversity Ledger:
- enumerate every possible knowledge-bearing locus;
- classify each as retained, destroyed, inaccessible, quarantined or unknown;
- record lineage, copies, transformations and access permissions;
- define the deletion threat model and audit method;
- distinguish recovery artifact access from peer-derived information;
- require clean-room evaluation and post-recovery provenance.

The RSL is part of the recovery control plane. A shared hypernetwork, latent bridge or memory index may be both a repair resource and a common-mode compromise surface. It must not silently count as both "deleted" and "available to peers."

## 7. Decisive next experiments
1. **Artifact census:** enumerate and hash all checkpoints, adapters, optimizer states, task vectors, memory tokens, retrieval indexes, traces, caches, training examples, bridge weights and hypernetwork state.
2. **Factorial removal:** remove target-specific artifacts one family at a time, then jointly; separately retain peer representations, general hypernetwork, generic task data or environment access.
3. **Five-mode accounting:** report restore, recompose, retrain/distill, peer-infer and environmental relearning separately.
4. **Leakage controls:** attempt extraction through paraphrases, stochastic decoding, fine-tuning, retrieval, cache access, latent probes and alternate quantized exports.
5. **Matched baselines:** compare backup restore, explicit external memory token, generalist fallback, best peer, peer federation, distillation from surviving teachers, and fresh retraining under equal information and compute budgets.
6. **Blind held-out capability:** evaluate compositional and distribution-shifted tasks not used for recovery training; use independent evaluators and sealed test data.
7. **Common-mode compromise:** poison or corrupt shared hypernetwork, codec, memory namespace, provenance root and recovery evaluator separately and jointly.

## 8. Falsification criteria
The distinctive peer-assisted regeneration claim is weakened or falsified for a tested capability family if:
- peer-infer recovery does not exceed prior-only and best-generalist baselines under matched budgets;
- performance vanishes when target-specific traces/artifacts are removed;
- gains are fully explained by surviving external memory, teacher access or shared checkpoint lineage;
- recovery works only on the original benchmark and fails held-out compositions;
- the shared generator/bridge is a single compromise point that corrupts both donors and regenerated organ;
- the cost of recovery exceeds maintaining a verified standby or retraining from retained data without measurable resilience benefit.

A successful result remains bounded to the tested capability family, deletion model, task distribution and resource budget.

## 9. Open questions
- How can the RSL detect undocumented copies and indirect training leakage?
- What practical lower bounds can be estimated for capability-relevant information in surviving peers?
- Can independent auditors distinguish peer-inference from unrecognized artifact recovery?
- How much diversity is lost when all organs share one hypernetwork or codec?
- Can externalized memory be revocable without destroying unrelated capabilities?
- What recovery latency and utility tradeoff is acceptable compared with warm standby?

## 10. Conclusion
The new evidence strengthens modular memory and conditional weight generation, but it also raises the standard for a regeneration claim. A system that can restore a capability from a surviving memory token may be robust and useful; it has not demonstrated that peers regenerated a deleted capability. The next research milestone is an auditable recovery-surface inventory and a factorial deletion experiment. No implementation is recommended until the deletion threat model, artifact census and baseline accounting are preregistered.
