# Pass 55 — contradictions, negative results and open problems

## Negative / limiting evidence
1. MFOTL generic obligations flag a substantial benign fraction (29.3%) in the evaluated corpora. The authors attribute this to missing timestamps and approvals, which make temporal policies less discriminating.
2. Provenance checks are attackable if provenance is not bound to the actual lookup event; a planted line defeats naive provenance checks in 94–99% of runs it would otherwise flag in the reported experiment.
3. RefineAct's task specification is derived from natural-language intent. A wrong or incomplete formalization can be enforced perfectly and still produce the wrong outcome.
4. Safe-agent survey reports that formal specification translation is unreliable in one PDDL benchmark and that aggressive blocking can collapse safe-and-correct completion: verifier tax is real.
5. Runtime verification covers properties represented in the trace. Missing events, unobservable state, latent payload semantics and compromised instrumentation remain blind spots.
6. Runtime certificates can become stale when model, tool, resource or environment assumptions change; continuous revocation is necessary but depends on trustworthy identity/attestation.

## Contradictions to simplistic Holobiont claims
- “Independent Amygdala judge” is not sufficient if the judge shares the same compromised evidence, policy, model family or event stream.
- “Formal monitor” is not equivalent to “formal understanding.” It verifies predicates, not the semantic adequacy of those predicates.
- “Fail closed” can preserve safety while destroying utility; safe alternatives and partial completion must be evaluated.
- “Retry” is not recovery when a remote side effect may already have committed.
- “More organs reviewing actions” can multiply latency and correlated false blocks without improving assurance.

## Open questions
1. How should a specification compiler expose uncertainty and unresolved clauses instead of silently selecting a permissive interpretation?
2. Which event fields must be cryptographically bound to the tool call, retrieval result and authority decision?
3. Can a plan verifier remain independent of the model that generated the plan?
4. What safe compensation semantics exist for non-idempotent external actions?
5. Can CEG operate under network partition without a stale leader or duplicate action?
6. What assurance is possible for latent messages whose semantic content is not visible to the monitor?
7. Can action-level guarantees survive organ replacement and Meta-Organ topology mutation?
