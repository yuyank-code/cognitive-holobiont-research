# Architecture — Elicit–Synthesize–Commit (ESC)

## Purpose
ESC is a proposed protocol for the Cognitive Holobiont that separates (1) discovering distributed private evidence, (2) synthesizing claims, and (3) committing external effects.

## Stage 1: Elicit
Each organ publishes a minimal typed evidence inventory, not unrestricted memory:
- proposition/topic identifiers;
- evidence availability status (held, inferred, unavailable, not checked);
- sensitivity and access scope;
- source provenance and time validity;
- uncertainty and known limitations.

The coordinator asks targeted questions for uncovered decision-relevant propositions. An inventory is a claim by an organ, not proof that its contents are true or complete. Random audits and adversarial withholding tests are required.

## Stage 2: Synthesize
The system builds a proposition/evidence coverage ledger. It records support, contradiction, source ancestry, independence, unresolved status and dissent. A proposition is not “verified” merely because several descendants repeat the same source.

Latent communication is optional and pair-specific; it must beat structured evidence messages and receiver self-generation under matched costs. Sensitive payloads are minimized.

## Stage 3: Commit
The resulting action is represented as a typed contract containing:
- root task and principal;
- initiating organ and delegation chain;
- authority/policy epoch and expiry;
- action, arguments, preconditions and postconditions;
- budget and approval evidence;
- destination idempotency key or transaction identifier;
- correlation ID and expected durable receipt.

The Contracted Effect Gateway remains the only path for protected external writes. Destination-side idempotency/transaction semantics are preferred. Ambiguous timeout becomes UNKNOWN/PENDING, never presumed failure.

## Stage 4: Reconcile
A durable receipt or authoritative operation lookup determines whether the effect committed. If the destination offers no reliable idempotency or reconciliation, the system must expose the duplicate-versus-omission tradeoff and choose a policy consistent with the action's risk; it must not claim exactly-once.

## Degraded behavior
- Missing evidence: request targeted evidence or abstain.
- Contradictory evidence: preserve both and escalate independent verification.
- Coordinator failure: replace coordinator using versioned task state; stale coordinator tokens cannot commit.
- Tool acknowledgement loss: reconcile by operation key; do not blind retry.
- Destination lacks safe semantics: pause irreversible action or require human authorization.
