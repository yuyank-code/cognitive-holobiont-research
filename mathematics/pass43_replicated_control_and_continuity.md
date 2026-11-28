# Mathematical Formalization — Pass 43: Replicated Control and Continuity

## 1. Separate semantic and protocol state

Let the cognitive hypothesis state be \(H_t\), which may contain competing claims, evidence, uncertainty, and dissent. It is not required to be globally agreed or linearizable.

Let the authoritative control state be:

\[
C_e=(L_e,M_e,P_e,A_e,K_e,R_e)
\]

where:
- \(L_e\): committed event log and commit index;
- \(M_e\): membership and identity-key versions;
- \(P_e\): policy/constitution version;
- \(A_e\): authorization and capability registry;
- \(K_e\): authoritative memory and revocation roots;
- \(R_e\): resource and external-effect ledger.

The current epoch/term is \(e\). A coordinator is a temporary proposer; it does not own \(C_e\).

## 2. Quorum intersection

For any two valid commit quorums \(Q_1,Q_2\), safety requires:

\[
Q_1\cap Q_2\neq\varnothing
\]

Membership-change protocols must preserve the appropriate intersection across old and new configurations. Raft's joint-consensus membership transition is a crash-fault baseline.

For a conventional majority-based crash-fault cluster tolerating \(f\) crash failures:

\[
n=2f+1,\qquad q=f+1
\]

This is not a Byzantine threshold. Byzantine protocols have different assumptions and quorum requirements.

## 3. Commit predicate

A proposed transition \(x\) is authoritative only if:
1. its schema and deterministic preconditions validate;
2. the proposer is authorized in the current policy version;
3. the transition is ordered in the committed log;
4. a valid quorum certificate exists for the active configuration;
5. the transition does not violate a previously committed invariant.

An LLM-generated vote is not a commit certificate.

## 4. Fencing

Every coordinator receives a monotonically increasing epoch \(e\). Every side-effect gateway stores the greatest accepted committed epoch \(e_{\max}\).

\[
e<e_{\max}\Rightarrow\operatorname{Reject}(a)
\]

A side effect is accepted only when authorization, current epoch, preconditions, idempotency, and any required approval all validate:

\[
\operatorname{Accept}(a)\Rightarrow
\operatorname{Auth}(a)\land
\operatorname{EpochValid}(a)\land
\operatorname{Pre}(a)\land
\operatorname{Idempotent}(a)
\]

The exact enforcement protocol must ensure a gateway cannot accept a stale token after a newer epoch is committed. If it cannot prove freshness during a partition, it must fail closed for the protected action.

## 5. Partition modes

Let \(Q(N)\) mean a node can prove access to a valid commit quorum for the current membership configuration.

\[
Q(N)=1 \Rightarrow \text{authoritative commits may proceed}
\]

\[
Q(N)=0 \Rightarrow \text{no new critical shared-state commit}
\]

A minority partition may continue local inference and collect provisional observations, but it cannot commit membership, policy, revocation, or irreversible side-effect state.

This is a deliberate consistency-over-availability choice for critical state, not a claim that all reasoning must stop.

## 6. Continuity

Operational continuity across coordinator replacement requires:

\[
C_{e+1}=\operatorname{Apply}(C_e,\Delta_{e+1})
\]

where \(\Delta_{e+1}\) is a valid committed log transition. The new coordinator must recover the committed prefix and must not accept uncommitted state from the failed leader as authoritative.

The Narrative Thread may be reconstructed as a lossy context projection:

\[
N_t=\operatorname{Project}(L_{\leq t},H_{\leq t},M_t)
\]

but \(N_t\) is not the authoritative log. A summary or latent vector cannot replace provenance, commit order, or revocation history.

## 7. Liveness assumptions

FLP shows that deterministic consensus cannot guarantee termination in every fully asynchronous execution with one crash fault. Practical protocols obtain liveness only under additional assumptions such as eventual synchrony, failure-detector behavior, or randomization. The Holobiont must state those assumptions rather than promise unconditional continuity.

## 8. Reliability metrics

Report separately:
- safety: conflicting committed states, stale-authority actions, duplicate effects;
- liveness: quorum availability, task completion-or-abort, time to elect;
- semantic quality: correctness, calibration, evidence coverage;
- continuity: committed-state loss, replayed work, memory-lineage closure;
- cost: control messages, bytes, latency, tokens, storage, verifier calls.

Never collapse task completion, semantic correctness, and protocol safety into one score.
