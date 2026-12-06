# Pass 51 — source ledger

## Peer-reviewed
1. Wu et al. (2026), “CIA: Inferring the Communication Topology from LLM-based Multi-Agent Systems,” ACL 2026, pp. 17917–17933. https://aclanthology.org/2026.acl-long.815/ DOI: 10.18653/v1/2026.acl-long.815. Black-box topology inference; reported average AUC 0.87, peak 0.99 in evaluated systems.
2. Gong et al. (2026), “Opacity Is Not Privacy: Information-Constrained Latent Communication for Multi-Agent LLM Systems,” EMNLP 2026, pp. 49695–49717. https://aclanthology.org/2026.emnlp-main.2186/ DOI: 10.18653/2026.emnlp-main.2186. Empirical latent-message and transcript leakage; ICLC reports metric reduction 0.747 to 0.398, not formal DP.
3. “AgentLeak: A Benchmark for Internal-Channel Privacy Leakage in Multi-Agent LLM Systems,” IEEE publication record / arXiv:2602.11510. https://arxiv.org/abs/2602.11510 and https://xplorestaging.ieee.org/document/11569042/. Benchmark covers internal channels; reported 4,979 traces and 1,000 scenarios. Publication metadata and benchmark claims should be checked against final IEEE version before formal citation in a paper.

## Accepted conference preprint / arXiv
4. Wang et al. (2026), “Out of Sight, Not Out of Mind: Unveiling Latent Attack in Latent-based Multi-Agent Systems,” arXiv:2605.28214v2, accepted to EMNLP 2026. https://arxiv.org/abs/2605.28214. Latent interventions and attack-associated effects, especially KV-cache handoffs.
5. Guo et al. (2026), “AgentCIScope: Grounded Contextual Integrity Evaluation for LLM Agents,” arXiv preprint, Microsoft Research page October 2026. https://www.microsoft.com/en-us/research/publication/agentciscope-grounded-contextual-integrity-evaluation-for-llm-agents/. 12 agents, 936 tasks; repeated runs increase leakage in evaluated tasks.

## Evidence-quality notes
- Distinguish per-channel leakage from OR-aggregated any-channel exposure.
- Distinguish empirical leakage scores from differential privacy or cryptographic guarantees.
- CIA evaluates topology inference under a bounded black-box setting; do not generalize its AUC to all topologies.
- AgentCIScope is a benchmark with synthetic/public privacy cases and context-specific constraints; it is not a field deployment prevalence study.
