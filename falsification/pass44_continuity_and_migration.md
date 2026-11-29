# Falsification Framework — Pass 44: Continuity and Migration

## Claim A: the Holobiont preserves operational lineage across organ/runtime replacement
**Falsified if:** a valid migration loses committed identity/body/memory lineage, admits two authoritative successors, accepts stale-source effects, or silently drops in-flight tasks.

## Claim B: preserving external memory preserves behavior
**Falsified if:** model swaps produce action-level policy/capability drift beyond same-model reload variance while persona, memory and rules remain fixed. Current preprint evidence already makes universal portability implausible.

## Claim C: a portable memory representation remains useful across heterogeneous readers
**Falsified if:** fixed-schema, provenance-bearing memory still loses critical facts or causes systematic action regressions under reader swaps; or if simpler raw/event-sourced memory matches it at lower total cost. Report migration directions separately.

## Claim D: summaries are sufficient to regenerate memory
**Falsified if:** facts omitted during summary construction cannot be recovered from the summary, while raw event retention restores them. Do not claim summary-only full recovery where information has been discarded.

## Claim E: the event log is a complete collective memory
**Falsified if:** important tool/environment transitions, approvals, external effects, or hidden state transfers are absent from the log. A log of visible conversation turns alone is not a complete execution history.

## Claim F: model/harness reasoning can guarantee exactly-once external actions
**Falsified if:** late commits or duplicate delivery cause duplicate effects despite correct model instructions and retries. If destination idempotency is unavailable, the system must report an unresolved effect or fail closed.

## Claim G: a harness can evolve indefinitely without forgetting
**Falsified if:** new-task gains cause hidden regressions in prior capabilities, policies, or tool behavior beyond pre-registered limits. Passing sampled anchors alone does not validate the claim.

## Claim H: successful migration preserves identity in the full sense
**Falsified if:** mechanical lineage is preserved but behavioral fidelity changes. This does not falsify operational continuity; it falsifies the stronger conflation of operational and behavioral identity.

## Decision rules

1. If a simpler durable event log plus snapshot and fencing provides the same continuity guarantees as a replicated/complex memory layer, prefer the simpler system.
2. If fixed-schema memory loses important information because its schema cannot represent future relations, add versioned extensibility or retain raw evidence; do not declare the schema universal.
3. If a model pair fails action-level conformance, do not promote it as a transparent replacement. Requalify, adapt, or keep the old model.
4. If a destination lacks idempotency, bounded in-flight semantics, and reliable reconciliation, classify ambiguous effects as unresolved and require manual recovery for high-risk actions.
5. If a migration preserves lineage but changes behavior, report “operational continuity with behavioral drift,” not “same behavior.”
6. If the full migration protocol adds cost without reducing lost state, duplicates, stale actions or behavioral regressions, remove unnecessary layers.

## Strongest falsifier of the distinctive continuity claim

If a conventional event-sourced workflow engine, versioned memory store, standard model conformance suite, and idempotent tool gateway provide the same operational and behavioral continuity as the proposed Holobiont, then the organism-inspired architecture has not demonstrated a distinct continuity advantage. Its value may still be an integration of known mechanisms, but novelty must be narrowed to measured outcomes.

## Non-claims

No migration experiment can establish consciousness, subjective identity, immortality, or a metaphysically persistent self. Those are separate hypotheses and must not be inferred from state lineage or behavioral similarity.
