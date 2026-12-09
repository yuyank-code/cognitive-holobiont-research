# Architecture — Byzantine-Aware Evidence Protocol (BAEP)

## Purpose
Protect epistemic collaboration among specialist organs without pretending that agreement establishes truth.

## Components
1. Typed message envelope: sender/receiver, task, timestamp, nonce, provenance, evidence scope, sensitivity, schema and integrity metadata.
2. Receiver-side evaluation: local challenge and scoring; sender confidence is metadata, never proof.
3. Evidence-preserving filter: retain dissenting evidence when independently verifiable; abstain if scoring is uncertain.
4. Topology policy: select communication graph/protocol according to threat and task; monitor churn and fault-bound assumptions.
5. Independent verification: deterministic tools, source checks, formal validators or a separately governed verifier.
6. Quarantine/reintegration workflow: evidence-based suspicion, limited containment, appeal, clean-room validation, new authority epoch.
7. Deterministic authority plane: commits membership, policy, revocations, budgets and effects; no LLM vote can directly authorize irreversible action.
8. Audit/telemetry: record message lineage, filter decisions, model/prompt versions, verifier outcomes and cost.

## Protocol selection
- Cognitive exchange: selective latent or structured message, subject to Pass 50–51 controls.
- Durable memory: versioned event log and provenance.
- External effects: typed action contract, idempotency key, fencing/epoch and postcondition receipt.
- Authority changes: deterministic replicated protocol.
- Epistemic dispute: multiple evidence paths, receiver scrutiny and abstention.

## Degradation modes
Full peer review; sparse/partitioned communication; trusted-evidence-only mode; read-only/no-side-effects; safe pause. Safety and permission constraints never weaken during degradation.

## Non-goals
BAEP does not guarantee semantic truth, arbitrary Byzantine agreement, privacy against authorized recipients, or recovery from compromise of every trust root.
