# Experiment Backlog — Pass 56

## Experiment A: Hidden-evidence elicitation
**Goal:** establish whether federation can discover and integrate private evidence rather than merely repeat shared facts.

Conditions:
1. Single model with complete evidence.
2. Single model with same evidence revealed incrementally.
3. Independent organs with generic summaries.
4. Organs with typed evidence inventories.
5. Targeted elicitation using a proposition coverage ledger.
6. Same as 5 with latent messages.
7. Same as 5 with adversarial withholding / false inventory.

Randomize evidence ownership across seeds and model identities. Use tasks where a decisive fact is uniquely held by one organ, plus distractor facts and contradictory evidence. Keep total information and compute budgets explicit. Run both equal-total-compute and equal-deadline comparisons.

Primary metrics: unique-fact recall, evidence coverage, premature convergence, final accuracy, false claim rate, privacy leakage, token/compute/latency cost.

## Experiment B: protocol routing
Compare direct, single-model self-correction, planner–executor–reviewer, broadcast, evidence-elicitation protocol and static oracle-selected protocol. Train router on development families only; evaluate on held-out families and shifted distributions. Report AUROC for baseline failure separately from protocol-specific AUPRC, expected utility regret, escalation frequency and overspend.

## Experiment C: external effect finality
Build a deterministic tool sandbox with:
- lost acknowledgement after commit;
- late commit after timeout;
- duplicate delivery;
- partial batch commit;
- eventually consistent read path;
- no read path;
- destination idempotency key;
- finite and unbounded in-flight delay distributions.

Compare prompt-only exactly-once instruction, verify-before-retry, bounded waiting, harness guard, destination idempotency and transactional receipt protocol. Grade against an authoritative committed-effect ledger, not agent self-report.

## Experiment D: compound Holobiont test
Combine private evidence, Byzantine withholding, latent-channel corruption, coordinator replacement and non-atomic external actions. Test whether the system can preserve evidence coverage and prevent duplicate effects while operating in degraded mode.

## Preregistration
Predeclare task families, randomization, resource accounting, smallest effect of interest, power, exclusion rules, multiplicity correction and scoring. Treat task family—not repeated model call—as the principal generalization unit. Keep the retrospective best-protocol oracle separate from deployable routers.
