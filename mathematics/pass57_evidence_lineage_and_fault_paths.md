# Pass 57 — Evidence Lineage and Fault-Path Formalization

Let G=(V,E) be a directed communication graph. Each node v is an organ or deterministic service. Each message m has payload x_m, origin o_m, causal lineage L_m, sender s_m, version ν_m, sequence q_m, expiry τ_m and completeness contract C_m.

## Transport admissibility
A_t(m)=IdentityValid(s_m) ∧ EpochValid(ν_m) ∧ Fresh(q_m) ∧ NotExpired(τ_m) ∧ SchemaValid(m) ∧ Complete(m) ∧ DigestValid(m).

This establishes that a message is admissible for evaluation, not that its claims are true.

## Evidence ancestry
For proposition p, let S(p) be the set of evidence items and L(s) the upstream lineage set of evidence item s. Define candidate independent groups by an audited relation ~ind on lineages:
N_ind(p)=|S(p)/~ind|.
The relation is not safely inferred from different sender IDs. Shared sensors, training corpora, retrieval sources, credentials, model families, codecs and memory stores may create dependence.

No generic probability of truth follows from N_ind without calibrated assumptions about source reliability and dependence.

## Surviving evidence path
For fault set F⊂V∪E and proposition p held by source u, define:
R(G,F,p)=1 iff there exists a path from u to an admissible verifier in G\F that preserves the required evidence fields and provenance.
A graph may be edge-connected yet epistemically disconnected if all surviving paths depend on the same compromised upstream source.

## Fault propagation
Let Z_i denote a fault at component i, and Y_j a downstream decision. The relevant risk is not only P(Y_j wrong | Z_i), but also the reachability and lineage of evidence after rerouting. Evaluate causal effects with controlled interventions on source, edge, verifier and topology, not only observational correlation.

## Limits
SAC's graph robustness conditions are protocol-specific. The ECF definitions above are proposed bookkeeping primitives, not a proof of Byzantine consensus, semantic truth, or secure self-healing. A fully compromised trusted root can invalidate every downstream certificate.
