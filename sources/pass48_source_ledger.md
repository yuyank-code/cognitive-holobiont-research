# Source Ledger — Pass 48 (2026-12-21)

1. Li, Yuxuan; Naito, Aoi; Shirado, Hirokazu. **Systematic Failures in Collective Reasoning under Distributed Information in Multi-Agent LLMs.** ICML 2026, PMLR 306:69250–69268. Peer-reviewed. https://proceedings.mlr.press/v306/li26ej.html
   - HiddenBench: 65 Hidden Profile tasks, 15 frontier LLMs, 30.1% multi-agent accuracy under distributed information versus 80.7% for a single agent given complete information; structured elicitation improves collective reasoning.
   - Limitation: benchmark-specific task family; do not interpret as universal multi-agent failure rate.
2. Lee, Haejoon; Yun, Vincent-Daniel; Panagou, Dimitra; Karimireddy, Sai Praneeth. **Robust Multi-Agent LLMs under Byzantine Faults.** EMNLP 2026, pp. 44639–44657. Peer-reviewed. https://aclanthology.org/2026.emnlp-main.1960/
   - SAC: decentralized filter-and-refine; (F+1)-robustness conditions; empirical reduction of Byzantine influence.
   - Limitation: bounded threat model, graph assumptions and benchmark tasks; not a semantic truth oracle.
3. Du, Hongyi et al. **ProtocolBench: Which LLM MultiAgent Protocol to Choose?** ICML 2026, PMLR 306:26649–26695. Peer-reviewed. https://proceedings.mlr.press/v306/du26l.html
   - Protocol choice changes task success, latency, bytes and failure recovery; ProtocolRouter improves fail-storm recovery up to 18.1% versus best single-protocol baseline in reported setting.
   - Limitation: scenario-specific maxima; must reproduce under Holobiont workload and full accounting.
4. Berdoz, Frédéric; Rugli, Leonardo; Wattenhofer, Roger. **Can AI Agents Agree?** arXiv:2603.01213, 2026. Preprint. https://arxiv.org/abs/2603.01213
   - Reports unreliable agreement and liveness loss in a Byzantine consensus game, including benign conditions.
   - Limitation: scalar consensus game, not general semantic task evaluation.
5. Jia, Jin; Deng, Zhiling; Chen, Zhuangbin; Wang, Yingqi; Zheng, Zibin. **MAS-FIRE: Fault Injection and Reliability Evaluation for LLM-Based Multi-Agent Systems.** Public manuscript/preprint, 2026. https://arxiv.org/abs/2602.19843
   - 15 fault types, injection via prompts/rewrites/routing, topology-dependent fault tolerance and reported >40% neutralization in some iterative closed-loop cases.
   - Limitation: accessible manuscript has placeholder venue/DOI metadata; peer-review status not verified.
