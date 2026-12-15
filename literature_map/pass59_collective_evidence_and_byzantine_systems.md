# Literature Map — Pass 59

## Distributed information / collective reasoning
- HiddenBench (ICML 2026): directly isolates hidden-profile information pooling; major gap between multi-agent distributed evidence and one agent with complete information.
- Elicit–Synthesize–Commit (Pass 56): prior project architecture; HiddenBench strengthens the need for explicit evidence elicitation.

## Byzantine resilience
- SAC (EMNLP 2026): peer-to-peer local filtering/refinement with graph robustness conditions.
- Scientific Reports 2026 persuasion study: evidence that one convincing adversary can influence peers and defeat majority voting in tested systems.
- CP-WBFT (AAAI 2026; prior pass): confidence-probe weighted consensus, bounded experimental result.

## Failure analysis and debate dynamics
- MAST / MAST-Data (NeurIPS 2025): 14 failure modes, 1,600+ traces.
- Problem Drift (EACL Findings 2026): multi-round debate can drift from task.
- Talk Isn't Always Cheap (2025 preprint): heterogeneous debate can degrade accuracy.
- Should we be going MAD? (ICML 2024): debate does not reliably beat self-consistency/ensembling without protocol tuning.

## Synthesis
The strongest current direction is not unrestricted debate. It is provenance-aware evidence elicitation, local message validation, preserved dissent, selective challenge and independent verification. A latent channel remains an empirical option, not an assumed superior communication substrate.
