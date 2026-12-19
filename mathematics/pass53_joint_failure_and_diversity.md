# Pass 53 — Joint Failure, Diversity and Graceful Degradation
Date: 2026-12-08

## Task-conditional correctness dependence
For task family \(D_s\), let \(C_i(x)\in\{0,1\}\) indicate correctness of organ \(i\). Estimate \(p_i^{(s)}=E[C_i\mid x\in D_s]\) and \(\rho_{ij}^{(s)}=Corr(C_i,C_j\mid x\in D_s)\). Use confidence intervals clustered by task family. Output-text similarity is not correctness correlation.

For equal-competence, exchangeable voters with common pairwise correlation \(\rho\), variance-based effective sample size:
\[
N_{eff}=\frac{N}{1+(N-1)\rho}.
\]
This is a variance comparison under stated assumptions, not a universal measure of semantic information or calibration.

## Joint failure and conditional lift
For failure class \(k\):
\[
J_{ij}^{(k,s)}=P(F_i^k=1,F_j^k=1\mid x\in D_s).
\]
Also report \(L_{ij}^{(k,s)}=P(F_j^k=1\mid F_i^k=1,x\in D_s)\) and marginal rates. For three or more organs, estimate selected higher-order intersections or a hierarchical common-cause model; pairwise correlation does not identify all higher-order dependence.

## Fault-domain graph
Nodes are organs, tools, memory stores, codecs, verifiers, orchestrators, control-plane replicas and deployment services. Typed edges represent plausible shared model lineage, data, prompt/policy, retrieval, tool, bridge/codec, hypernetwork, orchestration, infrastructure or trust-root dependencies. Edges are hypotheses until tested by intervention.

## Graceful degradation
For fault distribution \(Q\):
\[
G(Q)=E_{x\sim D,f\sim Q}[U(x,f)].
\]
Predeclare utility and separately report task quality, safety, availability, latency and cost, plus lower-tail scenarios.

## Diversity-adjusted marginal value
For candidate organ \(j\):
\[
\Delta_j=E[U(F\cup\{j\})-U(F)]
\]
under fixed total resource budget and matched evidence access. Also measure change in joint failure and coverage of previously uncovered failure modes.

## Limits
Correlation estimates drift with task distribution and model updates. Fault injection only evaluates the injected threat model. A dependency graph is not causal proof. The effective-size formula is not a replacement for directly evaluating the ensemble decision rule.
