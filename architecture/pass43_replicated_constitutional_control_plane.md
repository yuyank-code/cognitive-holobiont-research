# Architecture Specification — Replicated Constitutional Control Plane

## Purpose

Make coordinators replaceable without allowing competing authorities, stale leaders, or inconsistent shared state. Preserve local autonomy of specialist organs while providing a formal mechanism for authoritative system transitions.

## Two-plane design

### Cognitive plane
- Specialist organs maintain local models, memories, evidence, and hypotheses.
- They may disagree and submit competing plans.
- Task-local coordinators can use star, chain, mesh, or peer-to-peer collaboration.
- Local inference may continue during a partition, but its outputs are provisional unless committed.

### Constitutional control plane
A replicated state machine maintains:
- membership, public-key versions, and capability registry;
- coordinator terms/epochs;
- policy and authorization versions;
- task commit log;
- authoritative memory roots and revocation events;
- Meta-Organ change approvals and rollback references;
- external effect ledger and idempotency records.

LLMs can propose control transitions but cannot determine commit status through free-form consensus.

## Coordinator lifecycle

1. A task is submitted to an entrypoint.
2. A task coordinator is selected under the current membership/configuration.
3. The coordinator receives a monotonically increasing term/epoch.
4. Proposals are validated against policy, scope, resource, and task preconditions.
5. Critical state transitions are committed through the replicated log.
6. Side-effect gateways validate current epoch, authorization, preconditions, and idempotency before acting.
7. If the coordinator fails, a replacement is elected and recovers the committed log prefix.
8. The old coordinator is fenced; stale epochs are rejected.

## Partition policy

- Quorum side: may commit authoritative state.
- Minority side: may reason locally, gather evidence, and emit provisional read-only results.
- No-quorum side: cannot commit membership, policy, memory revocation, Meta-Organ changes, or irreversible external actions.
- Reconnection: merge provisional observations by provenance/version; do not merge competing committed logs as if both were authoritative.

## State consistency classes

| Data | Consistency policy |
|---|---|
| Membership, policy, terms, task commits, revocations | Strong/quorum committed |
| Irreversible external effects | Fenced, idempotent, postcondition-checked |
| Shared factual memory | Versioned, provenance-aware, conflict-checked |
| Local episodic observations | Local-first, eventually reconciled |
| Telemetry and non-authoritative summaries | Eventual/streaming |

## Trust dimensions

Do not use one scalar “trust score” for all purposes. Track identity, authorization, liveness, capability, semantic reliability, and operational reliability separately.

## Failure behavior

- Heart failure: elect a new task coordinator from committed state.
- Control replica crash: continue if a valid quorum remains; otherwise pause critical commits.
- Network partition: minority cannot commit critical state.
- Malicious organ: preserve signed trace, quarantine or restrict its task permissions, and validate its claims independently.
- Compromised trust root: halt trust expansion under that root, revoke/rotate keys through a governed recovery path, and require independent re-certification.
- Auditor failure: do not silently treat unaudited semantic claims as trusted; use an independent auditor or pause high-risk actions.

## What this architecture does not claim

It does not create a conscious self, guarantee global availability through arbitrary partitions, or make signed messages truthful. It establishes operational continuity and safety properties under explicit distributed-systems assumptions.
