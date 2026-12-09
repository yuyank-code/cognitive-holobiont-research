# Pass 54 — claim/evidence matrix addendum

| Claim | Evidence | Status | Boundary |
|---|---|---|---|
| Receiver-side evaluation can reduce influence of Byzantine peers | SAC, EMNLP 2026 | Supported in bounded settings | n=7/9, one adversarial behavior, single-turn |
| Graph structure affects resistance to local Byzantine influence | SAC, EMNLP 2026 | Supported under formal assumptions | Does not prove semantic truth or dynamic topology safety |
| Self-reported confidence is unsafe as sole trust signal | SAC comparison and prior CP-WBFT critique | Supported | Receiver-side LLM evaluator can itself be wrong |
| Protocol choice affects latency, overhead and failure recovery | ProtocolBench, ICML 2026 | Peer-reviewed support | Scenario-specific results; not a universal best protocol |
| Closed-loop topologies can recover from some semantic faults | MAS-FIRE, 2026 preprint | Preliminary support | Three architectures; benchmark-specific |
| Protecting workers alone ensures workflow resilience | AES aggregator injection | Contradicted in tested workflow | One hierarchical numerical workflow |
| Majority vote guarantees truth | SAC threat model + prior correlated-error evidence | Unsupported | Shared blind spots and evaluator compromise remain |
| Byzantine consensus can safely govern external actions | No supporting evidence here | Unproven | Requires deterministic authority, fencing and effect contracts |
| LLM agents can safely quarantine peers from disagreement alone | Robust FL heterogeneity critique + SAC limitations | Rejected as design rule | Specialist minority may be correct |

## Evidence classification
- Original Treatise: immune organs, quarantine, consensus and resilience are design hypotheses.
- External evidence: bounded SAC/graph robustness, protocol benchmarking and fault injection.
- Inference: separate epistemic collaboration from deterministic authority; evaluate infection and false-quarantine together.
- Unresolved: multi-turn, tool-using, heterogeneous organ federation under adaptive adversaries and compromised verifiers.
