# Pass 50 — Mathematical formalization

## Sharing–reasoning decomposition
Let K be the required fact set and A_i the subset available to agent i. Define:
- Discovery: D = P(unseen required facts are identified as held by another organ).
- Disclosure: S = P(all required facts are transmitted accurately).
- Integration: I = P(receiver correctly incorporates a fact | received).
- Conditional reasoning: R = P(correct answer | complete required facts available).

Total correctness is a mixture over evidence availability:
P(correct) = Σ_k P(|A|=k) P(correct | |A|=k).
A rise in P(|A|=|K|) is a sharing gain, not proof that R improved.

## Topology process metrics
TR(G) = P(correct claim survives communication | upstream claim correct).
EC(G) = P(erroneous claim is corrected | upstream claim erroneous).
Report both with confidence intervals, class balance, source-lineage controls and intervention labels. Their Pareto frontier is not a truth certificate.

## Commit safety
Let Q(x) be a task-specific admissibility predicate over provenance, authority, preconditions and verified postconditions. A committed effect is safe relative to Q only if Q(x)=1 at commit time and the effect receipt is reconciled. For tasks without a trustworthy Q oracle, the system cannot claim deterministic correctness; it must use independent review, reversible action or abstention.

## Evolution drift
For component version v, define a trust vector T_v over safety, truthfulness, privacy, robustness, fairness and intent fidelity. Promotion requires non-inferiority constraints on each protected dimension, not only aggregate task reward. Uncertainty is a monitor, not a proof.
