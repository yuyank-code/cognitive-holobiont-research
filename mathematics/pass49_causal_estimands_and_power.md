# Mathematical Formalization — Pass 49

## 1. Potential outcomes with interference

Let task instance x have randomized evidence allocation E, organ set S, communication policy C and resource vector b. Outcomes depend on the entire coalition, so ordinary no-interference assumptions are generally false.

Define:
\[
Y_x(S,E,C,b)
\]
as externally verified utility under the specified coalition, evidence assignment, communication and budget.

The federation effect against baseline B at a common feasible budget b is:
\[
\tau_s(b)=\mathbb{E}_{x\sim D_s}[Y_x(F,E_F,C_F,b)-Y_x(B,E_B,C_B,b)].
\]
Evidence access must be made comparable by design; if it cannot be, report an information-access frontier rather than claiming pure architecture effect.

## 2. Evidence ownership intervention

For organ i with private evidence e_i, randomize whether e_i is assigned to i, another organ, the receiver, or withheld. Let:
\[
\delta_i = \mathbb{E}[Y\mid e_i\text{ available to intended organ}]
-\mathbb{E}[Y\mid e_i\text{ withheld or sham}]
\]
under fixed total budget and identity. Cross this with organ identity to separate expertise from evidence placement.

## 3. Leave-one-out contribution

\[
\Delta_i(S)=Y(S,E,C,b)-Y(S\setminus\{i\},E',C',b')
\]
is not interpretable unless E', C' and b' are specified. Report at least:
- fixed-total-budget reallocation (remaining organs may use freed budget);
- fixed-per-organ-budget deletion (total budget falls);
- compute-matched replacement by a baseline organ or receiver self-generation.

These answer different questions and must not be conflated.

## 4. Synergy beyond best-of-K

Let U_F be federation utility, U_K the strongest candidate among K independent samples, U_union the single-model union-of-evidence control, and U_parallel the independently executed parallel-work baseline. Define a task-specific excess:
\[
\Sigma(x)=U_F(x)-\max\{U_K(x),U_{union}(x),U_{parallel}(x),U_{MoE}(x),U_{adapter}(x)\}.
\]
This max is a descriptive benchmark comparison, not a clean causal estimand if baseline selection uses the test set. For confirmatory inference, select B* using development data only and freeze it before held-out evaluation.

## 5. Cost-adjusted utility

Report a Pareto vector:
\[
\mathbf{Q}=(U, -L_{p95}, -C_{compute}, -M_{peak}, -B_{network}, -V_{verifier}, R_{fault})
\]
rather than hide trade-offs in one arbitrary scalar. A scalar utility may be secondary and must use preregistered weights.

## 6. Power and uncertainty

Pilot variance is estimated only on development families. For paired task outcomes with family clustering, power calculations must use the number of independent families, not raw repeated calls. Use cluster bootstrap or hierarchical models; if there are too few families, results are exploratory. Report SESOI, 90% target power, confidence intervals, multiplicity correction across primary strata, and sensitivity to family-level heterogeneity.

## 7. Causal graph validation

An edge a_i -> a_j is supported only if intervention on a_i changes a_j or the environment state in the predicted way, under a controlled alternative. Textual similarity or temporal ordering alone does not establish causation.
