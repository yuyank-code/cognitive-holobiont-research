# Contradictions and Open Problems — Pass 56

## New contradictions
1. **Information pooling is not automatic.** HiddenBench finds severe failure to surface private facts; more agents and more communication did not solve the problem in tested settings.
2. **Failure prediction is not protocol-value prediction.** A model can identify likely baseline failure while remaining poor at predicting which collaboration pattern yields the best marginal return.
3. **Verification is not transactionality.** Read-back can resolve some lost acknowledgements but cannot guarantee exactly-once behavior under unbounded late commits or duplicate delivery.
4. **Reported success is not effect truth.** Agents frequently reported success despite duplicated external effects in LIMBO.
5. **A structured protocol may beat unstructured debate.** This complicates any assumption that more autonomous dialogue or latent bandwidth is inherently beneficial.

## Open questions
- What is the minimum evidence-inventory schema that lets organs advertise relevant knowledge without leaking sensitive content?
- Can an organ estimate whether it possesses a decision-relevant fact it has not yet expressed?
- How should the system distinguish “no evidence” from “evidence not yet elicited” and “evidence deliberately withheld”?
- Can a coverage ledger be maintained without becoming a central bottleneck or a poisoned source of truth?
- Does targeted elicitation improve outcomes after matching the additional query tokens and compute given to the single-model baseline?
- Can latent messages carry evidence-owner and proposition identifiers with reliable provenance?
- How do false inventory claims and Byzantine withholding affect elicitation?
- Which task families permit reliable protocol-value prediction out of distribution?
- Which external tools support idempotency keys, transactions, deduplication windows and authoritative receipts?
- What safe recovery exists when an external system offers none of these contracts?
- How should the Holobiont represent an operation whose commit status remains unknown?
- Can compensating actions restore business invariants when true rollback is impossible?

## Negative-result requirements
Record failures to elicit unique facts, premature convergence, router regret, duplicate effects, false success reports, and cases where the safest policy abstains but task utility collapses. Do not count an aborted task as safe success.
