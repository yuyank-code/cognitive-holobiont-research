# Mathematics — Information Survival and Capability Recoverability

Let the lost organ be parameterized by Θ, its target capability be a random variable C = g(Θ), and the surviving system state after deletion be S. Let A denote all permitted auxiliary information (public prior, surviving data, teacher access, shared generator, logs, peers and compute budget).

A recovery procedure produces Ĉ = R(S,A;B), where B is the declared resource budget.

## Identifiability condition
If two candidate capabilities c₁ and c₂ induce identical distributions over all permitted observations,
P(S,A | C=c₁) = P(S,A | C=c₂),
then no estimator can distinguish them better than its prior permits. This is an observational non-identifiability result, not a claim that every capability is unrecoverable.

For finite observations, use conditional uncertainty:
H(C | S,A). A positive residual entropy indicates ambiguity about C; it does not by itself determine task utility or the quality of a particular estimator.

## Rate-distortion view
Define a capability distortion d(c,ĉ) over a declared challenge distribution, with explicit weights for rare, OOD, adversarial, calibration and safety slices. The minimum information rate is:
R(D) = inf_{p(ĉ|c): E[d(C,Ĉ)] ≤ D} I(C;Ĉ).

This gives a conceptual lower bound on information needed for target fidelity D. It does not imply that a neural implementation can attain the bound.

## Recovery score vector
Report a vector, not one scalar:
- D_behavior: distributional input-output divergence;
- U_common, U_rare, U_OOD, U_adversarial;
- Cal: calibration error;
- Safe: safety/constraint violation rate;
- R_resid: success of an attacker trying to recover the deleted capability;
- Cost: compute, tokens, storage, bandwidth, latency and verification.

## Peer marginal contribution
Δ_peer = U(recovery using peers, B) − U(best single learner using the same union of surviving evidence, B).
A positive value is necessary but not sufficient for a distinctive federation claim. It must replicate across organ families and remain positive under hidden-evidence audits and common-mode compromise.

## Parameter equivalence
Neural parameter vectors should be compared only after accounting for permutation, scaling and other architecture symmetries. Functional equivalence and exact checkpoint identity are separate targets.

## Deletion boundary
Let L be the set of all information loci (weights, adapters, optimizers, task embeddings, generators, datasets, retrieval indexes, caches, transcripts, summaries and peer copies). A deletion experiment must specify a removed subset L_del and surviving subset L_keep. Any untracked locus invalidates a strong “deleted” claim.