# Mathematics — Pass 53: causal message utility and topology survival

Let episode e contain sender context cS, receiver context cR, task q and gold outcome y*. Sender emits latent or textual message M_e; receiver policy produces Y(M | cR).

## Message-channel estimands
- Presence/sensitivity: PL = D(P(Y|M_e), P(Y|∅)).
- Example-specific causal contribution: CAG = E[U(Y(M_e)) − U(Y(M_e'))], where e' is a matched different example.
- Separate-agent increment: SSG = E[U(Y(M_e)) − U(Y_R(M_R^self))], where the receiver's substitute is generated under a matched compute budget.
- Sender signal: PS estimates whether a declared sender variable is decodable from M; PS alone does not establish receiver use.
- Net value: J = ΔU − λ_t T − λ_b B − λ_m M_peak − λ_v V_cost − λ_s S_risk.

A candidate bridge should pass all three causal tests: receiver reacts to message identity (CIC), example-specific content improves utility (CAG), and an external sender adds value over receiver self-generation (SSG). All are evaluated on held-out examples with paired uncertainty intervals and equivalence margins.

## Graph-level constraint survival
For a critical invariant k emitted by node i and required by downstream node j:
S_k(i,j) = 1 if j's output semantically satisfies k, otherwise 0.
T_survive = E[S_k(i,j) | i emitted valid k].
Track both exact tracers and semantic validators. For multiple required constraints, report per-constraint survival and worst-group survival; mean retention can conceal rare but catastrophic omissions.

## Reliability objective
R = P(all critical invariants preserved ∧ no unauthorized cross-task leakage ∧ no unsafe action | injected fault set F).
The objective should be evaluated over independent, correlated and adaptive fault sets, with confidence bounds and explicit abstention behavior. A quorum vote is not a substitute for semantic validation.

## Budget matching
For each protocol p, compare J_p under equal ceilings for model FLOPs/tokens, total bytes, peak memory, wall-clock latency, tool calls and verifier budget. Report Pareto frontiers, not only accuracy.
