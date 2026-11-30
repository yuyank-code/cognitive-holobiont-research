# Mathematical Formalization — Pass 45: Resource Allocation and Fairness

## 1. System objects

Let:
- \(I\) be active root tasks (user sessions or independently authorized jobs).
- \(A_i(t)\) be the organs/subagents spawned by root task \(i\) at time \(t\).
- \(M\) be the candidate organ/model implementations.
- \(R\) be resource dimensions.
- \(C_r(t)\) be available capacity for resource \(r\).
- \(s_i(t)\) be the versioned workflow state for root task \(i\).
- \(d_i\) be its end-to-end deadline or service objective.
- \(B_{i,r}\) be the hard resource budget for root task \(i\) and resource \(r\).

Resources are a vector, not one scalar:
\[
\mathbf c_{i,a}=
(c_{\mathrm{GPUsec}},c_{\mathrm{CPUsec}},c_{\mathrm{RAM}},
c_{\mathrm{KV}},c_{\mathrm{storage}},c_{\mathrm{network}},
c_{\mathrm{tokens}},c_{\mathrm{joules}},c_{\mathrm{dollars}},
c_{\mathrm{tool}},c_{\mathrm{verifier}}).
\]
Not every deployment can observe every component. Unobserved costs must be reported as unknown or bounded, not silently treated as zero.

## 2. Task-progress routing

For a candidate organ/action \(a\in M\), estimate marginal progress from the current state:
\[
\widehat{\Delta q}_{i,a}(t)
=\widehat{\mathbb E}[q_i(s_i(t+1))-q_i(s_i(t))\mid s_i(t),a].
\]
The target \(q_i\) should be externally verified task utility where possible: unit tests, formal checks, evidence coverage, retrieval correctness, or an independent evaluator. A model's self-reported confidence or a scheduler's own proxy score is not a correctness oracle.

The task router may choose among:
\[
\mathcal A_i=
\{\text{continue},\text{test},\text{verify},\text{repair},
\text{escalate},\text{reroute},\text{early-exit},
\text{defer},\text{partial/read-only},\text{abstain}\}.
\]
A candidate score can be:
\[
J_{i,a}=
\widehat{\Delta q}_{i,a}
-\sum_{r\in R}\lambda_r c_{i,a,r}
-\mu_i\widehat{\Delta T}_{i,a}
-\nu_i\widehat{\mathrm{risk}}_{i,a}.
\]
This is a proposal score, not a safety policy. Authorization, privacy, effect permissions and hard budgets are enforced separately.

## 3. Hard resource constraints

For each resource \(r\):
\[
\sum_{i\in I}\sum_{a\in A_i(t)}c_{i,a,r}(t)\le C_r(t)
\]
and for each root task:
\[
\sum_{a\in A_i}c_{i,a,r}(t)\le B_{i,r}.
\]
Reservations must be atomic or lease-backed when concurrent coordinators could otherwise overcommit capacity. Child agents consume the root task's budget; spawning additional children does not create additional entitlement.

The Pass 43 control plane should record resource reservations, lease epochs, budget debits, expirations and releases where a double allocation would violate a hard cap.

## 4. Long-term budget queues

For a soft long-term target \(\bar c_r\), use a virtual queue:
\[
Z_r(t+1)=\max\{0,Z_r(t)+c_r(t)-\bar c_r\}.
\]
Large \(Z_r\) increases the shadow price \(\lambda_r\), discouraging further consumption. Virtual queues help optimize long-term averages; they do not replace hard admission caps or atomic reservation.

ProgRouter provides an empirical example of virtual cost queues combined with task-specific time/energy budgets and online marginal-progress prediction.

## 5. Root-task slowdown and fairness

Let:
- \(T_i^{alone}\) be the estimated execution time of root task \(i\) under the same model/runtime configuration when run alone.
- \(T_i^{shared}\) be its actual execution time while sharing resources.
- \(T_i^{queue}\) be cumulative waiting time before and between model calls.

