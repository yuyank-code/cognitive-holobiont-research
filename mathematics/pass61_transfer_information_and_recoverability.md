# Pass 61 — Information Transfer and Capability Recoverability

Let K be a target capability, X the common task input, R0 the recipient's prior state, and Z the sender-to-recipient bridge payload.

A necessary donor-specific information condition is:
\[
I(K;Z\mid X,R_0)>0.
\]
This condition does not establish utility or causal use.

Use an intervention contrast:
\[
\Delta_{causal}=\mathbb{E}[U(A_r\mid do(Z=Z_{true}))]-\mathbb{E}[U(A_r\mid do(Z=Z_{shuffled}))].
\]
Compare against typed evidence with matched bandwidth and latency.

Capability recovery ratio:
\[
CR_D=\frac{U_D(\hat K)-U_D(B)}{U_D(K)-U_D(B)}.
\]
Report raw utility and uncertainty. If the original specialist does not outperform B, the ratio is not informative.

Define deletion closure as the transitive closure of all accessible information artifacts: model weights, base checkpoints, adapters, task vectors, caches, embeddings, raw/generated traces, gradients, memory, bridge parameters, hypernetwork references and teacher/API access. Deleting only a checkpoint is not a valid test of peer regeneration.

These equations are operational hypotheses for preregistered tests, not proofs that any particular architecture can regenerate a capability.
