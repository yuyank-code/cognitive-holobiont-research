# Pass 66 — Substrate and collective evidence formalization

Let N agents hold private evidence E_i. The required task evidence is E*. Define disclosure D, retrieved evidence R and correctly integrated evidence I. These are distinct sets.

Discovery recall = |D ∩ E*| / |E*|.
Retrieval recall = |R ∩ D_required| / |D_required|.
Integration fidelity = weighted correctness of relations and conclusions formed from R.
End-to-end success depends on all stages and cannot be inferred from message count or retrieval recall alone.

A substrate with fixed top-k retrieval bounds each read to O(k) as N grows, but does not guarantee global coverage: relevant evidence may be omitted by ranking, hidden behind unasked queries, or suppressed by popularity bias.

Let total resource vector be B = (compute, memory, tokens, bytes, latency, information access, verifier budget). Compare systems at matched B, or report Pareto frontiers rather than claiming parity from token counts alone.

For task family T, define Holobiont-specific contribution:
Δ_H(T,B) = U(heterogeneous federation + substrate | T,B) − max[U(single complete-info), U(best-of-K), U(MoE/router), U(substrate-only MAS)].
A positive mean is insufficient: report per-family effects, uncertainty intervals, tail failures and cost-adjusted utility.

Durable work and durable evidence are different. Worker-loss tolerance for completed artifacts does not imply recovery of uncommitted private evidence or a lost specialist capability.