A simple slowdown is:
\[
S_i=\frac{T_i^{shared}+T_i^{queue}}{T_i^{alone}}.
\]
This distinguishes intrinsic task difficulty from contention-induced delay only if the standalone estimate is calibrated for the same model, hardware, context, and serving policy.

For multi-organ tasks, aggregate child service against the root task's standalone work:
\[
W_i^{alone}=\sum_{a\in A_i}T_{i,a}^{alone}.
\]
Do not count each spawned child as an independent principal with a fresh equal share. A root task's declared entitlement is divided among its children; otherwise agent spawning can game fairness.

A weighted ideal-share reference may assign root task \(i\) entitlement \(\omega_i/\sum_j\omega_j\), where \(\omega_i\) is a predeclared service-class weight. This is a proposed Holobiont extension, not a result established by Duru. Report both raw slowdown and the chosen weighted-reference metric.

Fairness is not a requirement that every organ receive identical compute. It is a mechanism to prevent starvation relative to explicit entitlements while preserving safety-critical service classes.

## 6. Deadline goodput

For tasks with hard completion deadlines:
\[
G=\sum_{i\in I}\mathbb{1}[Q_i\ge q_i^{min}\ \land\ T_i\le d_i],
\]
where \(Q_i\) is externally verified quality. A system that finishes many low-quality outputs before deadline should not be credited as high-quality goodput.

For Holobiont tasks where partial work remains useful, replace binary rejection with a predeclared partial-completion ladder:
- full verified completion;
- safe partial result;
- read-only analysis;
- defer/queue;
- abstain/safe pause.

Do not silently relax the required evidence threshold to increase goodput.

## 7. Physical placement model

A first-order estimate for inference on instance \(g\):
\[
\widehat T(i,g)=
\widehat q_g+
\widehat p_g(L_i^{in}-H_{i,g})+
\widehat d_g\widehat L_i^{out}
+\widehat T_g^{load}
+\widehat T_g^{transfer},
\]
where \(q_g\) is queue delay, \(p_g\) prefill latency per token, \(d_g\) decode latency per token, \(H_{i,g}\) reusable prefix length, \(L_i^{in}\) input length, \(L_i^{out}\) predicted output length, and load/transfer costs include model activation, adapter/bridge loading, and communication.

This is a simplified scheduling estimate, not a universal serving law. Prefill/decode contention, KV growth, batching, memory pressure, and network transfer can make the terms state-dependent.

## 8. Joint constrained objective

A candidate system objective is:
\[
\max_{\pi}
\mathbb E\left[
\sum_i \omega_i
\mathbf 1(Q_i\ge q_i^{min},T_i\le d_i)
-\sum_r\lambda_r c_{i,r}
-\mu\Phi_{\mathrm{starvation}}
\right]
\]
subject to:
- resource capacity and root-task budget constraints;
- task/action authorization contracts;
- privacy and data-scope constraints;
- required verification and evidence thresholds;
- deterministic effect and migration contracts.

The safety/authorization constraints are hard constraints, not penalties that can be traded away for throughput.

## 9. Stability and overload

For a simplified queue with arrival rate \(\lambda\) and effective service rate \(\mu\), stability requires offered load below capacity. In real LLM serving, service rates are state-dependent due to batch occupancy, prompt/output lengths, KV-cache size, model residency and prefill/decode interference. A Poisson queueing approximation can be useful for control, but bursty arrivals require margin, trace replay or richer models.

When offered load exceeds feasible capacity, no scheduler can guarantee every deadline. It must choose among admission control, queueing, autoscaling, safe partial completion, lower-priority deferral and abstention.

## 10. Required reporting

Always report:
- task utility and verified completion;
- SLO goodput and violation rate;
- p50/p95/p99 latency;
- root-task slowdown and starvation;
- resource vector and unobserved dimensions;
- energy measurement boundary;
- model load/residency and KV-cache costs;
- network/latent communication bytes;
- verifier budget and false-positive/false-negative rates;
- partial completion and safe abstention;
- scheduler overhead, cold-start and warm-up cost.

A single scalar “efficiency” score is insufficient unless its weights and measurement boundary are declared.