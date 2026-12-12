# Mathematical Formalization — Pass 56

## 1. Evidence coverage
Let the task's decision-relevant proposition set be \(P(x)\). Organ \(i\) holds a private evidence subset \(E_i\), with provenance map \(\pi_i\). The elicited evidence by time \(t\) is \(E_{\le t}^{*}\).

Define weighted evidence coverage:
\[
C_t(x)=\frac{\sum_{p\in P(x)}w_p\,\mathbf{1}[p\text{ has admissible evidence in }E_{\le t}^{*}]}{\sum_{p\in P(x)}w_p}.
\]
Coverage is not truth: a proposition can be covered by poor or contradictory evidence. Track support, contradiction and source independence separately.

## 2. Elicitation value
For protocol \(\pi\), define:
\[
V_{\mathrm{elic}}(\pi)=\mathbb{E}[U(a\mid E_{\le t}^{*})-U(a_0)]-\lambda_c\,\mathrm{Cost}(\pi),
\]
where \(a_0\) is the no-elicitation decision and cost includes query tokens, model compute, bytes, latency, privacy exposure and verification. Estimate on held-out task families.

## 3. Causal marginal contribution
For organ \(i\), use randomized evidence-ownership and availability interventions:
\[
\Delta_i=\mathbb{E}[U\mid do(E_i\text{ elicitable})]-\mathbb{E}[U\mid do(E_i\text{ unavailable})].
\]
This is not equivalent to removing the organ while also reducing compute; preserve or explicitly reallocate the budget in separate estimands.

## 4. Router regret
For task \(x\), let \(\pi\) be selected protocol and \(\pi^*(x)\) the retrospective best protocol under the same resource cap:
\[
R_{\mathrm{router}}=\mathbb{E}[U(\pi^*(x),x)-U(\pi(x),x)].
\]
Report utility regret and resource overspend separately; the oracle is an upper bound, not an implementable policy.

## 5. External effect state
Represent each action operation by a unique key \(k\), with destination state:
\[
S_k\in\{\text{not-accepted},\text{pending},\text{committed},\text{rejected},\text{unknown}}.
\]
The agent's local acknowledgement is not the authoritative state. A timeout may leave \(S_k=\text{pending}\) or unknown. Safe retry requires destination deduplication/idempotency or an authoritative reconciliation rule.

## 6. Exactly-once boundary
Exactly-once effect semantics require more than exactly-once message delivery. A destination must atomically associate the idempotency key with the effect/receipt, or expose a transaction protocol with equivalent guarantees. If neither exists and in-flight commit time is unbounded, a verification-only client cannot always distinguish “late commit” from “request lost”; it must choose between possible duplicate and possible omission.

## 7. Joint objective
[
J=U_{\mathrm{task}}-\lambda_1 C_{\mathrm{compute}}-\lambda_2 C_{\mathrm{comm}}-\lambda_3 L-\lambda_4 R_{\mathrm{privacy}}-\lambda_5 R_{\mathrm{effect}}.
]
Safety/authority constraints are hard admissibility constraints, not merely penalties that a high task score can outweigh.
