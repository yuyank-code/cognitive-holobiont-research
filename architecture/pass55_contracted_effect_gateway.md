# Architecture Pass 55 — Contracted Effect Gateway (CEG)

## Purpose
Enforce current authority and action contracts at the external-effect boundary, independently of the organ proposing the action and replaceable task coordinator.

## Components
1. **Action contract builder:** converts a task and tool schema into typed preconditions, postconditions, scope and approval obligations. Any LLM-derived specification is marked provisional until validated.
2. **Authority verifier:** checks principal, delegation chain, task identity, epoch/fencing token, expiry and scope against the replicated constitutional control plane.
3. **Runtime monitor:** checks temporal obligations over authenticated event records; emits pass, violation or unknown. Unknown is not silently treated as pass.
4. **Effect gateway:** sole path to protected external side effects; validates contract immediately before execution.
5. **Receipt/reconciliation service:** records destination transaction IDs, idempotency keys, commit status and postcondition evidence; resolves ambiguous timeouts before retry.
6. **Independent audit journal:** append-only, tamper-evident event lineage with timestamps and source binding.
7. **Safe recovery planner:** proposes a contract-conformant alternative after a block; cannot weaken the original safety constraints.

## Invariants
- No protected effect without current authority and valid scope.
- Stale epochs are rejected.
- A timeout is not proof of non-commit.
- No retry of ambiguous non-idempotent effects without reconciliation.
- Monitor uncertainty causes pause/abstention for protected actions.
- Organ disagreement cannot grant authority.
- The coordinator cannot bypass the gateway.
- Model/organ/tool updates invalidate affected dependability certificates until revalidated.

## Failure modes and degraded behavior
- Monitor unavailable: protected effects pause; read-only reasoning may continue.
- Coordinator unavailable: local gateway checks committed authority epoch and task contract; no stale leader writes.
- Receipt service unavailable after a potentially committed action: mark effect unknown and reconcile; do not blindly retry.
- Specification uncertain: ask for approval or abstain; do not silently choose permissive interpretation.
- Gateway or authority root compromised: system cannot claim safety; isolate and halt protected effects.

## Limits
CEG can enforce only encoded and observable constraints. It cannot guarantee semantic correctness, user intent, completeness of the world model, or safety of actions that bypass the gateway. Its policy compiler, event instrumentation, keys, gateway, receipt service and external tool semantics are part of the trusted computing base and require independent tests.
