# Source Ledger — Pass 56

## Peer-reviewed
1. Li, Y., Naito, A., Shirado, H. (2026). *Systematic Failures in Collective Reasoning under Distributed Information in Multi-Agent LLMs*. ICML 2026, PMLR 306. https://proceedings.mlr.press/v306/li26ej.html
   - HiddenBench: 65 tasks, 15 frontier models; 30.1% distributed-info multi-agent accuracy vs 80.7% single agent with complete information; structured protocol improves collective reasoning.
2. Yang, C.-H. et al. (2026). *LLMs Can Predict Failure Risk, But Struggle to Predict Which Collaboration Protocol Pays Off*. Findings of EMNLP 2026. https://aclanthology.org/2026.findings-emnlp.1275/
   - 4,181 competition math problems; failure-risk prediction is stronger than protocol-specific value prediction; oracle gaps remain on held-out router evaluations.

## Preprint / research release
3. Li, J. (2026). *Where Does Exactly-Once Live? Model, Harness, and Tool-Contract Effects on Duplicate Side Effects in LLM Agents*. arXiv:2609.29095. https://arxiv.org/abs/2609.29095
   - LIMBO: 25,930 episodes, six services, nine models; late commits and redelivery expose limits of verification-only retries; destination idempotency keys reduce duplicates in evaluated conditions.
4. Microsoft Research publication page for LIMBO (September 2026). https://www.microsoft.com/en-us/research/publication/where-does-exactly-once-live-model-harness-and-tool-contract-effects-on-duplicate-side-effects-in-llm-agents/

## Additional bounded evidence
5. *RO: Reliable Orchestration of LLM Programs via Deterministic-Generative Separation*. IEEE DSN-S 2026. https://ieeexplore.ieee.org/abstract/document/11664677/
   - Available abstract reports orchestration failures across 1,600+ traces and proposes stored typed programs; detailed claims require full-paper inspection/independent replication.
6. *ProtocolBench: Which LLM MultiAgent Protocol to Choose?* ICML 2026, PMLR 306. https://proceedings.mlr.press/v306/du26l.html
   - Protocol choice affects latency, bytes, task success and failure recovery; already catalogued in Pass 54, cited here as a design dependency rather than counted as new evidence.
