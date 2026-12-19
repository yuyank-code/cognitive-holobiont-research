# Pass 53 — Claim–Evidence Matrix Addendum
Date: 2026-12-08

| Claim | Evidence | Status | Limitation / test |
|---|---|---|---|
| More model instances make a more reliable committee | Morante & Romero García-Rubio (2026); ICML 2025 correlated errors | Contradicted as universal claim | Measure task-conditional joint errors; exchangeable model is simplifying |
| Different providers guarantee independent errors | ICML 2025 finds correlated errors across providers/architectures | Contradicted | Estimate actual joint failure for selected model/task pair |
| Diversity can reduce shared errors | Shared providers/architectures associated with higher correlation | Partially supported | Test whether chosen diversity changes error overlap |
| Multi-agent workflows recover from local faults | IEEE AES 2026 injects format/logic/tool-call faults | Bounded support | Expand to heterogeneous organs and shared dependencies |
| Correct workers guarantee correct collective result | AES reports catastrophic aggregator-level logic injection in its tested workflow | Contradicted | Independent aggregation path and end-to-end oracle |
| Robust aggregation can reject malicious organs without harming specialists | ACM CSUR 2025 identifies non-IID benign-update outlier problem | Partially supported | Distinguish specialist dissent from compromise |
| Replication eliminates central failure | No evidence; replicas may share software, policy, trust-root and supply-chain faults | Unresolved / overclaim | Inject common faults across replicas/control plane |
| Holobiont has superior fault tolerance | No matched-budget Holobiont experiment yet | Unproven | Four-organ fault-injection pilot vs single, ensemble, MoE, static MAS |

## Evidence-quality notes
Morante & Romero García-Rubio (2026) is an open-access journal article published 4 Nov 2026. Its simplest effective-size result assumes exchangeability and equal competence/correlation; it is not a universal information metric. Kim et al. (ICML 2025) is peer-reviewed and studies >350 models, but not every modality or deployment. Bateman et al. (IEEE eScience 2026) is peer-reviewed; its 194-job hierarchical evaluation motivates but does not settle heterogeneous federation resilience. Uddin et al. (ACM CSUR 2025) reviews 244 studies; federated parameter-update findings are adjacent, not direct LLM-agent evidence.
