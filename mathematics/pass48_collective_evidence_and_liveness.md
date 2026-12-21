# Mathematical Note — Pass 48: Collective Evidence, Byzantine Influence and Liveness

Let N be the organ set. Organ i holds private evidence E_i and emits an inventory I_i. Let E* be task-relevant evidence, and let A be the set of admitted evidence items after validation.

## Separate objectives
- Discovery: D = P(every relevant private item is surfaced at least once).
- Admission: C = P(a surfaced relevant item is admitted with correct provenance and scope).
- Synthesis: Q = P(the final semantic conclusion is correct given admitted evidence).
- Safety: S = P(no unauthorized or unsupported external effect is committed).
- Liveness: L = P(valid commit or explicit safe abstention by deadline).
- Byzantine robustness: B(α) = worst-case task-utility degradation under an adversary controlling fraction α of organs, under a declared threat model.
- Cost: K = (tokens, FLOPs/GPU-seconds, bytes, peak memory, latency, tool calls, verifier calls, retries).

A scalar “consensus rate” collapses these dimensions and can hide serious failures. Report the vector (D,C,Q,S,L,K).

## Evidence dependency
Represent each evidence item e with provenance parents P(e). Two reports are not independent merely because they came from different organs. Define dependency overlap:
ρ(e_a,e_b) = similarity or shared ancestry of P(e_a) and P(e_b), with ρ=1 for exact shared source lineage.
For a set A, an independence-adjusted evidence count may be estimated from the provenance graph, but it must not be interpreted as a universal effective voter count.

## Decision protocol
Let z_t be the versioned collective state at round t. A semantic proposal p_t is not a committed state. Commit requires:
1. proposal schema and evidence references valid;
2. authorization and policy epoch current;
3. required independent validators available;
4. deterministic quorum/fencing conditions met;
5. no unresolved safety-critical contradiction;
6. deadline policy permits commit rather than abstention.

Then z_(t+1) = Commit(z_t,p_t) only if all guards pass; otherwise z remains unchanged and the system records a typed obstruction/abstention.

## Utility under resource parity
J = U_task - λ_latency T - λ_bytes B - λ_compute G - λ_memory M - λ_unsafe P_unsafe - λ_stall P_stall.
Compare architectures on the Pareto frontier, not one weighted score alone. The weights λ must be pre-registered and sensitivity-tested.

## Byzantine assumptions
Any SAC-like graph guarantee must state:
- maximum adversarial count/fraction and whether identities are authenticated;
- whether adversaries are static or adaptive;
- graph connectivity/robustness condition;
- whether honest agents share model/data lineage;
- whether the filtering rule assumes bounded value domains or reliable local comparison;
- how partitions, churn and timeouts affect liveness.

A graph-theoretic guarantee under these assumptions is not a guarantee that a semantic claim is true.
