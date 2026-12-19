# Pass 52 — claim–evidence matrix addendum

| Claim | Evidence | Assessment | Boundary |
|---|---|---|---|
| Heterogeneous models can transfer task behavior | FedFree, FedTED, FedAK, FL distillation survey | Supported in bounded tasks | Transfer depends on proxy/query coverage and model/data heterogeneity |
| A surviving federation can reconstruct a removed specialist | No direct demonstration identified in this pass | Unresolved | Must specify what information survives |
| Exact weights can be regenerated from peers | No supporting evidence identified | Unsupported as a general claim | Exact recovery is distinct from functional equivalence |
| Hypernetwork-generated adapters can restore selected capabilities | Related hypernetwork/distillation methods | Plausible, task-dependent | Does not establish recovery of absent unique information |
| Data-free generation removes the need for source information | FedFree and survey show synthetic-query mechanisms | Not supported | Generators embody priors and may omit rare domains |
| Deletion guarantees that knowledge is unrecoverable | ReTrace ICLR 2026 shows residual unlearning traces can permit reconstruction | Contradicted as a universal assumption | Attack-specific results; not proof of recovery after clean erasure |
| Regenerated organs retain safety and calibration | No direct evidence in cited studies | Unresolved | Must be tested independently, especially on rare/OOD cases |

## Required reporting vocabulary
Use “backup restoration,” “behavioral imitation,” “capability transfer,” “capability recovery from retained evidence,” and “recovery after strict erasure” as separate labels. Never report them all as “regeneration.”
