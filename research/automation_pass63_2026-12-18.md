# Cognitive Holobiont Research — Pass 63
**Date:** 2026-12-18  
**Focus:** hypernetwork failure, recovery-infrastructure independence, and inherited defects during regeneration.

## 1. Project question
The Treatise's Hypernetwork DNA proposes that surviving organs may generate or reconstruct a failed specialist. Pass 62 established the need to inventory every surviving information-bearing artifact before calling recovery regeneration. This pass investigates a harder dependency: what if the generator, teacher, shared initialization, bridge, or training lineage is itself damaged?

The relevant claim is not simply “a hypernetwork can emit weights.” It is: “a Holobiont can restore a useful specialist when the infrastructure that normally creates, validates, or supervises that specialist is unavailable or compromised.”

## 2. New evidence

### A. Recurrent Knowledge Identification and Fusion for Language Model Continual Learning — ACL 2025, peer-reviewed
Feng et al. propose Recurrent-KIF, using an inner adaptation loop and outer knowledge-fusion loop with dynamic parameter-importance estimates, redundant-knowledge pruning and key-knowledge merging. Experiments cover 770M–13B models on two continual-learning benchmarks.
https://aclanthology.org/2025.acl-long.1328/
**Relevance:** knowledge integration can exploit intermediate training information and reduce forgetting in bounded continual-learning settings. It does not demonstrate recovery of a deleted heterogeneous specialist, nor robustness when the fusion process or its importance estimates are compromised.

### B. SEFE: Superficial and Essential Forgetting Eliminator for Multimodal Continual Instruction Tuning — ICML 2025, peer-reviewed
Chen et al. distinguish superficial forgetting (answer-format/style drift that makes correct knowledge appear unusable) from essential forgetting (factually incorrect content despite acceptable format). Their ASD procedure standardizes style variation; RegLoRA regularizes important low-rank parameters. Results are on multimodal continual instruction-tuning benchmarks.
https://proceedings.mlr.press/v267/chen25n.html
**Relevance:** a recovery test must separate interface/decoding failure from capability loss. A replacement may know the answer but fail the organ contract; conversely, schema-valid output may hide essential knowledge loss.

### C. Building adaptive knowledge bases for evolving continual learning models — npj Artificial Intelligence, 1 Oct 2025, peer-reviewed/open access
Julian, Koh and Bifet introduce CABLE, using task similarity and gradient information to reuse task-specific adapters in evolving knowledge bases, with experiments using CLIP and ResNet18.
https://www.nature.com/articles/s44387-025-00028-4
**Relevance:** modular adapter reuse and task-to-adapter allocation provide a practical baseline for “recomposition.” They support adaptive modular knowledge management, not open-ended generation of missing capabilities.

### D. TKRL: Targeted Knowledge Rectification Learning Against Teacher-Originated Defects in Domain Continual Segmentation — IEEE Journal of Biomedical and Health Informatics, published 21 Jan 2026; issue Aug 2026, peer-reviewed
Zhu et al. explicitly address teacher-originated defects during distillation. Their framework uses probe-augmented class distillation to expose underrepresented features and uncertainty-guided masked reconstruction to correct biases/gaps inherited from an older teacher.
https://pubmed.ncbi.nlm.nih.gov/41564066/
https://doi.org/10.1109/JBHI.2026.3656447
**Relevance:** teacher outputs are not ground truth. A recovering organ can inherit the missing organ's blind spots, a compromised peer's backdoor, or a shared generator's systematic errors. Distillation must include independent probes and external oracles.

### E. Multi-teacher distillation review — Artificial Intelligence Review, 2025
The review identifies practical constraints in multi-teacher knowledge transfer: teacher availability, compute overhead, heterogeneous architectures/tokenizers and the need to reconcile different objectives. It notes pairwise teacher interaction can scale roughly quadratically in teacher count for some methods.
https://link.springer.com/article/10.1007/s10462-025-11423-3
**Relevance:** adding more organs as teachers does not automatically provide independent supervision; teacher coordination and shared biases can increase cost without increasing information.

### F. Hypernetwork limitations — open-access review, 2024
Chauhan et al. survey hypernetworks and discuss target initialization and scaling challenges; generated parameters can inherit poor initialization/optimization behavior.
https://link.springer.com/article/10.1007/s10462-024-10862-8
**Relevance:** parameter generation is conditional on generator architecture, training distribution, conditioning information and target design. It is not a universal inverse of training.

## 3. Evidence interpretation
**Supported in bounded settings:** continual knowledge fusion, adapter reuse, LoRA-based retention, teacher/student transfer, and explicit correction of teacher-originated defects.
**Important negative constraint:** a teacher can transfer defects as well as competence; agreement among correlated teachers does not independently validate a recovered organ.
**Not demonstrated:** recovery of a deleted specialist from heterogeneous peers when target-specific checkpoints, adapters, training data, teacher traces, memory tokens and privileged generator state are removed.
**Treatise hypothesis:** distributed Hypernetwork DNA could reconstruct a missing capability.
**Inference:** the recovery mechanism needs its own fault domains, evidence sources and acceptance tests. Otherwise “self-healing” can recursively reproduce the original defect.

