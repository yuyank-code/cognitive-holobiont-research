# Claim–Evidence Matrix — Pass 49 Addendum

| Claim | New evidence | Assessment | Remaining test |
|---|---|---|---|
| MAS improves over a single model generally | BenchAgent v2: one workflow improves pooled score; five others regress; task-specific gains can cost more tokens | Contradicted as a universal claim | Replicate across independently trained specialist models and non-token resources |
| Iterative feedback, not agent count, explains some gains | ICML 2026 >4,000 ablations; feedback often more valuable than architecture complexity | Supported in ML-engineering domain | Factorial ablations in other task strata |
| Collaboration improves strong proposals | MASTraceBench finds strong initial proposals often regress during interaction | Mixed/negative | Claim-level synthesis and proposal-preservation controls |
| Communication topology affects information survival | AgentCollabBench listing reports topology effects; accessible summary is secondary/model-written | Provisional | Inspect paper/artifacts; deterministic tracer ground truth |
| Long-horizon collective effort is efficient | AgentWorld CCE best 0.320 | Weak/negative evidence for current systems | Validate causal edges and measure useful work per total cost |
| Heterogeneous organs create unique synergy | No cited result here isolates this under union-of-evidence, best-of-K and matched-total-resource controls | Unresolved | Preregistered Pass 49 experiment |
| Organ identity itself causes contribution | Existing work often confounds identity, evidence ownership, samples and selection | Unresolved | Crossed identity × evidence ownership swaps |
| Federation is more resilient | More replicas may improve availability but add correlated failure and verification costs | Unresolved | Fault-injection Pareto comparison at equal redundancy cost |

## Required evidence labels

- Peer-reviewed: ICML 2026 component ablation study.
- Preprint: BenchAgent v2; MASTraceBench; AgentWorld.
- Conference listing/secondary summary: AgentCollabBench; numerical details provisional until primary artifact inspection.

Do not promote any unresolved row to “established” based on architecture plausibility.
