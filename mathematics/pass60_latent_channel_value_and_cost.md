# Pass 60 — Mathematical notes: latent channel value, cost and risk

Let S be sender state, X the sender's private task evidence, R the receiver's local state, Y the task target, and M the transmitted message. Compare text, typed and latent encoders under a common evidence boundary.

## 1. Conditional information
The relevant quantity is not the raw entropy of M but its incremental information about Y given what the receiver already knows:
\[
I(Y;M\mid R).
\]
A large hidden-state tensor may have high bit-rate but negligible incremental task information. Conversely, a compact typed claim may be nearly sufficient.

## 2. Causal utility
Define the receiver's expected loss before and after message intervention:
\[
\Delta_{M}=\mathbb{E}[\ell(\hat Y(R),Y)]-
\mathbb{E}[\ell(\hat Y(R,M),Y)].
\]
Estimate this with paired examples and controls M_shuffled, M_irrelevant, M_wrong-sender and M_corrupted. If the true payload and shuffled payload yield the same improvement, the evidence does not establish example-specific transfer.

## 3. Net system value
\[
V(M)=\Delta_M-\lambda_c C_{compute}-\lambda_b C_{bandwidth}
-\lambda_l C_{latency}-\lambda_p C_{privacy}-\lambda_a C_{audit}.
\]
The weights are application-specific and should be reported as a Pareto frontier, not collapsed into one arbitrary score.

Total lifecycle cost must include:
\[
C_{total}=C_{train\ bridge}+C_{extract}+C_{encode}+C_{transport}
+C_{decode}+C_{receiver}+C_{versioning}+C_{monitor}.
\]

## 4. Bridge generalization
For directed organ pair (i,j), define transfer utility U_ij(d,v_i,v_j) over task distribution d and model versions v_i,v_j. A bridge is admissible only if its lower confidence bound on held-out utility exceeds a predeclared threshold while leakage and attack risk remain below bounds. A new model version is a new bridge validation event unless compatibility is independently established.

## 5. Scaling
A fully directed pairwise bridge population has N(N−1) possible mappings. Shared hubs reduce mapping count but increase shared-dependency risk. Compare pairwise, cluster-level and hub-and-spoke designs under both adapter cost and correlated-failure cost.

## 6. Security distinction
Transport authenticity, payload integrity, semantic validity, source reliability and task authorization are separate predicates:
\[
Trusted(M)=Auth\land Integrity\land Scope\land Freshness\land Provenance\land Reliability.
\]
No single predicate implies the others. In particular, a valid digest does not establish that a sender's hidden state is truthful.