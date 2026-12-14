# Mathematical Notes — Pass 59

Let organ i emit evidence item e_i with provenance root r_i, lineage L_i, scope s_i, time t_i and uncertainty descriptor u_i. Define ancestry relation e_i ~ e_j when one evidence item is copied, summarized or causally derived from the other or from a shared upstream observation.

## Evidence independence
A naive vote counts messages. A provenance-aware aggregator counts distinct evidence roots:
\[
N_{\mathrm{eff}} = \left|\{r_i: e_i\text{ is admissible and independently sourced}\}\right|.
\]
This is only a crude count: distinct roots may still share training data, model lineage or common environment. Therefore track a dependency graph G_E and estimate task-conditional dependence rather than equating root count with statistical independence.

## Joint correctness
For organ correctness indicators X_i in {0,1}, the variance of a weighted aggregate depends on covariance:
\[
\mathrm{Var}\!\left(\sum_i w_i X_i\right)
=\sum_i w_i^2\mathrm{Var}(X_i)+2\sum_{i<j}w_iw_j\mathrm{Cov}(X_i,X_j).
\]
Positive conditional error covariance erodes the value of redundancy. This does not by itself determine majority accuracy; the joint error distribution and decision rule must be measured.

## Elicitation coverage
For task q with hidden decisive evidence set H_q and surfaced evidence S_q:
\[
C_q=\frac{|H_q\cap S_q|}{|H_q|}.
\]
Report both recall and false-evidence rate. A protocol that surfaces more text but not more decisive independent evidence has not solved information pooling.

## Byzantine robustness claim
Let B be the Byzantine set and G=(V,E) the communication graph. A robustness theorem is conditional on graph connectivity/robustness assumptions and an upper bound on |B|. It does not imply correctness when honest agents share a wrong prior, all evidence roots are poisoned, or the verifier is compromised. For every claim report (G, f, identity model, attack model, task distribution).

## Holobiont causal estimand
\[
\Delta_{H}=\mathbb{E}[U(\text{federation};B)-U(\text{best single model with same evidence, compute, latency and verifier budget})].
\]
Report task-family-stratified confidence intervals, attack-conditioned utility and safe completion. A positive average must not hide catastrophic subgroup failures.
