# Pass 54 — mathematical formalization

## 1. Threat and network
Let G=(V,E) be a communication graph; H and B partition reliable and Byzantine/faulty nodes under a declared threat model. A local fault bound F constrains the number of faulty neighbors per reliable node. SAC uses (F+1)-robustness conditions for its filter-and-refine procedure.

This is not equivalent to classical replicated-state-machine BFT guarantees. The objects being exchanged are model-generated claims, and the local scoring function is fallible.

## 2. Four distinct error probabilities
- p_infect: unsupported claim accepted by an initially reliable receiver after exposure.
- p_cascade(k): at least k reliable nodes adopt the unsupported claim.
- p_false_reject: a valid claim is discarded.
- p_unsafe_commit: a prohibited or unsupported claim causes an external effect.

These must be measured separately. Lower p_infect with much higher p_false_reject may destroy useful specialist diversity.

## 3. Protocol objective
For protocol π and task x:
J(π|x)=U_correct - λ1 p_unsafe_commit - λ2 p_false_reject - λ3 C_compute - λ4 C_comm - λ5 L_tail.
Weights and hard constraints must be preregistered. Safety-critical actions should use hard admissibility constraints rather than merely large penalties.

## 4. Infection dynamics (hypothesis model)
A simplified exposure process may be written:
q_i(t+1)=1-∏_{j∈N_i}(1-β_{ji} q_j(t)),
where q_i is probability node i has adopted an unsupported harmful claim and β_ji is a conditional transmission probability. This independence approximation fails under correlated sources and shared prompts; empirical joint distributions are required.

## 5. Cost
SAC's paper counts n(1+2T) model calls for n agents and T rounds; token usage and latency also rise with neighborhood size. Compare protocols on total inference compute, input/output tokens, bytes, rounds, verifier calls, wall-clock latency and energy where available.
