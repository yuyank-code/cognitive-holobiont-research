# Architecture Specification — Resource-Aware Orchestration Plane (RAOP)

## Purpose

Allocate scarce compute, memory, bandwidth, energy, verification capacity and tool quotas across concurrent heterogeneous specialist organs while maximizing verified useful work, preventing starvation, and preserving safety contracts.

RAOP integrates:
- Pass 37: matched resource frontiers and task-conditioned federation.
- Pass 39: communication bandwidth and latent-transfer cost.
- Pass 41: fault-aware recovery and bounded repair.
- Pass 42: action contracts and graceful degradation.
- Pass 43: replicated constitutional control and authoritative commits.
- Pass 44: migration, model activation and continuity.
- Pass 45: task progress, fairness/admission and physical placement.

## 1. Five components

### 1. Task Progress Router
Inputs:
- versioned workflow state;
- candidate organs and their measured capability profiles;
- independent progress/evidence signals;
- remaining deadline and per-task budget;
- risk, uncertainty and verification requirements.

Candidate actions:
- continue;
- test or verify;
- escalate to a stronger organ;
- reroute to another specialist;
- invoke repair/recovery;
- early-exit after verified completion;
- defer;
- produce safe partial/read-only work;
- abstain/safe pause.

The router estimates marginal verified progress per candidate action. A cheap deterministic gate handles obvious cases; a learned/LLM scheduler is invoked only when useful. The scheduler proposes; it does not authorize actions or commit resource reservations.

### 2. Admission and Fairness Controller
- Treat each root task/user principal as the unit of entitlement.
- Account for all child organs and spawned subagents against the root budget.
- Use weighted service classes declared before execution.
- Measure root-task normalized slowdown and starvation duration.
- Use deadline-aware ordering, minimum guarantees or reserved capacity where justified.
- Apply admission exceptions carefully; avoid turning fairness into cache thrashing.
- Choose queue, defer, partial/read-only, downgrade, or safe pause when capacity is insufficient.

Equal compute for every organ is not a requirement. Fairness is a guard against starvation under declared entitlements, not a substitute for task criticality or safety.

### 3. Physical Placement Scheduler
Track:
- accelerator capability and current load;
- model and adapter residency/loading cost;
- context length and KV-cache demand;
- prefix/cache locality;
- prefill/decode interference;
- model activation readiness;
- network/latent bridge transfer cost;
- dependency critical path and deadline feasibility.

Choose placement and execution order globally enough to account for future urgent work, not only the fastest local choice.

### 4. Runtime Feedback Controller
- Compare predicted versus observed progress and service time.
- Update resource estimates online.
- Detect deadline risk and budget overrun.
- Migrate only under explicit state, cache and external-effect contracts.
- Cancel speculative/duplicated work where safe.
- Trigger autoscaling only when its startup delay and cost can affect the SLO.
- Recompute feasibility after failures or organ replacement.

### 5. Deterministic Resource Ledger
- Maintains per-root budgets, service-class weights, leases and reservations.
- Atomically reserves resource vectors or issues bounded leases.
- Tracks actual usage and releases unused reservations.
- Enforces parent/child budget conservation.
- Uses epochs/fencing from the Replicated Constitutional Control Plane.
- Does not trust an organ's self-reported cost or urgency without telemetry/policy validation.

## 2. Control flow

1. Task arrives; identity, authority, service class, deadline and resource envelope are validated.
2. Admission controller estimates feasibility and atomically reserves an initial budget.
3. Progress router chooses an admissible candidate organ/action.
4. Physical scheduler selects a model instance/accelerator and accounts for load, memory, cache and model activation.
5. Organ executes; all tool effects remain behind Pass 42 contracts.
6. Runtime controller records actual progress, cost, queue delay and evidence.
7. Resource ledger debits the root task and updates virtual queues.
8. Scheduler continues, verifies, escalates, reroutes, defers, degrades or abstains.
9. Completion is committed only after required verification and effect reconciliation.

## 3. Resource accounting

Use a vector, not tokens alone:
- GPU-seconds and accelerator type;
- CPU-seconds;
- host RAM and KV memory;
- model/adapter/bridge loading;
- storage and durable memory;
- network bytes and latency;
- tokens and context;
- joules and financial cost;
- tool/API quotas;
- verifier calls and human approval time.

Every result states which dimensions were directly measured, estimated, or unavailable.

## 4. Service classes

Suggested initial classes (weights must be configured, not assumed):
- **C0 safety/control:** policy checks, fencing, resource ledger, effect gateway.
- **C1 critical interactive:** user-facing tasks with tight deadlines.
- **C2 normal task:** ordinary analysis and multi-step work.
- **C3 background:** long-running research, indexing, consolidation and non-urgent training.
- **C4 speculative:** best-effort exploration and nonessential parallel proposals.

C0 may have reserved minimum capacity. C1–C4 use weighted fair scheduling and deadlines. A task may not self-assign a higher class; class changes require authorized policy.

## 5. Overload behavior

If demand exceeds feasible capacity:
1. preserve C0 and action safety;
2. stop speculative fan-out;
3. queue or defer low-priority tasks;
4. downgrade communication to typed structured messages if latent transfer is expensive/unavailable;
5. use safe partial/read-only outputs where useful;
6. avoid launching work predicted to miss hard deadlines unless partial value is explicitly allowed;
7. abstain/pause when no admissible mode remains.

Never improve throughput by weakening evidence thresholds, authorization, privacy or safety requirements.

## 6. Failure behavior

- Heart loss: local leases expire or are renewed by the replicated control plane; no uncommitted budget can be spent twice.
- Scheduler failure: fall back to deterministic conservative policy.
- Telemetry staleness: widen uncertainty margins, avoid optimistic admission, and fail closed for high-risk actions.
- GPU loss: re-evaluate deadline/cost feasibility and migrate only with valid state/effect continuity.
- Model cold start: include activation latency and memory opportunity cost.
- Ledger partition: only valid authority epochs/leases may spend reserved capacity; minority partitions cannot create new global entitlement.
- Progress predictor compromise: ignore its score, retain deterministic caps and independent verification.

## 7. Required telemetry

Per root task:
- task ID, service class, deadline and authority epoch;
- children and parent budget;
- expected/observed progress;
- candidate organs and routing decisions;
- queue and execution time;
- resource vector and uncertainty;
- verification outcome;
- partial/degraded state;
- migration/cancellation history.

Per organ:
- capability profile and version;
- model/harness/adapter/bridge residency;
- context/KV footprint;
- utilization and queue delay;
- marginal verified progress;
- failure/retry/repair history;
- provenance of resource estimates.

## 8. What RAOP does not claim

- It does not prove that more organs increase intelligence.
- It does not guarantee all deadlines under overload.
- It does not establish universal fair sharing; fairness depends on declared entitlements.
- It does not treat progress predictions as truth.
- It does not replace deterministic authorization, effect contracts or the replicated control plane.
- It does not make the federation energy-autonomous or self-sustaining.