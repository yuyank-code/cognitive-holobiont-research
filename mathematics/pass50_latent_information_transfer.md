# Pass 50 — mathematical formalization

Let S be sender-private task evidence, C shared context, Z the transmitted latent payload, R the receiver state, and Y the externally scored outcome.

## Causal value
Define the payload's incremental utility against a matched control:
\[
\Delta U_Z = \mathbb{E}[U(Y\mid do(Z=Z_{true}))]-\mathbb{E}[U(Y\mid do(Z=Z_{sham}))]
\]
The sham must match shape, bandwidth and receiver compute. Also compare with receiver self-generation and a typed/text evidence packet.

## Evidence-specific transfer
A counterfactual source intervention S→S' should change the relevant receiver conclusion in the predicted direction. Representation similarity alone is not evidence of this dependence.

## Privacy
For protected secret P, public context C and transcript Z_{1:T}, estimate leakage with an explicit attacker:
\[
L_T = I(P; Z_{1:T}\mid C)
\]
This is an idealized target; practical evaluation should use extraction attack success, attribute inference and membership/secret reconstruction, with uncertainty intervals.

## Cost
Total channel cost:
\[
C_{total}=C_{sender}+C_{adapter}+C_{payload}+C_{receiver}+C_{memory}+C_{network}+C_{verifier}
\]
Report latency critical path and peak memory separately; a lower token count does not imply lower total cost.

## Admission
Use latent communication only when a lower confidence bound on ΔU is positive by a preregistered margin, privacy leakage is within policy, and the total cost/latency frontier is not dominated by typed/text alternatives.
