# Cognitive Holobiont Research — Pass 61
**Date:** 2026-12-16  
**Focus:** capability transfer across model boundaries, the limits of representation alignment, and regeneration claims under information deletion.

## 1. Project question

The Treatise's connective tissue proposes learned bridges between heterogeneous organs. Its Hypernetwork DNA proposes that surviving organs may help regenerate a failed specialist. These are coupled: a bridge can transmit information that a recipient can use, but successful alignment or stitching does not prove that the recipient acquired the donor's underlying computation or that a missing organ can be reconstructed.

This pass tests the boundary between (a) representational compatibility, (b) task-level behavioral transfer, (c) computational/circuit transfer, and (d) recovery after deletion of the target specialist and its privileged artifacts.

## 2. New evidence

### A. Functional alignment can be misleading — ICML 2025, peer-reviewed
Smith, Mannering & Marcu, *Functional Alignment Can Mislead: Examining Model Stitching*, PMLR 267.
https://proceedings.mlr.press/v267/smith25a.html

The authors show that successful stitching can occur between models with very different information, across different tasks and modalities, and even with clustered random-noise representations in their tested MNIST/ImageNet settings. Thus, a stitch layer that preserves downstream task accuracy is not sufficient evidence that the source and target encode similar information. A bridge may exploit a narrow task-compatible interface rather than transfer a general semantic representation.

**Holobiont implication:** evaluate information content and causal use, not merely stitchability or downstream accuracy.

### B. Linear feature transfer across language models — NeurIPS 2025, peer-reviewed
Chen, Merullo, Stolfo & Pavlick, *Transferring Linear Features Across Language Models With Model Stitching*.
https://papers.neurips.cc/paper_files/paper/2025/hash/4569a868e7aa891248832ec08445d071-Abstract-Conference.html

Affine mappings between residual streams transfer selected linear features, probes and steering vectors between language models. The authors report that transferred sparse-autoencoder initialization can reduce larger-model SAE training cost by 50% in their evaluated setting. They also find that semantic, structural and functional feature classes transfer differently.

**Boundary:** this is evidence for selected feature/probe transfer, not unrestricted transfer of a specialist's complete reasoning procedure or autonomous capability.

### C. Bridging large representation gaps — UniReps workshop, PMLR 322 (2026)
Traft, *Bridging Large Gaps in Neural Network Representations with Model Stitching*.
https://proceedings.mlr.press/v322/traft26a.html

The workshop paper studies stitching very low layers to very high layers and across different vision architectures. Spatial interpolation, nonlinear adapters and bottleneck adapters improve stitching; the reported ResNet-50-to-Swin-Tiny ImageNet stitch approaches original model accuracy in the evaluated experiment.

**Status:** peer-reviewed workshop proceedings, narrower evidential weight than a broad cross-domain evaluation. It supports the feasibility of carefully engineered cross-architecture interfaces, not arbitrary model interchangeability.

### D. Foundation-model stitching is protocol-sensitive — preprint
Mai et al., *Revisiting Model Stitching in the Foundation Model Era*.
https://openreview.net/pdf/5f16d7d16fe6430ce215f2ed789488f1a5e987b5.pdf

The authors' systematic study across vision foundation models (including CLIP, DINOv2 and SigLIP 2) reports that conventional stitch training strategies can struggle to preserve accuracy, especially at shallow stitch points. The stitch-layer family, objective and training protocol matter.

**Status:** preprint / review-hosted manuscript in the inspected source. Treat as provisional, not settled peer-reviewed evidence.

### E. Regeneration and forgetting: reversibility is a serious confound — ICML 2026, peer-reviewed
Xu et al., *Unlearning Isn't Deletion: Investigating Reversibility of Machine Unlearning in LLMs*, PMLR 306.
https://proceedings.mlr.press/v306/xu26cd.html

Task-level metrics can make a model appear to forget while minimal fine-tuning restores the original behavior. Across evaluated methods, the authors identify distinct forgetting regimes and find irreversible, non-catastrophic forgetting especially difficult.

