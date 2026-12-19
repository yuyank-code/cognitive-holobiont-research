# Pass 51 — mathematical formalization: compositional information flow

Let a federation be a time-indexed directed multigraph G_t=(V,E_t). Each edge e=(i,j,k) carries a payload M_e^k at round k, metadata H_e^k, and an information label L_e^k. The observer/adversary A may see a subset O_A of payloads, metadata, timing, tool effects and memory projections.

## 1. Utility and disclosure are separate objectives
For task outcome Y and private attribute S, define:
- U = expected verified task utility under the declared task distribution.
- L_A = leakage under a specified attacker and observation set, measured by an explicit attack-success or inference-advantage metric.
- C = total resource cost (compute, bytes, memory, latency and verifier work).

Do not collapse these into a single uncalibrated score. Report a Pareto frontier over (U, L_A, C).

## 2. Composition across rounds
A per-message leakage score does not bound transcript leakage. Let T_K=(M^1,...,M^K,H^1,...,H^K). The relevant empirical quantity is attacker advantage:
Adv_A(K)=Pr[A(T_K)=S]-Pr[A(prior)=S]
under a defined prior and attack budget. Measure it for increasing K and for cross-task transcript joins.

## 3. Edge- and topology-level exposure
Let Z encode the communication graph, fan-out, timing and routing metadata. Evaluate Adv_A(Z), not only payload extraction. A hidden topology can still be inferred from black-box behavior.

## 4. Authorization constraint
For source fact s with label L(s), receiver j, purpose p and task q, transfer is admissible only if Policy(L(s),j,p,q)=allow and the payload projection is within the approved disclosure scope. A model-generated claim of compliance is not an enforcement mechanism.

## 5. Revocation boundary
For a revocation event r at version v, controlled stores and caches must reject reads derived from v after the declared propagation deadline. This guarantee applies only to controlled copies. Already-observed information and unconstrained model-weight updates cannot be assumed erased. Record derivative lineage to make the boundary auditable.

## 6. Integrity and semantics
Authentication verifies sender identity and payload integrity. It does not imply:
Truth(M), Benign(M), Authorized(M), or CorrectInterpretation_j(M).
These require separate semantic checks, policy checks and adversarial evaluation.

## 7. Experimental estimands
Primary:
- end-to-end unauthorized exposure rate per task;
- per-channel leakage rate;
- transcript-composition attacker advantage by round count;
- topology-inference AUC;
- latent-attack success under clean-context replay;
- authorized-task utility at matched resource cost.

Secondary:
- false denial, revocation lag, cache residue, audit coverage and communication overhead.

Pre-register attacker knowledge, query budget, prior distribution, sensitive attributes, aggregation denominator, and confidence intervals. An OR-aggregate (“any channel leaked”) must be reported separately from channel-specific rates.