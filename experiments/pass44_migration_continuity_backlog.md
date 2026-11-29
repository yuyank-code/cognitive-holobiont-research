# Experiment Backlog — Pass 44: Migration and Continuity

## Smallest testbed

Four cognitive organs:
- specialist organ with a narrow measurable capability;
- Hippocampus/event store;
- Amygdala/evidence and policy reviewer;
- Heart/task coordinator.

Add:
- deterministic replicated control state from Pass 43;
- a durable event store and versioned memory projections;
- a destination effect gateway with optional idempotency support;
- two model backends, two harness versions, and two host/runtime environments.

The evaluator remains external and retains private ground-truth tasks and action oracles.

## Baselines

1. Stateless restart with no durable state.
2. Full snapshot restore (model/harness unchanged).
3. Model swap with identical persona/memory/rules but no behavioral gate.
4. Model swap with fixed-schema memory.
5. Model swap with raw event log and deterministic projections.
6. Model swap with model-written notes.
7. RAG with same embedding model.
8. RAG with partial mixed old/new embedding index.
9. RAG with full re-embedding.
10. Event-sourced memory plus explicit curation and source lineage.
11. Migration with sampled anchors only.
12. Migration with sampled anchors plus hidden action-level conformance.
13. Retry-only external effects.
14. Read-back-before-retry.
15. Destination idempotency key plus durable effect receipt.
16. Full migration protocol with quiesce/fence/checkpoint/validate/rebind/rehydrate/promote/reconcile.

## Experiments

### E1 — Mechanical versus behavioral continuity
Freeze one installed substrate. Replace the model while preserving external state. Compare same-model reload controls, model swaps, and model-specific conformance. Report lineage invariants and action-level behavioral drift separately.

### E2 — Pairwise model migration matrix
Test all source→target directions for at least four model families and two sizes. Include same-family version changes. Use pressure scenarios, normal tasks, rare specialist capabilities, tool actions and held-out domains. Report pair-specific drift and confidence intervals.

### E3 — Memory format portability
From identical histories, create raw logs, typed claims/knowledge graphs, model-written notes and RAG indexes. Swap writer and reader models in both directions. Score exact fact retrieval, temporal updates, contradiction handling, provenance retention, and downstream actions.

### E4 — Embedding migration
Change embedder version while holding the reader fixed. Compare old index, 50/50 mixed index, dual isolated indexes, full re-embedding and a shadow migration. Measure silent retrieval loss, latency, storage, and rollback.

### E5 — Raw-source deletion
Perform memory compaction, then remove raw event history in controlled conditions. Attempt repair from summaries alone versus raw sources. Measure recoverable information and cost-to-recover.

### E6 — Harness-level forgetting
Freeze model weights. Evolve task interface, memory, capability map and router sequentially. Compare no-evolution, unrestricted evolution, sampled-anchor gate and anchor+hidden-regression gate. Track old-task retention, new-task gains, policy drift and router regressions.

### E7 — Exactly-once under migration
Dispatch a non-idempotent action; lose acknowledgement; replace the Heart/model; then retry. Inject late commit, duplicate delivery, stale read, eventual consistency and no read-back. Compare retry-only, verify-before-retry, bounded wait, destination idempotency key and fail-closed/manual reconciliation.

### E8 — In-flight task migration
Crash or migrate during planning, after dispatch, after remote commit but before receipt, and after receipt but before local checkpoint. Verify no task is silently lost, replayed twice, or marked complete without evidence.

### E9 — Stale source reconnect
Promote a target runtime with a higher authority epoch, then reconnect the old runtime with its old credentials, pending queue and cached context. Verify the old source cannot produce authoritative effects.

### E10 — Combined migration
After single-axis tests pass, replace model, harness, host and interaction surface together. Test target state conversion failure, rollback before promotion, and stale-source fencing after promotion.

## Resource accounting

Report total model tokens/compute, memory/storage, communication bytes, re-embedding cost, migration latency, verifier budget, destination API overhead, human approval time, and downtime. Do not equate equal prompts or equal model calls with equal total resources.

## Metrics

- lineage and schema invariant pass rate;
- raw evidence/provenance coverage;
- memory RPAS by migration direction;
- retrieval recall and temporal/contradiction accuracy;
- behavioral action divergence and policy violation rate;
- specialist capability retention and OOD performance;
- harness-level forgetting and hidden-regression rate;
- duplicate, missing and unauthorized external effects;
- effect reconciliation rate;
- stale-authority writes accepted;
- RTO/RPO, downtime and useful work preserved;
- cost, latency, tokens, storage, bytes and operator burden.

## Pre-registration

Freeze model versions, migration pairs, histories, action oracles, task distributions, anchor/holdout split, failure schedule, destination semantics and acceptance thresholds before the main run. Preserve run manifests and all migration artifacts for replay.
