# Experiment Backlog — Pass 45: Resource-Aware Orchestration

## Objective

Test whether a layered Resource-Aware Orchestration Plane (RAOP) improves verified task utility, deadline goodput, fairness and cost over strong routing and serving baselines in a persistent heterogeneous organ federation.

## Minimal testbed

- Four to six organs with different model sizes, measured capabilities and service profiles.
- At least three root tasks running concurrently.
- A mix of sequential and parallel task DAGs.
- At least two resource pools or heterogeneous GPU/accelerator profiles; alternatively use a calibrated serving simulator plus physical validation.
- Durable task/budget ledger with atomic reservations and parent/child budget conservation.
- Independent verifiers for code, math, retrieval/evidence and action contracts.
- Versioned memory and communication accounting from earlier passes.

## Baselines

1. Single strong model with the full task context.
2. Single small model with tool/verifier loop.
3. Static capability router.
4. Round-robin and least-loaded routing.
5. Fixed multi-agent workflow.
6. Best-of-K/ensemble with same total compute.
7. LAS-style lightweight gate + conditional workflow scheduler.
8. ProgRouter-style progress-aware online model routing.
9. GoodServe-style deadline-aware placement and admission.
10. Duru-style root-task slowdown fairness and cross-layer scheduling.
11. Latency-aware physical workflow scheduler.
12. Combined RAOP with deterministic resource ledger.

All comparisons must use the same task stream, available organ/model set, information, verifier budget, hardware pool, deadline distribution and declared resource envelope.

## Experiments

### E1 — Logical routing versus physical placement
Hold the logical task DAG and organ choices fixed. Compare static placement, least-loaded, cache-affine, deadline-aware and prediction-guided physical placement. Measure model-load time, KV/cache use, transfer bytes, makespan, p95/p99 latency and verified completion.

### E2 — Progress-aware organ activation
For each workflow state, compare static routing, query-level routing, progress-aware routing and an LLM-only scheduler. Use external verifier feedback where possible. Include no-feedback research tasks and misleading proxy-progress signals.

### E3 — Root-task fairness under subagent fan-out
Give several root tasks identical declared service classes. Randomize each task's child fan-out (1, 2, 4, 8). Compare request-level fairness with root-task weighted fairness. Verify that spawning children does not multiply a root task's entitlement.

### E4 — Starvation and long-context interference
Mix short urgent tasks with long-context research tasks that retain large KV caches. Compare FCFS, cache-aware, slowdown-aware, deadline-aware and combined scheduling. Measure p99 root-task slowdown, KV hit rate, throughput, and starvation duration.

### E5 — Admission and safe degradation
Overload the system with bursts. Compare admit-all, queue-only, reject-if-infeasible, lower-tier fallback, safe partial/read-only mode and priority-based admission. Measure SLO goodput, useful partial work, false rejection, resource waste and safety violations.

### E6 — Cost vector ablation
Run with token-only accounting, token+GPU time, energy, memory/KV, network, model-load, tool and verifier costs. Identify when scalar token accounting reverses a routing choice.

### E7 — Cold-start and model-residency churn
Vary organ/model cold starts, adapter loading, latent-bridge loading and model migration. Compare keeping hot models resident, just-in-time activation and deadline-aware activation. Include the memory opportunity cost of residency.

### E8 — Burst and correlated arrivals
Replay production-like traces and synthetic burst patterns. Compare Poisson assumptions with heavy-tailed, self-exciting or correlated arrivals. Measure queue-model calibration near saturation.

### E9 — Fairness versus throughput frontier
Sweep service-class weights, starvation thresholds, admission exceptions and reserved capacity. Report Pareto frontiers rather than one chosen operating point.

### E10 — Scheduler compromise and gaming
Let an organ exaggerate progress, underreport estimated cost, spawn excessive children, claim urgent priority, or generate misleading completion markers. Verify deterministic caps, root-task accounting and independent progress evaluation.

### E11 — Failure during resource reservation
Crash Heart/coordinator after reservation but before dispatch, after dispatch but before debit, and after completion but before receipt. Test lease expiry, fencing, duplicate reservation and budget reconciliation.

### E12 — Resource-aware degraded mode
Remove one GPU, model backend, network link, verifier or specialist. Compare normal scheduling, re-routing, queueing, partial/read-only mode and safe pause. Measure useful work preserved without violating contracts.

## Metrics

- Verified quality and task completion.
- SLO goodput and violation rate.
- p50/p95/p99 end-to-end latency and makespan.
- Root-task normalized slowdown, p99/p50 disparity, starvation time.
- Per-organ utilization, queue time and marginal verified progress.
- Tokens, GPU-seconds, CPU, RAM/KV, storage, network bytes, energy, dollars, tool quota, verifier calls.
- Model-load, activation and cache hit/miss cost.
- Budget overrun and duplicate reservation count.
- Partial completion and safe-abstention rate.
- Scheduler overhead, warm-up cost, prediction calibration and OOD routing error.

## Pre-registration

Freeze the task stream, root-task entitlements, resource capacities, model/organ candidates, deadline classes, verifier oracle, cost accounting boundary, queue policy, failure schedule and acceptance thresholds before the main experiment. Use held-out workload traces and task families. Report warm-up and steady-state results separately.

## Decision rules

- If a static capability router matches RAOP on verified utility and full resource frontier, prefer the static router.
- If progress scores improve but verified completion does not, reject the proxy as a routing objective.
- If fairness gains come only from lowering total throughput or weakening quality thresholds, report the trade-off; do not claim a free improvement.
- If child fan-out increases a root task's resource entitlement, the scheduler fails the anti-gaming contract.
- If no safe partial mode exists for an infeasible deadline, defer or abstain rather than silently weaken evidence requirements.
- If a resource dimension is not measured, do not claim full matched-budget superiority.