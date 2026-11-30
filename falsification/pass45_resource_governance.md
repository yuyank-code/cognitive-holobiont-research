# Falsification Framework — Pass 45: Resource Governance

## Claim A: adaptive organ routing improves useful task progress per resource
**Falsified if:** progress-aware routing does not improve externally verified utility or the quality–cost frontier over static routing, query-level routing, single-model, MoE and best-of-K baselines under the same full resource envelope.

## Claim B: a federation can avoid resource starvation
**Falsified if:** root tasks with valid declared entitlements experience unbounded or materially worse normalized slowdown, or if fairness gains require unacceptable throughput/quality loss.

## Claim C: more spawned organs increase capacity
**Falsified if:** increased child fan-out raises queueing, KV pressure, communication and energy costs without increasing marginal verified progress; or if child spawning multiplies parent entitlement.

## Claim D: resource-aware placement improves deadline goodput
**Falsified if:** global deadline-aware placement does not outperform least-loaded/cache-aware/fastest-instance routing on held-out bursty traces, or its prediction/migration overhead erases the benefit.

## Claim E: a single scalar cost proxy is sufficient
**Falsified if:** token-only or GPU-time-only accounting repeatedly selects routes that are dominated after including model load, memory/KV, network, tools, energy and verification.

## Claim F: the progress predictor is a reliable scheduler signal
**Falsified if:** it is miscalibrated under new tasks, can be gamed by organs, or improves its internal score while verified task utility declines.

## Claim G: fairness and throughput can be optimized independently
**Falsified if:** the proposed controller's fairness gains create material throughput, cache-hit, latency or task-quality regressions under realistic contention.

## Claim H: deadline infeasibility should always cause rejection
**Falsified if:** a safe partial/read-only/degraded mode preserves useful verified work at lower risk/cost than rejection without weakening required safety contracts.

## Claim I: RAOP does not create a new central point of failure
**Falsified if:** loss or compromise of its global scheduler/resource ledger halts all safe work or permits overcommit. The design must use bounded local leases/quotas and fail-safe behavior.

## Required negative controls

- Same compute with one strong model.
- Same information and verifier budget with best-of-K.
- Static router with identical model pool.
- Random/round-robin/least-loaded.
- No fairness control.
- No progress predictor.
- No admission control.
- No physical-state telemetry.
- Token-only cost accounting.
- Child fan-out with no root budget conservation.
- Misleading progress proxy and scheduler prompt injection.
- Cold-start and bursty-arrival traces.

## Acceptance discipline

A result counts as a Holobiont resource advantage only if it improves verified utility, fairness or deadline goodput at a declared end-to-end resource frontier. Improvements in token count alone, scheduler score, average latency, or raw task completion without quality verification are insufficient.