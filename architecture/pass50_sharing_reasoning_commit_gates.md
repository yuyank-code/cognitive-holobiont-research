# Pass 50 — Architecture update: sharing, reasoning and commit gates

## New modules
1. **Sharing–Reasoning Decomposition (SRD):** telemetry that separately measures evidence discovery, disclosure, integration and conditional reasoning.
2. **Truth-Retention / Error-Correction topology selector:** retains a Pareto set rather than one scalar “best” graph; selection is risk- and task-conditioned.
3. **Evolution Trust Gate:** validates safety, truthfulness, privacy, robustness, fairness and intent fidelity before promoting mutations.
4. **Protocol Commit Gate:** checks task/session state, authority, preconditions, postconditions, idempotency and effect receipts before external effects or authoritative commits.

## Integration with existing Holobiont
CEP owns evidence inventory and elicitation. SRD measures whether CEP actually improves sharing versus reasoning. BDAL and two-plane connective fabric govern latent/typed transport. The Replicated Constitutional Control Plane owns authoritative membership, policy and commit state. The Meta-Organ may propose changes but cannot modify its own evaluator, trust roots or constitutional permissions.

## Operational rule
A fact being transmitted is not a fact being integrated; a fact being integrated is not a correct inference; agreement is not truth; and a syntactically valid response is not a safe external effect.
