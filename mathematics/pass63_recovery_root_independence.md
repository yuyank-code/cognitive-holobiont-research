# Pass 63 — Recovery-Root Independence: Formal Notes
**Date:** 2026-12-18

Let the recovered organ be \(\hat O=G_\phi(C,T,M)\), where \(G_\phi\) is a hypernetwork/generator, C is conditioning, T teacher information and M memory/artifacts.

## 1. Behavioral recovery
Evaluate on a sealed distribution D:
\[
Q(\hat O;D)=\mathbb E_{x\sim D}[u(\hat O,x)].
\]
Compare with original target, best surviving specialist, prior-only generalist, restore, recompose, retrain/distill and abstention. Report safety, calibration, latency and cost separately.

## 2. Shared failure dependence
Let R_G, R_T and R_V denote generator, teacher and verifier failures. Marginal reliability alone is insufficient; estimate:
\[
P(R_V\mid R_G),\quad P(R_V\mid R_T),\quad P(R_G\cap R_T).
\]
If the verifier shares data, policy, evaluator or trust-root lineage, nominal component count overstates independence.

## 3. Evidence lineage
For claim c, let L(c) be the set of independent evidence roots supporting it. Repeated derivations from one root do not increase |L(c)|. A practical implementation should retain a provenance DAG and compute lineage overlap, rather than treating each teacher output as a new vote.

## 4. Recovery information
Let Z be capability-relevant target information, S all post-failure information, and P public/task priors. \(I(Z;S\mid P)\) is informative where estimable, but no empirical estimator proves zero information. Behavioral recovery tests and controlled deletion interventions remain primary.

## 5. Utility under failure
For failure scenario f and task x:
\[
U=\alpha Q_{task}-\beta H_{harm}-\gamma C_{resource}-\delta L_{latency}.
\]
Weights must be preregistered; also report each component so a weighted scalar cannot conceal safety or availability regressions.
