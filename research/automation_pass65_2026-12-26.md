# Pass 65 — Redundancy-coded recovery versus capability regeneration
**Date:** 2026-12-26

## Question and scope
This pass investigates a narrower prerequisite to the Treatise's resilience and Hypernetwork-DNA claims: what kinds of redundancy actually let a distributed intelligence continue or recover after an organ/node disappears? It distinguishes (i) execution-state recovery, (ii) inference-time coded redundancy, (iii) replacement of a failed worker by an equivalent surviving worker, and (iv) reconstruction of a lost specialist capability after its unique information is removed. These are not interchangeable.

## New evidence
1. **COIN: Erasure-Coded Neural Network Inference via Fisher Averaging** (Jhunjhunwala, Jali, Joshi & Wang; ISIT 2024, peer-reviewed). Constructs a coded model approximating a linear combination of neural-network outputs using a KL-barycenter formulation and diagonal Fisher information. Experiments on vision datasets report improved decoded accuracy over baselines. This is coded inference over available models, not recovery of a deleted specialist's unique knowledge. [Paper](https://research.ibm.com/publications/erasure-coded-neural-network-inference-via-fisher-averaging).
2. **ReCycle: Resilient Training of Large DNNs using Pipeline Adaptation** (Gandhi et al.; SOSP 2024, peer-reviewed). Re-routes micro-batches from failed workers to functional peers by exploiting parameter replicas in data-parallel groups and pipeline schedule bubbles, avoiding dedicated spare servers in its evaluated distributed-training setting. This is operational redundancy in a coordinated training system, not autonomous heterogeneous-agent regeneration. [Paper/project page](https://mast.stanford.edu/pubs/recycle_resilient_training_of_large_dnns_using_pipeline_adaptation/).
3. **SWIFT: Expedited Failure Recovery for Large-scale DNN Training** (Zhong et al.; IEEE TPDS 2024, peer-reviewed). Uses consistency repair from data-parallel replicas and selective intermediate-data logging/replay when replicas are unavailable; reports faster recovery without final-accuracy degradation in evaluated workloads. The recovered object is training state whose information remains in replicas/logs. [Paper](https://ieeexplore.ieee.org/abstract/document/10601499).
4. **Mitigating Persistent Client Dropout in Asynchronous Decentralized Federated Learning** (Stępka et al.; arXiv preprint, 3 Aug 2025). Reports adaptive client-reconstruction strategies that recover some performance loss under persistent dropout, while explicitly not precisely reconstructing the missing client's data. It is preliminary preprint evidence and uses a federated-learning setting, not LLM organ populations. [Preprint](https://arxiv.org/abs/2508.01807).
5. **Byzantine-Robust Federated Learning: Impact of Client Subsampling and Local Updates** (Allouah et al.; ICML/PMLR 2024, peer-reviewed). Shows robust aggregation depends on subsampling and local-update conditions; increased client sampling has diminishing benefit beyond a threshold, and careless settings can impair convergence. This constrains simplistic “more peers = more resilience” assumptions. [Proceedings](https://proceedings.mlr.press/v235/allouah24a.html).
6. **A Systematic Literature Review of Robust Federated Learning** (Uddin et al.; ACM Computing Surveys 2025, peer-reviewed systematic review of 244 studies). Organizes robustness mechanisms and unresolved issues around adversarial updates, noisy data, privacy, selection and aggregation. It reinforces that robustness is multi-dimensional and defense-specific, not a property conferred by decentralization alone. [Open record](https://hdl.handle.net/2440/153078).

## Evidence interpretation
- Redundancy can reduce downtime or recovery cost when the required state is already replicated, encoded, logged, or otherwise retained. It does not imply that peers can infer information that no surviving channel contains.
- Coded inference can protect an output function under particular model-family, data and decoding assumptions. It is not evidence that a coded model can recreate an arbitrary specialist's internal weights or unique behavioral repertoire.
- Worker substitution and state replay preserve a computation because equivalent state or sufficient execution history exists elsewhere. They should be classified as T0/T1 operational recovery, not T3/T4 regeneration.
- Federated dropout recovery can approximate the contribution of a missing client without reconstructing its private data. This is a potentially useful resilience analogue, but it is weaker than recovering the missing client's unique capability.
- Byzantine robustness is conditional on threat fraction, sampling, heterogeneity and update assumptions. Redundant copies sharing data, code, anchors, evaluators or control roots can fail together.

## Project-claim separation
**Treatise hypothesis:** surviving organs and distributed Hypernetwork DNA can preserve, regenerate or replace damaged capabilities.

**External evidence:** distributed systems and ML infrastructure demonstrate bounded replica-based recovery, replay, pipeline rerouting and coded inference; federated learning demonstrates conditional robustness to dropout and Byzantine updates.

**Inference:** the Holobiont should maintain separate ledgers for (a) capability coverage, (b) retained information, (c) operational replicas/codes, and (d) correlated dependencies. Resilience claims must name the failure model and recovery tier.

**Unresolved:** whether independently trained heterogeneous organs can encode complementary sufficient statistics for one another's capabilities; how much redundancy is needed; and whether peer-derived reconstruction survives deletion of target-specific data, traces, adapters, teacher access, bridge anchors and evaluators.

## Mathematical formalization
Let target capability be a random variable/function (C), and let all surviving artifacts after deletion be (Z). A necessary information condition for recovering (C) to distortion at most (D) is that the surviving information supports a decoder with
\[
\inf_{\hat C(Z)} \mathbb{E}[d(C,\hat C)] \le D.
\]
If the conditional uncertainty (H(C\mid Z)) remains high (or the relevant conditional mutual information (I(C;Z)) is insufficient for the required fidelity), no architecture can guarantee faithful recovery for arbitrary (C). For task behavior, replace exact parameter equality with a held-out behavioral distortion (d_{\mathcal T}); this permits functional equivalence without weight reconstruction, but still requires task-relevant information to survive in (Z).

For (n) recovery paths with failure indicators (F_i), independence cannot be assumed. Estimate joint failure (P(F_1=1,\ldots,F_n=1\mid a)) under explicit common-cause intervention (a), and report conditional co-failure by dependency class. A marginal per-node failure rate is not an adequate system-resilience metric.

## Architecture conclusions
1. Keep the Recovery Surface Ledger from Pass 63 and Bridge Dependency and Alignment Ledger from Pass 64; connect them through a dependency graph that includes replicas, coded models, logs, data lineage, model families, teachers, bridges, anchor sets, validators and signing roots.
2. Label recovery results precisely: **restore**, **repair**, **substitute**, **transfer**, **reconstruct from surviving distributed information**, and **post-deletion recovery**.
3. Use erasure coding/replication for availability where the workload permits, but never describe it as regeneration.
4. Require independent fault-domain diversity for critical recovery paths; model/provider count alone is not independence.
5. Preserve explicit abstention when all surviving paths share a compromised root or cannot establish adequate task fidelity.

## Claim-evidence matrix update
| Claim | Evidence | Status |
|---|---|---|
| Replicas and logs can accelerate recovery of distributed training state | SWIFT (TPDS 2024) | Supported in evaluated infrastructure setting |
| Pipeline rerouting can tolerate worker failures without dedicated spares | ReCycle (SOSP 2024) | Supported in evaluated training setting |
| Coded neural models can approximate combined outputs | COIN (ISIT 2024) | Bounded support; not specialist regeneration |
| Persistent peer dropout can be partly mitigated without exact client reconstruction | Stępka et al. (2025 preprint) | Preliminary, setting-specific |
| More peers/updates always improve Byzantine robustness | Allouah et al. (ICML 2024) | Contradicted as a general claim |
| Deleted heterogeneous organ can be regenerated from surviving peers after unique information is removed | No direct evidence identified in this pass | Unproven |

## Contradictions and negative-results log
- Coded inference papers preserve/approximate functions through structured redundancy; they do not establish recovery of arbitrary lost specialist knowledge.
- Dropout mitigation that recovers aggregate performance while failing to reconstruct client data is evidence for graceful degradation, not exact regeneration.
- Robust aggregation can degrade under client subsampling and non-IID/local-update conditions; redundancy can increase attack surface and correlated influence.
- Replica-based infrastructure recovery depends on replicas/logs. If all copies and sufficient history are deleted, the cited systems do not provide a mechanism for recreating missing information.

## Open questions
1. What is the minimum redundancy overhead for a target capability and a declared failure probability?
2. Can coded redundancy span genuinely heterogeneous model families, or does it require aligned outputs/shared tasks?
3. Which capability components should be replicated (weights, adapters, examples, procedural traces, evaluators, bridge mappings, memory)?
4. Can the system detect that apparently independent recovery paths share a hidden training-data, anchor, evaluator or provider dependency?
5. What fidelity/utility threshold should permit reintegration after substitute or reconstructed behavior?
6. How do privacy and access controls constrain distributed sufficient statistics and recovery traces?

## Falsification criteria
The distinctive recovery claim is weakened or falsified for a declared task family if, under matched storage/compute/bandwidth budgets, peer reconstruction after target-unique artifact deletion fails to outperform a simple fallback or retrieval baseline, collapses under dependency-aware common-cause faults, or cannot meet predeclared behavioral fidelity and safety thresholds. If all successful recovery is attributable to retained checkpoints, target-specific traces, teacher access, shared base weights or privileged bridge/evaluator artifacts, classify it as restore/repair/transfer—not regeneration.

## Experiment backlog
Run the Pass 52 Specialist Destruction Experiment as a factorial study. Add coded-redundancy and replica controls: (A) no redundancy; (B) full checkpoint replica; (C) periodic logs/replay; (D) output-level coded ensemble; (E) distributed task demonstrations; (F) peer-trained recovery model. Cross each with deletion of target weights, adapters, base lineage, private data, teacher/query access, traces, bridge/anchors, evaluator and shared infrastructure. Measure task fidelity, calibration, harmful regressions, recovery time, storage, compute, communication, privacy leakage and common-cause failure. Use sealed tasks and independent evaluators. Do not begin implementation until protocol and resource budgets are preregistered.
