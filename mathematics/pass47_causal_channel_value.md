# Mathematics — Pass 47: Causal Channel Value and Cost
**Date:** 2026-12-20

Let q denote a task, i a sender, j a receiver, and z_i(q) a payload. Define receiver utility U_j on a held-out evaluation outcome.

## Causal message contribution
\[
V_{i\to j}(q)=\mathbb{E}[U_j\mid z_i(q)]-\mathbb{E}[U_j\mid z_i(q')]
\]
where q' is a matched derangement task and all other receiver context is held fixed. Also compare against zero, random, sender-independent, and receiver-self-generated payloads. A positive message-presence effect without a positive true-versus-deranged effect does not establish sample-specific knowledge transfer.

## Net channel value
\[
N_{i\to j}(q)=\Delta U-\lambda_B B-\lambda_L L-\lambda_M M-\lambda_P P
\]
B = serialized bytes, L = added end-to-end latency, M = compute and memory burden, and P = privacy/security exposure. Coefficients are deployment-specific shadow prices; report the underlying vector as well as any scalarization.

## Federation advantage
\[
G(q)=U_{team}(q)-\max_{a\in\mathcal{A}_{single}} U_a(q)
\]
subject to matched total compute, information, tools, wall-clock latency ceiling, memory, and verifier budget. Stratify by task sequentiality, private-evidence complementarity, and single-agent capability.

## Admission rule
Promote a latent channel only when (1) true payload beats deranged and zero controls with a pre-registered positive lower confidence bound, (2) net value is positive against the best typed-text baseline, (3) the receiver demonstrates use of the payload in an intervention or evidence-attribution test, and (4) security/privacy tests pass. This rule is falsifiable and task-specific; it does not assume universal latent-space compatibility.
