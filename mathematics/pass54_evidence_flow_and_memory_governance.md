# Mathematics — Pass 54: Evidence Flow and Collaborative Memory

Let an evidence item be e=(x,s,o,r,t,a,q,d), where x is content, s source, o owning organ, r recipient scope, t event/valid time, a authority class, q uncertainty metadata, and d dependency lineage.

## 1. Evidence utility
For task Y and receiver knowledge K_R, define incremental value:
I_e = E[L(Y | K_R)] - E[L(Y | K_R,e)].
Positive I_e means the item reduces expected task loss. Payload size and latent dimensionality are not proxies for I_e.

## 2. Causal sender contribution
Compare:
- e_sender: actual sender evidence;
- e_other: another task's matched message;
- e_self: receiver-generated substitute under equal compute;
- e_null: no message.

A sender-specific contribution requires:
Delta_sender = E[L(Y|K_R,e_self)] - E[L(Y|K_R,e_sender)] > 0,
with confidence intervals and matched compute, bytes, latency and verifier budget. This is stricter than message-presence effects.

## 3. Information coverage
For task-relevant facts F, define coverage:
Cov = sum_i w_i 1[status_i=known-and-supported] / sum_i w_i.
Status must distinguish known, unknown, absent-after-check, inaccessible, and not-checked. A missing message is not a negative fact.

## 4. Memory admissibility
Admit(e,R,t) = Scope(e,R) AND Authority(e) AND ValidTime(e,t) AND ProvenanceComplete(e) AND IntegrityValid(e).
These deterministic predicates do not prove semantic truth; semantic support remains a separate score and may be unresolved.

## 5. Contradiction preservation
For claims c_i,c_j about the same proposition, retain both when sources conflict. A [CURRENT] pointer is selected only under declared authority/time rules; historical claims remain addressable. Do not collapse disagreement into majority vote.

## 6. End-to-end communication cost
Cost = alpha*FLOPs + beta*bytes + gamma*wall_time + delta*memory + epsilon*verifier_cost + zeta*energy.
Report the vector as well as any scalarization. A method cannot claim efficiency by reducing tokens while exploding hidden-state payload or compute.

## 7. Revocation closure
If memory node m is revoked, invalidate every descendant whose derivation depends on m, including summaries, caches, latent states and decisions where lineage is known. Unknown lineage is a residual risk, not proof of successful deletion.
