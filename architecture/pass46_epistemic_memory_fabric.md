# Architecture Note — Pass 46: Epistemic Memory Fabric

## Purpose

The Epistemic Memory Fabric (EMF) is the proposed governed memory layer for the Cognitive Holobiont. It preserves the Treatise's distributed Hippocampus while preventing relevance, truth, recency, authorization, provenance, and causal use from collapsing into one score.

## Components

1. **Append-only evidence/event store:** immutable source events, observations, tool receipts, and original artifacts.
2. **Claim graph:** atomic claims and typed edges: supports, contradicts, supersedes, derived-from, used-by, and same-entity-as.
3. **Temporal resolver:** event time, observation time, and valid-time intervals; historical facts remain queryable.
4. **Admissibility gate:** deterministic principal, purpose, scope, lifecycle, and action-risk checks before content enters an organ's context.
5. **Constraint resolver:** must-link/cannot-link checks; emits a safe set or an obstruction certificate.
6. **Retrieval/ranking layer:** relevance ranking only among admissible, temporally appropriate candidates.
7. **Provenance and exposure ledger:** exact memory IDs, source ancestry, writer identity/epoch, and what was exposed to which organ.
8. **Causal audit service:** incident-time source substitution, ablation, and replay; not assumed to be a reliable online detector until validated.

## Write path

Raw event -> identity/scope check -> atomic claim proposal -> typed relation detection -> constraint check -> append-only commit -> asynchronous derived projections.

Contradiction analysis must not be starved by a semantic deduplication gate. A likely contradiction should enter relation analysis before any near-duplicate rejection decision.

## Read path

Resolve principal and purpose -> authorize before content exposure -> temporal filtering -> constraint repair -> relevance ranking -> provenance packet -> prompt exposure log -> action/answer gate.

If a memory is relevant but inadmissible, it is not passed to the model. If the required evidence set cannot be made safe, return an obstruction or abstain.

## Authority boundaries

- Specialist organs may propose observations, claims, relations, and summaries.
- The Hippocampus stores evidence and versioned derived state.
- The Amygdala/control plane owns access policy, revocation, and privileged scope transitions.
- Deterministic validators enforce authorization and pairwise constraints.
- The Heart routes queries but cannot override a denial.
- The Meta-Organ may propose schema or resolver changes only through the governed change process.

## Key invariant

No transformation—summary, embedding, latent bridge, migration, or cache—may silently broaden source permissions, erase required lineage, or convert an assertion into a verified fact.
