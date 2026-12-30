# Claim–Evidence Matrix Addendum — Pass 56 (2026-12-30)

| Claim | New evidence | Evidence class | Revised assessment |
|---|---|---|---|
| An OS-like layer can improve agent coordination | MAS-OS: Memory Manager, Scheduler, Context Allocator; +17.42% average on four evaluated datasets | Findings EMNLP 2026, peer-reviewed | Supported in tested setting; becomes mandatory baseline |
| Post-hoc context repair restores failed long-horizon tasks | Oracle-state intervention recovers <10% of failures in default WebArena configurations | REALM 2026 workshop, peer-reviewed | Strong counter-evidence; context is not the only failure cause |
| Continuous correct state can help long-horizon execution | Oracle state maintained throughout yields +19–38% success in tested configurations | REALM 2026 workshop, peer-reviewed | Promising but privileged-oracle condition; practical approximation unresolved |
| Self-organized agents scale reliably | Agensh reports gains up to 1,024 agents on selected ProgramBench/pandoc tasks | arXiv preprint | Bounded positive result; narrow task/model setting |
| Coordination improves monotonically with agent count | MAS-BENCH shows sharp degradation as agent count grows on distributed sorting | Findings ACL 2026, peer-reviewed | Rejected as a general assumption |
| Hypernetworks can repair forgotten capabilities | HyperRepair repairs fine-tuned models sharing pretrained-backbone lineage | arXiv preprint | Conditional repair supported; deleted heterogeneous-organ regeneration not shown |
| Self-modification can be made safely reversible by ordinary undo | EvoUndo finds 197 improving mutations failing recoverability checks; original repair methods recover 0/197 natural failures | arXiv preprint | Strong warning; recovery witness and counterfactual verification required |
| A federation outperforms conventional OS-style MAS | No direct matched-budget comparison across heterogeneous organs | Unresolved | No Holobiont-specific superiority established |

## Interpretation discipline
Do not compare headline percentages across different tasks, backbones, metrics or budget definitions. The 17.42% MAS-OS result, Agensh scaling curves, oracle-state intervention gains and MAS-BENCH failures are not commensurate. Their value is to define baselines, interventions and failure modes for controlled experiments.
