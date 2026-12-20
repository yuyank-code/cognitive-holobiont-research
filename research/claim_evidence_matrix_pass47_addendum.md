# Claim–Evidence Matrix Addendum — Pass 47 (2026-12-20)

| Claim | New evidence | Updated status | Required next test |
|---|---|---|---|
| CH-002: learned latent bridges can communicate useful information | PMLR direct alignment supports selected-space mapping; Interlat/LatentMAS report bounded feasibility; LatentCommBench finds no average benefit over single/text baselines | Technically feasible, system-level utility conditional; confidence in general benefit reduced | Cross-family, cross-modal, receiver-necessity audit with full byte/latency accounting |
| CH-003: latent messages transfer sender-private causal information | LatentCommBench reports frequent content-insensitivity; earlier causal audits remain positive in selected receiver-necessary settings | Partially supported, sharply conditional | True vs deranged vs zero vs self-generated message substitution |
| CH-024: training-free alignment is portable | Direct alignment and relative representations offer candidate transformations; task/architecture dependence remains | Partial, no universal portability | Hold out model families, task domains, and anchor distributions |
| CH-033: bandwidth is not epistemic utility | New benchmark finds very large tensor payloads without corresponding task gain | Strongly supported | Pareto frontier of utility vs bytes, latency, memory, privacy |
| CH-036: evaluate latent channels causally | Zeroing/swapping diagnostics expose content-insensitive effects | Strongly supported | Replicate causal payload tests across models and modalities |
| CH-037: information acquisition is distinct from transport | HiddenBench identifies failure to elicit unshared information; structured protocol helps | Strongly supported | Combine explicit elicitation with latent transfer; measure missing-fact recall |

**Revision note:** Pass 39's “conditionally feasible” remains, but do not infer practical superiority from successful transfer. The strongest default remains explicit, typed, auditable messages; latent channels are experimental options gated by causal and cost evidence.
