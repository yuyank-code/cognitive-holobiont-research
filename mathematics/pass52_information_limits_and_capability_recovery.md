# Pass 52 — mathematical formalization: information limits and capability recovery

Let C denote the lost capability (or a capability parameter), S the entire surviving state, Z the permitted external/public prior, and Y a preregistered evaluation outcome.

## 1. Recovery is conditional on retained information
The relevant quantity is not simply model size or weight distance. It is the distinguishability of candidate capabilities from the surviving evidence:
\[
I(C;S\mid Z)
\]
This conditional mutual information is a diagnostic concept, not by itself a guarantee of learnability. Finite samples, model class, optimization, query coverage and computational limits also matter.

## 2. An indistinguishability impossibility condition
If two candidate capabilities c0 and c1 produce identical distributions over all observations available to the recovery procedure,
\[
P(S\mid C=c_0,Z)=P(S\mid C=c_1,Z),
\]
then no procedure using only (S,Z) can reliably determine which capability was removed. Any claimed recovery must therefore identify another source of distinguishing information or acknowledge reliance on prior probability.

## 3. Functional recovery loss
For task distribution Q, define
\[
L_Q(R)=\mathbb{E}_{x\sim Q}[\ell(R(S),c^*(x))].
\]
A capability-recovery claim requires a preregistered threshold on several Q slices, not only one aggregate Q. Include rare, OOD, adversarial, calibration and safety slices.

## 4. Recovery efficiency
\[
\eta_{rec}=\frac{\Delta U_{heldout}}{C_{compute}+\lambda_d D+\lambda_t T+\lambda_r C_{risk}}
\]
where D is permitted data/teacher-information volume, T recovery time and C_risk measured contamination or safety cost. Report the numerator and every denominator component separately; do not hide trade-offs in one score.

## 5. Exact versus behavioral recovery
Exact weight similarity is meaningful only when architectures, parameterization and symmetries are aligned. Behavioral equivalence should instead compare output/decision distributions and intervention responses over declared test distributions. A replacement can be behaviorally adequate without recovering original weights, and can have similar weights while losing rare behaviors.

## 6. Common-mode dependence
Let G denote shared generator/hypernetwork/teacher state. Evaluate:
\[
P(\text{replacement failure}\mid G\text{ compromised})
\]
and compare against independently sourced recovery. Redundancy is not independence when all replacements inherit the same information source.
