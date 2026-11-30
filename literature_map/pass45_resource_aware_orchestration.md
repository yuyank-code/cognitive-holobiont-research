# Living Literature Map — Pass 45: Resource-Aware Orchestration

## A. Task-level progress routing and workflow control
- **LLM-as-Scheduler (ACL 2026):** lightweight gate + LLM scheduler for early exit, test, refinement and rerouting. Strong baseline for fixed-workflow overhead reduction.
- **ProgRouter (Findings EMNLP 2026):** online progress-gain prediction, structured + semantic state, budget-aware routing, virtual cost queue. Strong baseline for adaptive model choice within a workflow.
- **MasRouter / CASCADIA:** prior query-level and reactive cascade baselines used by ProgRouter; important comparison points.
- **Open question:** can progress predictors transfer across organ types, task DAGs, modalities, and external tools without domain-specific supervision?

## B. Global admission, fairness and starvation
- **Duru (arXiv:2611.23558):** root-task slowdown relative to ideal processor sharing; cross-layer router/runtime fairness; admission exceptions and autoscaling.
- **Kairos (IEEE ICERA 2026, abstract-level only):** deadline ordering, fair queueing, chunked prefill and memory admission under bursty heterogeneous load.
- **Classical lineage:** processor sharing, generalized fair queueing, deficit round robin, Linux EEVDF/CFS, and Lyapunov drift-plus-penalty.
- **Open question:** what weighted entitlement should a Holobiont root task receive, and how should child organs divide that share without gaming?

## C. Physical placement, goodput and model lifecycle
- **GoodServe (arXiv:2605.16867v2):** global end-to-end deadline goodput, weakest-feasible-instance placement, output-length prediction, runtime migration.
- **Latency-Aware Orchestration (arXiv:2609.03335):** physical execution graph, model activation/load, memory and placement under dynamic heterogeneous GPU state.
- **Open question:** how should a persistent organ's model residency and latent-bridge state be priced against cache locality, memory pressure and critical-path deadlines?

## D. Queueing and capacity control
- **Approximate Queueing Model (arXiv:2609.20957):** state-dependent prefill/decode/KV queueing model and SLO autoscaling.
- **Related foundations:** continuous batching, chunked prefill, prefill/decode disaggregation, Little's law, many-server queueing, stochastic network optimization.
- **Open question:** how should queueing estimates incorporate bursty/correlated root-task arrivals and long-tailed workflow lengths?

## E. Integration with the Cognitive Holobiont
The literature implies three coupled but distinct loops:
1. **Progress loop:** choose the next organ/action based on expected verified marginal progress and remaining task budget.
2. **Fairness/admission loop:** allocate root-task entitlements, avoid starvation, reserve capacity for critical classes, and decide whether to admit, defer or degrade.
3. **Physical runtime loop:** place/activate models, manage KV and cache, order dependencies, migrate or pause work, and autoscale.

The loops must share a deterministic resource ledger and versioned task state, but should not be collapsed into one LLM controller.

## F. Priority research gaps
1. Full resource-frontier comparison of a persistent heterogeneous organ federation against single model, MoE, static router, LAS, ProgRouter, Duru, GoodServe and conventional serving.
2. Root-task fairness under variable subagent fan-out.
3. Joint progress and fairness control under bursty loads.
4. Model-residency and KV-cache opportunity cost for organs with long-lived memory/context.
5. Resource reservation and lease correctness during coordinator failover.
6. Safety of LLM-generated progress signals and scheduler recommendations.
7. Safe partial completion when full deadline feasibility is lost.
8. Energy/accounting boundary that includes CPU, memory, network, model load, storage, tools and verification.
9. Cross-provider API routing where queue telemetry and actual energy are hidden.
10. Scheduling under correlated failures and resource-pool loss.

## Evidence status
- Peer-reviewed workflow-routing evidence: moderate, bounded (ACL 2026; Findings EMNLP 2026).
- Agent-level fairness evidence: promising preprint, with mixed physical/simulated evaluation.
- Global goodput and heterogeneous placement: promising preprint, four-GPU physical testbed plus large-scale routing simulation.
- Holobiont-specific layered scheduler: untested hypothesis.