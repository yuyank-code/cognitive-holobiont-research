# Cognitive Holobiont Research — Pass 52
## Regeneration versus reconstruction: what can surviving organs recover after unique capability loss?
**Date:** 2026-12-07

### Treatise question
This pass investigates the Hypernetwork DNA and self-healing claims. The key distinction is between (i) restoring the exact lost weights, (ii) constructing a behaviorally similar replacement, and (iii) recovering a task capability from information retained elsewhere in the federation. These are different targets and must not be conflated.

### New evidence
1. **Knowledge distillation in federated learning: a comprehensive survey** (open-access review, *Discover Computing*, 9 July 2025). It surveys transfer across heterogeneous architectures and non-IID data, including logits, intermediate features, prototypes and data-free generators. It also documents dependence on proxy-data coverage, client/data heterogeneity, privacy leakage, communication and compute overhead. This supports capability transfer as a family of feasible methods, not arbitrary recovery without an information source. https://link.springer.com/article/10.1007/s10791-025-09657-4
2. **FedFree** (NeurIPS 2025, main conference). It uses Gaussian pseudo-data and layer-wise alignment for heterogeneous federated learning, reporting relative accuracy improvements up to 46.3% over its evaluated baselines on CIFAR-10/100. This is a concrete example of data-free cross-model knowledge aggregation, but its guarantees and results are tied to its learning setup and vision benchmarks; Gaussian pseudo-inputs do not magically reveal absent task knowledge. https://papers.nips.cc/paper_files/paper/2025/hash/7644353d580a9e027e0069d6480d971b-Abstract-Conference.html
3. **FedAK** (Scientific Reports, 2026). A semi-supervised one-shot heterogeneous federated-learning framework uses feature-level attention and distillation. The paper's motivation explicitly identifies unresolved joint model/data heterogeneity, reliability weighting and privacy risks in logits or synthetic-data exchange. It is evidence that heterogeneous transfer remains an active engineering problem, not a solved universal interface. https://www.nature.com/articles/s41598-026-52408-8
4. **ReTrace** (ICLR 2026). This reconstruction attack uses residual signals left by machine-unlearning procedures to recover forgotten instances or distributions; the ICLR abstract reports up to 73.1% instance-level recovery in its evaluated settings. This is a security warning as well as a scientific clue: apparent removal or loss of a capability may leave exploitable traces. It does not show that a cleanly erased capability can be recreated from no information. https://proceedings.iclr.cc/paper_files/paper/2026/hash/390add18bf52537f1cff222285e426bd-Abstract-Conference.html
5. **FedTED** (IEEE Transactions on Neural Networks and Learning Systems, 2025) combines twin-branch learning and data-free distillation to address model heterogeneity and personalization. Its results further support transfer through task-relevant outputs/features, while remaining bounded to its evaluated datasets and federation protocol. https://doi.org/10.1109/TNNLS.2024.3405190

### Evidence interpretation
- Distillation transfers behavior represented in teacher outputs/features over a covered input distribution. It cannot be assumed to recover rare behaviors never elicited, represented, retained or otherwise encoded in the surviving system.
- A generator can provide synthetic queries for distillation; if its support misses the lost specialist's rare domain, the replacement may look competent on common tests while failing on the missing tail.
- Shared hypernetworks, common generators and shared datasets can create correlated failure: the same blind spot may be reproduced in every regenerated organ.
- Residual traces after deletion are not evidence of recovery from zero information. They indicate deletion may be incomplete and can create privacy/security exposure.

### Formal distinction
Let C be a target capability, S the surviving federation state, Q the recovery query/test distribution, and R a reconstruction procedure.

Exact parameter recovery asks whether R(S)=W* (up to a declared equivalence). Behavioral recovery asks whether d_Q(R(S), W*) is below a preregistered tolerance. Capability recovery asks whether R(S) meets specified task, robustness, calibration and safety thresholds on Q and held-out Q'.

A necessary information question is whether S retains information about C beyond the permitted public prior and recovery data. If two possible lost capabilities C0 and C1 induce indistinguishable surviving states S under the experiment, no decoder can reliably identify which capability was lost without additional information. The protocol must therefore measure conditional distinguishability, not claim a universal impossibility from parameter count alone.

### Architecture revision
Introduce a **Regeneration Evidence Boundary** between surviving organs and a replacement:
1. Inventory retained sources: checkpoints, adapters, replay data, episodic records, teacher outputs, synthetic generators, latent caches and external datasets.
2. Label each source by provenance, time, permission, integrity and known coverage.
3. Partition recovery tests into common, rare, adversarial, out-of-distribution and safety-critical capability slices.
4. Train a candidate replacement using only explicitly authorized sources.
5. Evaluate it blind against a frozen original reference where available, plus independent task specifications.
6. Test correlated blind spots by varying or removing shared generators, codecs, teachers and datasets.
7. Canary the replacement; do not reintegrate merely because aggregate accuracy passes.

### Decisive experiment
Create specialist A with a controlled rare capability and a four-organ federation. Randomize where the capability's information resides: only in A's weights; in A plus raw replay; in another organ's examples; in a shared adapter/hypernetwork; in compressed episodic memory; or nowhere in surviving components. Remove A completely, including checkpoints and caches, in the strict-erasure condition.

Compare: backup restore; ordinary fine-tuning; teacher distillation; data-free distillation; hypernetwork-generated adapter; peer-assisted training; retrieval/replay reconstruction; and a fresh model with the same public prior. Include a single-model baseline with the union of permitted surviving information.

Measure exact-weight similarity separately from capability retention, rare-slice recall, calibration, robustness, safety, contamination, compute, data volume and recovery time. Use blinded held-out tasks and multiple random seeds. Report capability recovery only relative to a named information condition.

### Falsification criteria
The distinctive peer-regeneration claim is weakened or falsified for a capability class if:
- peer-assisted reconstruction does not outperform fresh initialization or standard distillation under matched information and compute;
- apparent recovery disappears when the surviving organ's hidden replay, cached outputs or shared training data are removed;
- performance is limited to common benchmark cases and fails rare/OOD slices;
- common-mode compromise of the generator or hypernetwork reproduces the original blind spot;
- a single model given the same permitted evidence performs equally well at lower total cost.

### Limitations
The cited evidence is largely federated-learning and model-transfer research, not direct demonstrations of autonomous AI-organ regeneration. No cited result establishes exact reconstruction of arbitrary lost weights, recovery of a capability whose unique information was genuinely erased everywhere, or safe long-horizon regeneration in a self-modifying heterogeneous federation.