## 4. New architecture: Recovery-Root Independence (RRI)
Represent recovery as a dependency graph, not a single generator call. Nodes include:
- generator weights and conditioning schema;
- target architecture/template and tokenizer;
- teacher organs and their lineage;
- adapters, task vectors, memory tokens and replay traces;
- training/validation data and synthetic-data generators;
- latent bridges/codecs;
- evaluator, safety policy and acceptance oracle;
- optimizer, runtime, registry and signing roots.

For every dependency, record owner, lineage, privilege, version, failure domain, compromise blast radius and whether it is necessary or merely helpful.

A recovery attempt must not be accepted solely by the same dependency family that generated it. Require at least one independent validation path for each critical capability claim. Independence is empirical and threat-model-specific; different model names do not suffice.

## 5. Recovery protocol revision
1. **Diagnose:** classify the failure (crash, drift, corruption, compromise, capability deletion, interface mismatch).
2. **Fence:** revoke the failed organ's write credentials and isolate its artifacts; preserve forensic copies under quarantine.
3. **Inventory:** use Pass 62 Recovery Surface Ledger to identify surviving information.
4. **Select recovery mode:** restore, recompose, retrain/distill, peer-infer, or environmental relearning; report mixed modes explicitly.
5. **Generate candidate:** permit generator/teacher use only under scoped, versioned inputs.
6. **Probe:** use held-out and adversarial probes designed to expose teacher gaps, output-style confusion, spurious shortcuts and inherited backdoors.
7. **Independent validate:** use distinct evidence lineage and a verifier not controlled by the generator's trust domain.
8. **Canary:** shadow-run candidate; compare task-level behavior, calibration, safety and side effects.
9. **Promote or reject:** deterministic signed manifest, rollback target, and revocation of candidate privileges until promotion.
10. **Audit:** record provenance, resources, failure modes and residual capability gap.

## 6. Mathematical formalisation
Let recovery output be \(\hat O = G_\phi(C, T, M)\), where \(G_\phi\) is the generator, C conditioning, T teacher information and M memory/artifacts. Let D be the held-out target task distribution and V an independently governed validation process.

Define capability fidelity:
\[
F(\hat O,O^*)=\mathbb E_{x\sim D}[u(\hat O,x)]-\mathbb E_{x\sim D}[u(O^*,x)].
\]
Report a vector of task quality, calibration, safety, latency and cost rather than one scalar alone.

Let \(R_G,R_T,R_V\) denote generator, teacher and verifier failure events. The critical security term is not just marginal failure, but conditional dependence:
\[
P(R_V\mid R_G\cup R_T),\quad P(R_G\cap R_T),\quad P(R_G\cap R_V).
\]
A nominally independent verifier that shares the generator's data, evaluator, prompt policy or compromised root may have high conditional failure.

For n candidate teachers, count distinct evidence lineages rather than raw votes. If multiple teachers derive from a common source, their outputs are not n independent witnesses.

## 7. Decisive experiment: Recovery Infrastructure Knockout (RIK)
Use a target specialist with a sealed capability suite and deterministic oracle tasks. Train a generator/teacher ecosystem, then run factorial interventions:
- G0: intact generator, teachers, memory and bridges;
- G1: generator unavailable; peers and non-generator artifacts survive;
- G2: generator compromised with a planted systematic defect;
- G3: one teacher compromised;
- G4: all teachers sharing a lineage compromised;
- G5: validation/evaluator compromised;
- G6: shared bridge/codec compromised;
- G7: generator and one shared evidence lineage removed;
- G8: all target-specific artifacts removed; only generic priors and permitted environment remain.

Compare restore, adapter recomposition, single-teacher distillation, multi-teacher distillation, peer-inference, hypernetwork generation, fresh retraining, generalist fallback and abstention. Match total compute, training examples, information access, wall-clock, bandwidth and verifier budget. Use at least three independent seeds and report confidence intervals.

**Primary endpoints:** held-out capability recovery, safety regression, inherited-defect rate, false acceptance, recovery latency and total cost.
**Secondary endpoints:** calibration, task coverage, interface conformance, provenance completeness and post-promotion drift.

Controls:
- randomized task/teacher ownership swaps;
- hidden canary facts known to one organ only;
- clean and poisoned teacher conditions;
- answer-style perturbations to detect superficial forgetting;
- independent oracle and evaluator ablations;
- best-of-K and single-model union-of-information baselines.

## 8. Falsification criteria
The distinctive peer-regeneration claim is weakened or falsified for the tested domain if:
- peer-inference does not beat the strongest prior-only/generalist fallback after target-specific artifacts are removed;
- apparent recovery disappears under answer-style normalization or hidden ownership swaps;
- recovery requires an intact target-specific generator/teacher artifact, showing it is restoration/recomposition rather than peer inference;
- generated candidates reproduce planted teacher defects at rates not materially lower than direct distillation;
- the independent verifier accepts shared-lineage defects at similar rates to the generator;
- benefits vanish under matched compute, data, latency and verifier budgets.

A successful bounded experiment would support only that task family and threat model, not universal regeneration or immortality.

## 9. Conclusion
The Hypernetwork DNA concept remains plausible as a conditional generator and adaptation substrate. New evidence strengthens the need to distinguish capability retention, modular reuse, teacher correction and genuine peer regeneration. The key architectural correction is **recovery-root independence**: the generator, teachers, memory, bridges and validator must not silently share the same failure cause. Self-healing is only as trustworthy as its independent evidence and re-entry gate.
