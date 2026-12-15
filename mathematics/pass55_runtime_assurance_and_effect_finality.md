# Pass 55 — mathematical notes: runtime assurance and effect finality

Let a trace be \(\tau=e_1,\ldots,e_n\), with each event carrying authenticated task, principal, organ, authority epoch, action, arguments, provenance, time, approval, resource and receipt fields.

A finite-trace safety property \(\varphi\) is violated when a bad prefix has occurred. A runtime monitor can report violation only when the relevant predicates are observable and correctly grounded. This does not imply the natural-language policy was correctly compiled into \(\varphi\).

## Monitorability versus enforceability
- Monitorability: can a finite observed prefix determine that a safety property has been violated?
- Enforceability: can a gate prevent the forbidden transition before the external effect occurs?
- Recoverability: after a transition, is there an authorized compensating transition?
These are distinct.

For proposed effect \(a\), current state \(s\), task \(t\), authority epoch \(v\):
\[
Allow(a,s,t,v)=P_{auth}\land P_{scope}\land P_{fresh}\land P_{pre}\land P_{budget}\land P_{policy}.
\]
The predicates must be evaluated by a deterministic enforcement component over authenticated inputs where possible. Semantic policy compilation remains a fallible upstream process.

## External-effect uncertainty
A timeout yields an observation \(o=unknown\), not \(o=failed\). Define effect state:
\[
E\in\{not\_sent, pending, committed, rejected, unknown\}.
\]
A retry from unknown is safe only if a destination idempotency key, durable transaction ID, or authoritative reconciliation proves it cannot duplicate the effect. Otherwise protected actions pause.

## Verifier tax
\[
T_v=U_{SC}^{base}-U_{SC}^{verified},
\]
where \(U_{SC}\) is utility of tasks completed both safely and correctly. Also report unsafe effect rate and false-block rate; a zero-action policy is not a successful verifier.

## Assurance boundary
A formal proof is conditional on:
1. correctness of the formal specification;
2. completeness and authenticity of the event trace;
3. correctness of the monitor implementation;
4. enforcement at the actual effect boundary;
5. correctness of tool/receipt semantics;
6. declared fault assumptions and trust roots.

No theorem about the monitor implies that these assumptions hold in deployment.