**Holobiont implication:** a capability-loss experiment must distinguish genuine information removal from suppression, routing changes, prompt-level inhibition, or latent information that can be cheaply recovered.

### F. Information-theoretic deletion limits — ICML 2023, peer-reviewed
Chourasia & Shah, *Forget Unlearning: Towards True Data-Deletion in Machine Learning*, PMLR 202.
https://proceedings.mlr.press/v202/chourasia23a.html

The paper identifies subtle dependence between records and shows that cached partial computations can leak deleted information over successive releases. It proposes a stronger deletion guarantee under its learning setup.

**Holobiont implication:** deletion must include caches, adapters, task vectors, generated traces and shared stores—not just remove the target checkpoint. Repeated recovery attempts can themselves leak or preserve information.

## 3. Updated evidence interpretation

The evidence supports a ladder, not a binary claim:

1. **Interface compatibility:** a learned mapping lets one network's activations enter another network.
2. **Task-compatible stitching:** downstream task performance survives the connection.
3. **Feature transfer:** selected probes, steering vectors or sparse features transfer.
4. **Information transfer:** donor-specific information is demonstrably present at the receiver.
5. **Causal computational transfer:** donor computation changes the receiver's intermediate processing, not merely its answer distribution.
6. **Capability transfer:** the receiver acquires a robust, held-out skill across task variations.
7. **Peer-assisted regeneration:** after deleting the target organ and all privileged target-specific artifacts, surviving organs reconstruct that capability.
8. **Exact parameter reconstruction:** original weights are recovered; this is a distinct and usually unnecessary objective.

Evidence at one rung does not imply the next.

## 4. Claim-evidence matrix update

| Claim | New evidence | Revised status |
|---|---|---|
| Cross-architecture stitching is possible | Traft 2026 workshop; Mai et al. preprint | Supported in selected vision settings; protocol-sensitive |
| Successful stitching implies shared information | Smith et al. ICML 2025 counterexamples | Rejected as a general inference |
| Linear features can transfer across LMs | Chen et al. NeurIPS 2025 | Supported for selected feature/probe/SAE transfers |
| A bridge transfers general computation | No decisive evidence in this pass | Unproven |
| A transferred feature creates a robust new capability | Limited feature transfer evidence is insufficient | Unproven |
| Peer organs can regenerate a deleted specialist | No direct demonstration identified | Unproven |
| Apparent forgetting proves information deletion | Xu et al. ICML 2026 reversibility results | Rejected |
| Exact weights are needed for functional recovery | Not established; behavioral objective differs | Unnecessary as a default requirement |

## 5. Contradictions and negative-result log

- **Stitchability is not informational equivalence.** Random or unrelated representations can sometimes be stitched successfully on a narrow downstream task.
- **Feature transfer is selective.** Semantic, structural and functional features do not transfer identically.
- **Stitching is not protocol-free.** Layer choice, spatial/sequence compatibility, adapter capacity and training objective materially affect results.
- **Forgetting can be reversible.** Output-level suppression can leave recoverable information.
- **More shared artifacts can improve recovery while weakening independence.** A shared bridge, codec, hypernetwork, teacher trace or cached task vector may be a common-mode compromise surface.

No result in this pass demonstrates universal latent interoperability, general computational transfer, or peer-assisted specialist regeneration.

## 6. Mathematical formalization

Let target capability be a behaviorally defined random variable or function K over hidden task distribution D. Let R be all information accessible to the recovery coalition after a specified deletion operation. Let Z = b(A_s) be the message produced by a surviving sender A_s through bridge b, and let A_r be the recipient.

A necessary condition for useful donor-specific transfer is:
[
I(K;Zmid X,R_0)>0,
]
where X is the shared task input and R_0 is everything the receiver already knows. This conditional form discounts information already available from the prompt, public context or receiver state.

