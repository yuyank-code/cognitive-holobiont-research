# Experiment Backlog — Pass 43: Control-Plane Continuity

## Smallest testbed

Five cognitive organs:
- Eye: evidence/vision specialist;
- Hand: tool/action specialist;
- Hippocampus: episodic and semantic memory;
- Amygdala: policy/evidence challenge;
- Heart: task-local coordination.

Add a separate deterministic control cluster (initially three replicas for a one-crash majority baseline). Control replicas are not LLM voters. A later five-replica or BFT configuration is a separate treatment.

Use two task classes:
1. Non-side-effecting evidence/reasoning tasks.
2. Tasks with irreversible or non-idempotent external actions.

## Baselines

1. Single Heart with local state and no peer recovery.
2. Single Heart with durable event log and warm peer checkpoint.
3. Gossip-only decentralized control with eventual state.
4. LLM-only Speaker election and parliamentary vote.
5. Raft-like crash-fault replicated control log.
6. PANDA-style local registries and task-local orchestration.
7. Byzantine-tolerant control protocol with explicit threat assumptions.
8. Shared-context/task-queue baseline with transactional state.

Match model calls, compute, communication, storage, tool access, verifier budget, and task information where comparisons concern cognitive utility. Report protocol overhead separately.

## Experiments

### E1 — Coordinator crash at commit boundaries
Kill the active coordinator before proposal, during replication, after quorum commit, and before acknowledgment. Verify that a replacement recovers the last committed index, avoids duplicate effects, and rejects uncommitted state.

### E2 — Split-brain partitions
Inject 3–2, 2–2–1, and asymmetric partitions. Keep the old coordinator alive on the minority side while the majority elects a new coordinator. Reconnect the old coordinator and test stale-epoch rejection.

### E3 — Network delay and false suspicion
Inject delayed messages, asymmetric packet loss, clock skew, and long pauses. Measure false leader removal, election churn, liveness, and safety.

### E4 — Membership changes
Add/remove/replace organs and control replicas while tasks are in flight. Verify quorum intersection and that no old membership can commit after the transition.

### E5 — Genesis trust-root compromise
Compromise one genesis node, rotate keys, revoke certificates, and test whether the trust graph can recover without silently admitting attacker-controlled identities.

### E6 — Authenticated semantic attack
Allow a compromised organ to sign false but well-formed evidence, rewrite a task within its message interface, or delegate to a weak peer. Verify that cryptographic authenticity does not bypass semantic evidence checks.

### E7 — Concurrent memory writes
Two organs read memory version \(v\), then concurrently write incompatible updates and a revocation. Compare serializable transactions, optimistic version checks, append-only evidence with reconciliation, last-write-wins, and CRDT variants.

### E8 — Non-atomic side effects
Dispatch an external action, lose the acknowledgment, replace the coordinator, and retry from a new epoch. Verify idempotency and postcondition checks prevent duplicate effects.

### E9 — Identity continuity audit
Replace the Speaker, Heart, and multiple organs while preserving the control log. Measure operational state recovery, semantic capability loss, memory provenance closure, and the degree to which continuity is merely reconstructed from summaries.

### E10 — LLM consensus versus protocol consensus
Run the same membership/authorization transition with LLM-only voting and deterministic replicated control. Separately test semantic answer aggregation. Do not use semantic answer accuracy as a proxy for protocol safety.

## Metrics

- conflicting committed log entries;
- stale-leader writes accepted;
- duplicate or unauthorized external effects;
- false suspicions and unnecessary elections;
- quorum availability and task aborts;
- time to elect, recover, and reconcile;
- committed-state loss and uncommitted-state leakage;
- semantic task correctness and calibration;
- memory conflicts, revocation closure, and provenance completeness;
- communication bytes, control messages, storage, latency, tokens, and verifier cost.

Pre-register the partition schedule, failure injection, expected quorum assumptions, and pass/fail invariants.
