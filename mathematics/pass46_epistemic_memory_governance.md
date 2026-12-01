# Mathematical Formalization — Pass 46: Epistemic Memory Governance

## 1. Memory object

Represent a memory claim as:

M = (id, claim, origin, writer, scope, purpose, time, version, parents, relations, state)

where:
- origin identifies the source artifact or observation;
- writer identifies the organ/principal and authority epoch;
- scope and purpose describe allowed readers and uses;
- time contains event time, observation time, and valid-time interval;
- parents and relations encode derivation and dependencies;
- state is a vector, not one scalar.

## 2. Orthogonal state dimensions

Let:

S(M) = (T, E, A, L)

- T: temporal status — current, historical, superseded, or time-unknown.
- E: epistemic status — asserted, supported, disputed, refuted, retracted, or unknown.
- A: authorization — allowed, denied, or unresolved for a specific principal, task, and action.
- L: lineage — complete, partial, or broken.

Causal use is not included in S(M): it must be tested by interventions on the retrieval/context pipeline.

## 3. Admissibility

For query q, principal p, task purpose u, and action risk r:

Admit(M | q,p,u,r) = ScopeAllowed(M,p,u) AND LifecycleAllowed(M,q) AND LineageAdequate(M,r) AND ConstraintConsistent(M,q)

If any hard permission predicate is false, relevance and confidence cannot override it. If a required predicate is unknown, the memory is unresolved and must not be exposed for a protected action.

## 4. Derived-memory constraints

For a derived claim D with source claims M1...Mn:

- Every derivation edge must be retained.
- The derived claim must not gain broader permissions than its source material unless an explicit declassification operation is recorded.
- If claim-level segmentation is unavailable, use the most restrictive source scope.
- A source retraction or supersession propagates through dependency edges, but historical records remain addressable for historical queries.

## 5. Temporal and epistemic resolution

A new record N can:
- support M;
- contradict M;
- supersede M for a defined interval or slot;
- derive from M;
- be unrelated to M.

Do not use last-write-wins for all conflicts. If authority, time interval, and evidence do not establish a winner, preserve both claims as disputed/unresolved.

## 6. Provenance versus causal dependence

Let Y be a generated claim and C a cited source. Citation support asks whether C is consistent with Y. Causal reliance asks whether changing or removing C changes the answer in the expected direction.

A practical intervention compares:
- original evidence;
- source-value substitution;
- source removal;
- matched irrelevant evidence;
- raw-history access versus summary-only access.

No single attribution score should be treated as ground truth until validated against these interventions.

## 7. System-level objective

Maximize task utility and memory efficiency subject to hard constraints:

- zero unauthorized prompt exposure in the declared threat model;
- bounded unsafe memory-set rate;
- required-evidence recall above a predeclared threshold;
- bounded stale-premise reuse;
- preserved historical-query accuracy;
- complete lineage for high-risk claims;
- explicit abstention when conflict or admissibility is unresolved.

Report the Pareto frontier across answer utility, memory safety, latency, storage, update cost, and auditability. Do not optimize one scalar trust score.
