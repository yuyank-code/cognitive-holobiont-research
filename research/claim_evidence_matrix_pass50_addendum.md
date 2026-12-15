# Pass 50 — claim–evidence matrix addendum

| Claim | Evidence | Status | Limitation / next test |
|---|---|---|---|
| Heterogeneous organs can exchange hidden-state information | Interlat, ACL 2026 | Supported in bounded two-agent tasks | Expand model families, tasks, tools and multi-round settings |
| Latent communication can reduce overhead | Interlat; LatCom; CondenseFlow | Supported in evaluated benchmarks | Reproduce total end-to-end cost, not only token/latency submetrics |
| Cross-agent compression can remove redundancy | LatCom, EMNLP 2026 | Supported in Qwen-4B experiments | Test independent backbones and private-evidence complementarity |
| Dense KV transfer can work without shared receiver context | Chen et al., arXiv:2606.13594 | Preliminary | Narrow family; require independent replication |
| Geometric alignment proves shared information | Contradicted as a general inference by Smith et al., ICML 2025 | Rejected | Measure causal, example-specific transfer directly |
| Latent messages are private because they are opaque | ICLC, EMNLP 2026 | Contradicted | Red-team payloads and multi-round transcripts |
| Latent channels are a universal inter-organ language | No supporting evidence | Speculative | Pair-specific transfer matrix and out-of-family evaluation |
| Latent channels add federation-specific capability | Not established | Open | Compare receiver self-generation, union-of-evidence and matched-compute baselines |
