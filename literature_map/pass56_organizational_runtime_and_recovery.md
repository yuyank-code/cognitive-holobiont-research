# Literature Map — Pass 56: Organizational Runtime and Recovery

## Organizational operating systems
- Kang et al., **Collaborative OS of Multi-Agent Systems (MAS-OS)**, Findings EMNLP 2026. Memory manager, scheduler, context allocator; peer-reviewed. https://aclanthology.org/2026.findings-emnlp.1716/
- Zhan et al., **Agensh: Scaling Organizational Intelligence to 1,024 Agents**, September 2026. Self-organized asynchronous workers and shared workspace/context; arXiv preprint. https://www.microsoft.com/en-us/research/publication/agensh-scaling-organizational-intelligence-to-1024-agents/
- Yang et al., **When 20 Agents Fail to Sort**, Findings ACL 2026. Distributed-sorting coordination failures and CAMOC mitigation; peer-reviewed. https://aclanthology.org/2026.findings-acl.1698/

- Microsoft, **Agensh 1.6 release notes**, 29 December 2026. Project release broadens the harness/skill to general tasks and multiple coding-agent backends; vendor-maintained release information, not independent peer-reviewed validation. https://github.com/microsoft/Agensh

## State continuity and causal failure diagnosis
- Jia et al., **Causal Decomposition of LLM Agent Failure via Oracle-State Intervention**, REALM 2026. Post-failure oracle state restores <10% of failures in tested WebArena configurations; continuous oracle state improves success 19–38%; peer-reviewed workshop paper. https://aclanthology.org/2026.realm-1.6/

## Safe self-modification and recovery
- Sah et al., **EvoUndo: Recoverability-Constrained Self-Evolution for LLM Agent Harnesses**, August 2026. Counterfactual recoverability witnesses for harness mutations; arXiv preprint. https://arxiv.org/abs/2608.28363
- Tang et al., **HyperRepair: Recovering Forgotten General Capabilities of Fine-Tuned Language Models**, October 2026. Hypernetwork-generated repair side nets under shared pretrained-backbone lineage; arXiv preprint. https://arxiv.org/abs/2610.41147

## Relationship to prior Holobiont passes
- Pass 54: collaborative memory scope/provenance and private evidence.
- Pass 55: information discovery, distributed computation, memory-in-action and Byzantine resilience.
- Pass 56: adds the runtime OS, continuous validated state, scheduler/context allocation, counterfactual mutation recovery and a scale-dependent task topology.
