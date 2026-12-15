# Pass 58 — Capability recovery, reversibility and information survival
**Date:** 2026-12-13

## Vision slice investigated
This pass examines Hypernetwork DNA, distributed memory and self-healing: when an organ is lost or deliberately erased, what can surviving organs actually reconstruct? The key distinction is between recovering an input-output behavior, recovering a capability under a specified distribution, and recovering the original weights. These are different targets and require different evidence.

## New evidence

### 1. Unlearning Isn't Deletion — peer-reviewed ICML 2026
Xu et al., PMLR 306. [Paper](https://proceedings.mlr.press/v306/xu26cd.html).
The authors show that task-level forgetting metrics can be misleading: minimal fine-tuning can restore apparently forgotten behavior. They introduce representation-level analysis using PCA shift/similarity, CKA and Fisher information, identify four forgetting regimes, and report that relearning efficiency depends on the data source. Irreversible, non-catastrophic forgetting is exceptionally difficult in their evaluated settings.
**Holobiont relevance:** a replacement that fails a surface probe may still retain recoverable latent capability; conversely, recovery after a few examples may simply exploit residual information, not regenerate from peers.
**Boundary:** this is a machine-unlearning study, not a peer-regeneration experiment. Its results do not establish that an independently deleted specialist can be reconstructed from other organs.

### 2. An Illusion of Unlearning? — peer-reviewed AISTATS 2026
Gao et al., PMLR 300. [Paper](https://proceedings.mlr.press/v300/gao26e.html).
The study finds that several evaluated unlearning methods leave highly discriminative hidden features; a simple linear probe can recover near-original accuracy when the last-layer classifier is misaligned. This is a direct warning against using output refusal or forget-set accuracy as proof of information removal.
**Implication:** capability-deletion experiments must include internal-feature probes and adversarial recovery, not just ordinary task prompts.

### 3. Hypernetwork Framework for Data-Free Unlearning and Continual Learning — journal article, 2026
Adhikari et al., *Machine Learning*, published 15 September 2026. [Publisher page](https://link.springer.com/article/10.1007/s10994-026-07125-8).
UnCLe uses a hypernetwork to generate task-specific parameters from task embeddings and neutralizes a task by changing the hypernetwork's generated output. The reported evaluations are sequential vision benchmarks, with multiple task-level learning/unlearning operations and limited disruption to retained tasks.
**Implication:** a hypernetwork can encode a controllable task decomposition and support task-conditioned removal. It does not demonstrate generation of a missing specialist from surviving heterogeneous peers, and the evaluated task-incremental setting is narrower than a general organ.

### 4. Distillation Robustifies Unlearning — peer-reviewed NeurIPS 2025
Lee et al. [Paper](https://papers.nips.cc/paper_files/paper/2025/hash/800981b7bff06c3feb88c65cc712ba2b-Abstract-Conference.html).
The authors show that unlearning behavior can be reversed by fine-tuning, including in an idealized teacher imitation setting. Their UNDO approach distills outputs into a noised copy and reports improved robustness on synthetic tasks and WMDP.
**Implication:** behavior transfer and latent capability removal can diverge. Distillation may preserve desired behaviors while leaving latent capabilities behind; it is not automatically capability regeneration or safe deletion.

### 5. Expand-and-Cluster — peer-reviewed ICML 2024
Martinelli et al., PMLR 235. [Paper](https://proceedings.mlr.press/v235/martinelli24a.html).
For studied neural networks and activation functions, the method identifies layer sizes and incoming weights up to symmetries by probing input-output behavior and clustering multiple overparameterized students. It reports successful recovery on tested shallow/deep networks with less than 10% layer-size overhead.
**Implication:** exact parameter recovery is not universally impossible from behavior. But identifiability is architecture-, activation-, probe- and model-class-dependent. The result does not generalize automatically to large transformers, stochastic systems, inaccessible interfaces or finite black-box query budgets.

## Revised scientific position
The strongest refinement is a four-way separation:
1. **Parameter recovery:** identify weights modulo known symmetries.
2. **Behavioral imitation:** approximate the original input-output function on a declared distribution.
3. **Capability recovery:** regain specified rare, OOD, adversarial and safety-relevant competencies.
4. **Information deletion:** demonstrate that target information is not recoverable under a declared attacker/probe budget.

A system can succeed at one and fail at the others. A replacement can score well on common tasks while losing rare capabilities; it can also appear to forget while a probe or fine-tuning operation recovers the original behavior.

## Proposed architecture refinement: Recoverability Ledger and Capability Re-entry Gate
For each organ, maintain:
- capability specification and held-out challenge set;
- lineage of training data, checkpoints, adapters, generators, teachers, memory, caches and peer traces;
- explicit deletion boundary and surviving information inventory;
- recovery provenance (backup, distillation, retrieval, peer transfer, hypernetwork generation, retraining);
- per-slice utility, calibration, robustness and safety results;
- residual-recoverability probes and common-mode dependency analysis.

A replacement remains quarantined until a blind evaluator validates its declared capability envelope. Unknown provenance or insufficient evidence yields a restricted role, not assumed continuity.

## Decisive experiment
Randomly assign each organ a unique synthetic-but-nontrivial capability and private training corpus. Establish:
- intact reference;
- checkpoint/adapter backup;
- shared-base plus task adapter;
- hypernetwork with task embedding;
- teacher distillation;
- single learner with the same union of surviving evidence;
- peer-assisted recovery from declared survivors;
- retraining from allowed data.

Then delete artifacts factorially: target checkpoint, adapter, unique data, teacher access, task embedding, episodic traces, retrieval/cache copies, and shared hypernetwork/codec. Test common, rare, compositional, OOD, adversarial and safety slices. Include hidden-feature probes, relearning attacks, paraphrase/format shifts and held-out domains. Score parameter similarity only where meaningful; separately score behavior, capability and residual recoverability. Match total compute, tokens, memory, data exposure, bandwidth and verifier budget.

## Falsification
The distinctive regeneration claim is weakened or falsified in the tested regime if peer-assisted recovery:
- does not exceed a single learner with the same surviving evidence and compute;
- only succeeds when hidden copies, teachers, task adapters or original data remain;
- restores common benchmark accuracy but not rare/OOD/safety capabilities;
- cannot distinguish which of two deleted capabilities was present when surviving states are observationally indistinguishable;
- introduces correlated errors from a shared hypernetwork or generator.

No experiment should be interpreted as proof of universal impossibility. It establishes bounds for the declared model class, observation and resource regime.

## Open questions
- What minimum sufficient information is required to reproduce a rare capability to a target fidelity?
- Can a federation distribute that information more robustly than a single checkpoint without increasing common-mode exposure?
- Which summary/compaction operations irreversibly discard information needed for future regeneration?
- Can hypernetwork-generated organs preserve independent fault domains, or does shared DNA recreate shared blind spots?
- How should recovery confidence be calibrated when the original organ is unavailable?

## Conclusion
Current evidence strengthens bounded task-conditioned generation and exposes weaknesses in output-only forgetting tests. It does not establish regeneration of a deleted heterogeneous specialist from peers. The next milestone is a controlled information-survival experiment, not a larger architecture.