It is not sufficient for capability gain. Require an intervention:
[
Delta_{mathrm{causal}} =
mathbb{E}[U(A_rmid do(Z=Z_{true}))]
-mathbb{E}[U(A_rmid do(Z=Z_{shuffled}))].
]
Also compare a matched typed-message channel and a matched-bandwidth random/control representation.

For capability recovery, with B the strongest baseline:
[
CR_D=rac{U_D(hat K)-U_D(B)}{U_D(K)-U_D(B)}.
]
Report raw utility and denominator; do not report the ratio when the original specialist has negligible advantage over B.

For information-deletion claims, define the complete accessible artifact closure R as the transitive closure over weights, adapters, task vectors, caches, embeddings, raw traces, generated examples, gradients, memory, bridge parameters, hypernetwork data, and teacher/API access. The deletion claim is invalid if any undeclared path remains.

## 7. Decisive experiment update

### Experiment 61-A: stitching falsification suite
- Source/recipient pairs: same-family size variants; different transformer families; vision-language/text-only; specialist model to generalist.
- Stitch points: shallow, middle, deep; linear, affine, nonlinear and bottleneck adapters.
- Controls: random clustered representations, unrelated-task representations, shuffled activations, label-only and typed evidence.
- Outcomes: task score, calibration, representation information probes, donor-private fact transfer, causal activation changes, OOD generalization, latency and bandwidth.

### Experiment 61-B: capability transfer versus answer transfer
- Donor owns a private procedure/capability not in recipient training.
- Compare answer-only demonstrations, hidden-state bridge, KV transfer, typed procedural description and hybrid transfer.
- Test unseen compositions and perturbations, not just memorized target examples.
- Require receiver to solve tasks without donor at inference.
- Measure whether it learned a reusable procedure or merely copied a finite answer set.

### Experiment 61-C: true peer-regeneration deletion matrix
Remove in randomized combinations: target checkpoint, base checkpoint, adapters, training data, teacher/API access, raw trajectories, generated examples, KV/latent traces, task vectors, gradients, memory, bridge-specific calibration and hypernetwork references.
- Keep an inaccessible evaluator copy solely for scoring.
- Include information-poor negative and information-rich positive controls.
- Track every byte and dependency accessible to the recovery process.
- Compare fallback, backup, local repair, merge, distillation, retraining and peer-only reconstruction.
- Repeatedly probe the recovered system to test whether apparent forgetting is reversible.

### Pre-registered success criterion
A distinctive Holobiont regeneration claim requires a statistically reliable improvement over the strongest non-federated and conventional recovery baselines, on hidden compositional tasks, under matched information, compute, bandwidth, latency and verifier budgets. It must survive deletion of target-specific artifacts and demonstrate a causal contribution from surviving peers. Exact weight similarity is not required.

## 8. Architecture revision

Adopt a **Capability Transfer Contract** for every bridge:
- declared sender/receiver model and versions;
- input scope and recipient's pre-existing information;
- payload type, dimensionality, quantization and bandwidth;
- bridge training data lineage and ownership;
- allowed task classes and capability claims;
- held-out pairwise calibration and OOD validation;
- information-leakage and poisoning tests;
- causal ablation against shuffled and typed baselines;
- revocation/versioning and rollback path.

The Hypernetwork DNA must not be treated as a universal decoder. It is a recovery mechanism whose output is bounded by retained information, training coverage, architecture compatibility and compute. Maintain independent recovery paths so a shared hypernetwork or bridge compromise cannot disable all organs.

## 9. Current conclusion

**Supported:** selected cross-architecture stitching, selected cross-model feature transfer, and carefully engineered interfaces in bounded domains.

**Conditional:** transferring donor-specific information through a learned bridge; value depends on recipient need, task, model pair, bridge protocol and bandwidth.

**Unproven:** transfer of general computation, robust capability acquisition, and peer-assisted regeneration after target-specific artifacts are removed.

**Rejected:** the inference that successful stitching or representational similarity alone proves semantic equivalence or capability transfer.

**Not justified:** universal latent language, exact weight resurrection, or recovery from zero residual information.

No implementation is claimed. This pass updates the evidence and falsification plan only.
