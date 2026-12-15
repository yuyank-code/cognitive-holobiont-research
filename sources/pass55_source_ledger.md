# Pass 55 — source ledger

1. Kekatos et al., “Formal Runtime Verification for Tool-Using LLM Agents: An Offline Same-Benchmark Study on AgentDojo and STAC,” ACM conference paper, 14 Nov 2026. DOI: https://doi.org/10.1145/3847353.3847499. Preprint: https://arxiv.org/abs/2610.09793. Peer-reviewed publication; offline replay of existing benchmark traces. Main caveat: trace schemas omit approvals/timestamps and generic rules have benign false positives.
2. Batole, Khomh & Rajan, “RefineAct: Automatic Runtime Verification of LLM Agent Actions,” ASE 2026. https://lab-design.github.io/papers/ASE-26/. Conference paper; 144 ToolEmu tasks, five domains. Main caveat: bounded benchmark and fallible intent formalization.
3. “SOTERIA: Formally Verified Planning with Runtime Enforcement for Safe LLM Agents,” NeurIPS 2026. https://only.rs/assets/papers/neurips26-soteria.pdf. Formal plan + runtime enforcement. Guarantees are conditional on specifications/contracts and modeled state.
4. Dantas et al., “Toward Safe LLM Agents: A Survey of Specification, Verification, and Enforcement,” 2026 preprint. https://arxiv.org/abs/2608.14590. Systematic review of 38 studies; most principal evidence claims rated very low certainty.
5. “Runtime Dependability Certificates for Modular Multi-Agent Production Systems,” IEEE CASE 2026. DOI: https://doi.org/10.1109/CASE69030.2026.11704118. Laboratory case study; runtime certificate revocation when assumptions change.

Source classifications are not interchangeable: ACM/ASE/NeurIPS/IEEE papers are treated as peer-reviewed proceedings; the survey remains a preprint. No vendor marketing claims used.
