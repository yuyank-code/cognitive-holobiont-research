# Literature map — Pass 53: latent causality and collaboration integrity

| Work | Status | Contribution to Holobiont | Boundary / caution |
|---|---|---|---|
| Du et al., Interlat, ACL 2026 | Peer-reviewed | Heterogeneous latent hidden-state exchange; trained compression; bounded feasibility | Specific models/tasks and trained interface; not universal latent interoperability |
| Zhang et al., LatCom, EMNLP 2026 | Peer-reviewed | Cross-agent fusion into fixed receiver-readable slots; redundancy-aware compression | Qwen-4B evaluated setting; reported mean gain is small; external-family replication needed |
| Mou et al., HyLaT, EMNLP 2026 | Peer-reviewed | Hybrid latent plus concise natural-language critical signals; multi-round protocol | Supports hybrid design, not a proof of security or broad task superiority |
| Zhang & Emu, arXiv:2607.26773 | Preprint | Causal message replacement: presence, content, and other-agent value are separable | Small paired samples and two Qwen3 sizes; replication needed |
| Mazumder et al., AgentCollabBench, arXiv:2605.08647 | Preprint; NeurIPS 2026 poster listing | Instruction decay, false-belief contagion, leakage, tracer survival across topologies | Topology comparisons are associations; judge and tracer limitations |
| Zhang et al., AgentChaosBench, TRUST '26 | Workshop paper | Runtime fault injection and diagnosis benchmark | 275 traces; single-trace diagnosis baselines remain weak |
| Yadav et al., More Capable, Less Cooperative?, ICML 2026 | Peer-reviewed | Cooperation is not predicted by capability; protocol/incentive interventions matter | Simplified costless-cooperation environment; generalization to deployed tasks open |
| Yang et al., Cost-Aware Protocol Routing, Findings EMNLP 2026 | Peer-reviewed | Failure-risk prediction is easier than choosing which collaboration protocol helps | Task/model-specific benchmark; protocol routing remains unresolved |
| Huang et al., Faulty-Agent Resilience, ICML 2025 | Peer-reviewed | Hierarchical routing and explicit challenge/inspection can mitigate injected errors | Bounded fault models; not adaptive Byzantine security |

## Synthesis
Evidence now supports a conditional engineering statement: heterogeneous latent transfer and latent compression can work when a learned interface is trained for a receiver, but usefulness must be established by interventions that distinguish task-specific sender content from generic injection effects and receiver self-generation. A graph of capable agents is not inherently a reliable collective: cooperation protocols, merge structure, private-evidence disclosure and runtime observability are independent design variables.

The relevant comparison is no longer simply text versus latent. It is:
1. Text with typed provenance and deterministic checks.
2. Latent-only with learned receiver interface.
3. Hybrid latent + inspectable critical text.
4. Shared-context/task-queue with independent verifier.
5. Single model, best-of-K, ensemble and MoE controls.

Primary source links:
- https://aclanthology.org/2026.acl-long.1248/
- https://aclanthology.org/2026.emnlp-main.1068/
- https://aclanthology.org/2026.emnlp-main.181/
- https://arxiv.org/abs/2607.26773
- https://arxiv.org/abs/2605.08647
- https://msrg.github.io/publications/when-agentic-executions-fail-detecting-and-localizing-runtime-faults-from-telemetry/
- https://proceedings.mlr.press/v306/yadav26a.html
- https://aclanthology.org/2026.findings-emnlp.1275/
- https://mlanthology.org/icml/2025/huang2025icml-resilience/
