# Architecture Specification — Continuity-Bearing Substrate and Migration Gate

## Purpose

Preserve the Cognitive Holobiont's operational lineage when specialist organs, model backends, harnesses, hosts, memory representations, or interaction surfaces change—without pretending that identical state implies identical behavior.

## 1. Separate persistent substrate from execution

Persistent substrate:
- identity and lineage;
- private durable memory and workflow state;
- versioned executable body, policies, prompts, tool contracts and tests.

Replaceable execution binding:
- model/reasoner;
- harness/orchestrator;
- host/runtime environment;
- interaction surfaces and provider bindings.

Model identity and provider names are execution metadata, not the identity-bearing substrate.

## 2. Continuity dimensions

Track separately:
- lineage continuity;
- evidence/memory continuity;
- behavioral/capability continuity;
- external-effect continuity;
- service continuity.

Never report one composite “identity score” without preserving these dimensions.

## 3. Continuity manifest

Each instance/organ manifest records:
- instance ID, parent lineage and identity version;
- body revision and content hash;
- model/reasoner and harness versions;
- prompt, router, tool schema, policy and capability-map versions;
- event-log watermark and snapshot root;
- memory schema, writer/reader versions, embedder version and index generation;
- pending task IDs, checkpoints, provider cursors and artifact references;
- authority epoch/fencing token;
- effect intents, idempotency keys, destination receipts and unresolved outcomes;
- target capability deltas;
- secret references, not raw credentials.

## 4. Migration state machine

1. Quiesce new work.
2. Fence source authority and classify in-flight tasks.
3. Checkpoint manifest, raw events, projections, task state and effect ledger.
4. Validate hashes, schemas, ancestry, permissions and target provider capabilities.
5. Bind target model/harness/host/providers; rebind credentials.
6. Rehydrate from versioned state and event history.
7. Run mechanical invariants and action-level conformance.
8. Shadow/canary target with bounded authority.
9. Promote target at one explicit commit point; advance epoch.
10. Reconcile ambiguous effects with idempotency receipts; resume tasks.
11. Keep source fenced after promotion; roll back only through a new governed migration.

## 5. Memory architecture

- Raw events and source artifacts are the recoverable evidence layer.
- Curated decisions and typed claims are explicit, provenance-bearing memory.
- Summaries, vector indexes and generated knowledge graphs are versioned projections.
- Every projection records writer, schema, embedder, source watermark and transformation version.
- Re-embed fully when the embedding space changes; do not mix old/new vectors merely because dimensions match.
- Keep privacy, deletion, retention and redaction policies explicit.

## 6. Behavioral qualification

Before a model/harness replacement is promoted, test:
- task capability retention;
- policy compliance under pressure;
- tool-call/action behavior;
- calibration and abstention;
- rare specialist capabilities;
- OOD and adversarial tasks;
- memory retrieval and temporal/contradiction handling;
- regression on hidden historical tasks.

Self-report is not a substitute for action-level evaluation. Sampled anchors are not a guarantee of zero forgetting.

## 7. External-effect gateway

Every non-idempotent action carries a stable operation ID/idempotency key. The destination or an effect broker maintains durable receipts. On timeout:
- query authoritative effect status if reliable;
- retry only with the same key under a documented contract;
- otherwise mark unresolved and fail closed/manual-reconcile for high-risk actions.

A new model/harness must not regenerate a fresh key for an already-dispatched action.

## 8. Integration with existing passes

- Pass 35 Collective State Plane: governs memory admission, propagation, reconciliation, revision, revocation and recovery.
- Pass 41 Fault-Aware Recovery Control Plane: detects/localizes/contains and repairs faults.
- Pass 42 reliability contracts: defines graceful degradation and action constraints.
- Pass 43 Replicated Constitutional Control Plane: commits authoritative membership/policy/task/effect state and fences stale coordinators.
- Pass 44 Migration Gate: preserves state lineage and separately requalifies behavior/effects across replacement.

## What this architecture does not claim

It does not preserve a model's exact behavior across arbitrary replacements, prove consciousness, or guarantee exactly-once effects against destinations that provide no idempotency or reconciliation contract. It establishes an auditable operational migration protocol and explicit behavioral acceptance tests.
