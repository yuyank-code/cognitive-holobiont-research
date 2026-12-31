# Pass 66 — Contradictions and open problems

## Contradictions
1. Agensh reports scaling gains on selected software tasks; MAS-BENCH reports sharp failure under scaling on distributed sorting. Task structure and coordination protocol likely moderate outcomes.
2. ScaleMAS reports bounded-retrieval substrate gains; Silo-Bench finds information acquisition can succeed while synthesis fails. Retrieval and integration must be measured separately.
3. AgentWebBench finds decentralized coordination often lags centralized retrieval where corpus access is restricted, but can outperform on some QA tasks.
4. HiddenBench's complete-information single-agent advantage challenges claims that distribution itself creates collective intelligence.
5. ProtocolBench finds protocol-specific reliability/latency differences; no single protocol should be presumed optimal.

## Open problems
- Does citation-frequency ranking amplify correlated or adversarial misinformation?
- Can evidence inventory and targeted elicitation close HiddenBench's gap under equal budgets?
- How does bounded top-k retrieval affect rare but decisive evidence?
- Can a substrate remain available during partitions without creating split-brain commits?
- Does specialist heterogeneity add value beyond same-model parallelism?
- What is the independent verifier budget required to prevent plausible but false synthesis?
- Which task families justify decentralization versus central retrieval?
