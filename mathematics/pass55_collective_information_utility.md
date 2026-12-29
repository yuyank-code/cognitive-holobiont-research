# Pass 55 — Mathematical formulation (2026-12-29)

Let organs i=1..n hold private evidence E_i and capability set K_i. A task q has a gold-relevant evidence set E*(q). A protocol A induces a disclosure set D_i(A,q) from each organ.

### Evidence discovery
Coverage:
C(A,q) = |(union_i D_i(A,q)) intersect E*(q)| / |E*(q)|.

False-belief propagation:
F(A,q) = count of unsupported claims accepted downstream / count of downstream claims.

Minority retention:
R_min(A,q) = fraction of decision-relevant claims initially held by a minority of organs that remain explicitly represented or are correctly adjudicated at synthesis.

### Distributed computation
Let U(A,q) be task utility, B bytes/tokens transmitted, L wall-clock latency, V independent verification cost, and C_comp compute. Report the vector (U,B,L,V,C_comp), not only a scalar. A secondary efficiency score may be:
J(A,q)=U(A,q)-lambda_B B-lambda_L L-lambda_V V-lambda_C C_comp,
with weights preregistered and sensitivity analyses reported.

Communication volume is not evidence coverage; high message density can coexist with zero distributed computation.

### Memory-in-action
Let Y_t be downstream task utility after memory is written at time t. Define:
Delta_M = E[Y_t | valid memory] - E[Y_t | shuffled / no-memory / stale-memory control].
Measure recall separately. Include poisoned, revoked and access-ineligible memory conditions.

### Byzantine resilience
Let f be adversarial organ count, G the communication graph, and Z shared dependencies (model lineage, memory, bridge, evaluator, signing root). Estimate:
P(correct decision | f, G, Z, task class).
Any claimed robustness guarantee must state graph assumptions, adversary capability, independence assumptions and the failure condition. Do not infer safety from majority vote alone.
