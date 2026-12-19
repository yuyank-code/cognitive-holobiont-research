# Claim–Evidence Matrix Addendum — Pass 64

| Claim | Evidence | Grade | Updated judgement |
|---|---|---|---|
| Heterogeneous latent spaces can be aligned | Lähner & Moeller (2024), PMLR workshop | Bounded positive | Linear alignment works in evaluated settings; no universal shared latent language follows. |
| Alignment isometry is a safe default | Lähner & Moeller (2024) | Contradicted in evaluated settings | Direct linear transformations outperform methods restricted to approximate isometry in their experiments. |
| More diversity improves collective reliability | Wood et al. (2023), JMLR; Abe et al. (2024), TMLR | Conditional / negative evidence | Diversity must trade off against fit; forced predictive diversity can reduce member accuracy enough to harm ensembles. |
| Distillation reliably recreates a teacher | Stanton et al. (2021), NeurIPS | Negative / conditional | Student distributions may diverge; closer teacher matching is not guaranteed to improve generalization. |
| Hypernetworks are generally superior generators | Chauhan et al. (2024), review | Unsupported generalization | Benefits are application-specific; initialization and scaling remain practical issues. |
| Bridge families provide independent recovery paths | No direct demonstration | Speculative | Requires dependency-lineage audit and common-anchor/bridge fault injection. |
| Alternate bridges can be regenerated after shared infrastructure compromise | No direct demonstration | Unproven | Test only with strict removal of compromised anchors, bridge code and evaluator lineage. |

## Claim status discipline
Pass 64 does not overturn Pass 53's finding that correlated model errors matter. It adds a distinct mechanism: shared alignment infrastructure can induce common-mode failure even across otherwise different organs.