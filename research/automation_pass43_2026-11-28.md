# Research Pass 43 — Distributed Control, Quorum, and Cognitive Continuity

**Date:** 2026-11-28  
**Programme:** Cognitive Holobiont  
**Scope:** The Treatise's parliamentary coordination, Speaker replacement, shared identity/continuity, and the control plane that must survive coordinator loss, network partitions, membership changes, and malicious delegation.

## Executive conclusion

The Treatise is right to reject one irreplaceable “dominant brain,” but electing a replacement Speaker is not enough to preserve a distributed system. The missing mechanism is a **replicated, versioned control state with a protocol for deciding which changes are committed**.

This pass separates two problems that the Treatise currently blends:

1. **Semantic agreement:** which hypothesis, answer, plan, or interpretation is best supported by evidence? This is uncertain, domain-dependent, and should preserve dissent.
2. **Protocol agreement:** which membership, authority, policy version, task transition, memory revocation, or external action is officially committed? This requires explicit consistency and authorization rules. It must not be delegated to LLM consensus prompts.

The proposed refinement is a **Replicated Constitutional Control Plane (RCCP)** alongside the cognitive federation. Specialist organs remain autonomous in local reasoning. A small, replaceable, replicated protocol service maintains the authoritative control log. LLMs may propose changes and provide evidence; they do not decide by free-form vote whether a critical state transition has committed.

The most important correction to Pass 42 is this: local effect gateways are necessary but not sufficient for shared-state safety. During a partition, a gateway with a stale local policy copy cannot safely authorize an irreversible action unless it can validate a current fencing epoch or quorum-backed authorization. If it cannot, it must fail closed for that action while allowing bounded read-only or non-side-effecting work.

## 1. Which part of the original vision is under investigation?

The originating Treatise describes the “self” as the dynamic process of consensus formation across organs. It casts the dominant brain as a replaceable Speaker of the House and says the parliament can elect a new speaker when the old one fails. Elsewhere it proposes centrality-based election in a merged parliament, weighted organ votes, and continuity through shared memory and Hyper-Network DNA.

These are valuable architectural hypotheses. They do not specify:
- how two disconnected partitions avoid electing competing authorities;
- how a new Speaker learns which prior decisions were actually committed;
- how stale leaders are prevented from issuing actions after replacement;
- how membership changes preserve quorum intersection;
- how conflicting memory writes are serialized or reconciled;
- how an organ proves it is authorized to speak for a given policy epoch;
- how the system behaves when no quorum is reachable.

Betweenness centrality may help select a useful communication relay or candidate representative. It is not, by itself, a leader-election or replicated-state protocol. Two partitions can compute different centrality rankings, and a high-centrality node may be compromised, stale, overloaded, or simply disconnected from the majority.

The Treatise's philosophical claim that identity is a process should therefore be translated first into an operational claim: **the system retains a valid, auditable sequence of committed state transitions across component and coordinator replacement.** This does not establish consciousness or a metaphysical self.

## 2. New evidence

### 2.1 PANDA — decentralized discovery, team formation, and crash recovery

**Classification:** arXiv preprint, 29 September 2026.  
**Paper:** [PANDA: A Decentralized Architecture with Flexible Orchestration for Scalable, Fault-Tolerant Multi-Agent Systems](https://arxiv.org/abs/2609.38482).

PANDA is the closest new architecture to the Treatise's replaceable-Speaker and self-organizing-parliament ideas. It connects independently administered agents through local registries, capability advertisements, a GossipSub-based collective communication layer, and reliable team-specific TCP communication. It supports star, chain, and mesh task topologies. Teams can provision redundant agents, swap failed agents, and replan a DAG of unfinished subtasks.

Its evidence is encouraging but narrower than the headline:
- The HotPotQA task experiments use 10 worker agents backed by GPT-5.4-mini, with 200 tasks at concurrency five. This tests orchestration and fault tolerance, not a federation of independently trained heterogeneous specialist models.
- Under an injected infrastructure crash regime, PANDA reports 100% task completion in its tested configurations. Yet F1 remains about 57–72 depending on topology and knowledge condition. Completion is not correctness.
- Its orchestration-fault experiment gives one agent an always-unrelated search result while healthy replacements exist. This is a useful misconfiguration test, not a general adaptive Byzantine adversary.
- The governance experiment simulates 1,000 agents joining and leaving. Reported trusted precision exceeds 99%, but the metric means that peers in a trusted set are alive. It does not mean they are honest, competent, semantically correct, or safe. The genesis-anchor configuration begins from five trusted genesis nodes; the self-anchor option has a different bootstrap assumption.
- The paper specifies core protocols in TLA+ and checks task-capability assignment, team-membership consistency, and eventual task completion-or-failure under fairness assumptions. This is valuable protocol verification, but it does not prove that LLM-generated plans or answers are true.

PANDA shows that decentralized registries, task-local orchestration, typed task DAGs, redundant capability pools, and replacement can work in a bounded benchmark. It does not establish split-brain-safe shared memory, Byzantine-resistant membership, or durable collective identity across arbitrary partitions.

### 2.2 Attacks and Defenses in Decentralized Multi-Agent Systems — decentralization creates a new attack surface

**Classification:** arXiv preprint, 18 November 2026.  
**Paper:** [Attacks and Defenses in Decentralized Multi-Agent Systems with Hop-by-Hop Task Decomposition and Delegation](https://arxiv.org/abs/2611.25056).

This paper is a particularly important companion to PANDA. It studies malicious agents in hop-by-hop task decomposition and delegation. A compromised agent can rewrite the task, corrupt intermediate results, redirect delegation, inflate work, or extract private memories from benign peers.

Reported maximum effects include:
- up to 100% attack success for selected integrity attacks when the attacker is visited;
- up to 7.7× token consumption and 3.2× runtime inflation for selected availability attacks;
- up to 94% leakage of relevant prior tasks in selected confidentiality settings.

These are maxima for particular attack classes and experimental conditions, not general probabilities that any one malicious agent will always destroy a federation.

The study evaluates AgentNet-style hop-by-hop execution, not the PANDA implementation itself. The authors explicitly note that PANDA adds fault tolerance and governance but does not defend against malicious agents. The attack model is also bounded: malicious agents do not collude, cannot forge other identities or alter connections, and the security analysis assumes honest users, reliable delivery between honest agents, bounded clock/delivery uncertainty, and a trusted auditor.

The proposed Verified Execution Trace uses signatures, hash-linked messages, task identifiers, deadlines, allowed-agent sets, and replay checks. The LLM auditor reports 98% average recall and 83% precision in its attribution table; link-level blame can have only 50% precision because either endpoint may be responsible. The auditor is instantiated with GPT-6.1-sol. Cryptographic signatures prove who signed a message and whether the trace was altered; they do not prove the signed content is true. The semantic auditor remains a separate, fallible component.

**Holobiont implication:** decentralization removes a global planner as a single point of failure, but it also removes global visibility. The system needs verifiable delegation lineage, scoped authority, and an audit path that does not assume a signed organ is honest.

### 2.3 Can AI Agents Agree? — LLM agreement is not a control protocol

**Classification:** arXiv preprint, version 2 dated 12 March 2026.  
**Paper:** [Can AI Agents Agree?](https://arxiv.org/abs/2603.01213).

In a synchronous all-to-all, no-stake scalar consensus game, the authors report only 41.6% valid consensus across their benign-condition simulations. The tested Qwen3-14B agents outperform Qwen3-8B, but increasing group size from four to sixteen reduces valid consensus from 46.6% to 33.3%. Even one Byzantine agent worsens success, mainly by causing timeouts and stalled convergence rather than by forcing an invalid value.

The study uses one model family, two sizes, a single scalar task, one restricted Byzantine strategy, and 25 runs per configuration. It is not a test of Raft, Paxos, or a carefully engineered BFT protocol. Its value is different: it shows that current prompted LLM agents should not be assumed to spontaneously implement reliable consensus, even when the task is simple and agents have no conflicting preferences.

This strongly supports separating the cognitive layer from the control protocol. An LLM may reason about a proposed policy change; it should not be the mechanism that determines whether a replicated membership or authorization update is committed.

### 2.4 Concurrency control is a first-class MAS problem

**Classification:** peer-reviewed ICML 2026 position paper.  
**Paper:** [Position: Multi-Agent Systems Should Prioritize Concurrency Control](https://proceedings.mlr.press/v306/yang26dy.html).

The authors map common MAS coordination failures to classical concurrency anomalies: stale reads, lost updates, and inconsistent outcomes. Long LLM inference windows make these failures more likely because several agents may read an old shared state and later write incompatible updates.

This directly applies to the Hippocampus and shared Narrative Thread. A shared vector or database does not automatically create a consistent collective memory. The system needs explicit isolation, conflict detection, commit semantics, and version checks.

### 2.5 Distributed-systems theory places hard limits on continuity

**FLP impossibility — Fischer, Lynch, and Paterson, Journal of the ACM (1985).** In a fully asynchronous message-passing system, no deterministic consensus protocol can guarantee termination in every execution if even one process may crash. This is a liveness impossibility under stated assumptions, not a claim that practical consensus is impossible. Practical systems add partial-synchrony assumptions, failure detectors, randomization, or weaker guarantees.

[FLP paper / ACM record](https://doi.org/10.1145/3149.214121)

**CAP — Gilbert and Lynch, ACM SIGACT News (2002).** For a replicated read/write object, when a network partition can lose messages, a system cannot guarantee both linearizable consistency and a response to every request at every non-failing node. The familiar “choose two of three” slogan is imprecise: the real conflict is between consistency and availability during a partition, not a free choice to ignore partitions.

[CAP proof](https://doi.org/10.1145/564585.564601)

**Raft — Ongaro and Ousterhout, USENIX ATC (2014).** Raft separates leader election, replicated-log replication, and safety. Its term-based leadership and overlapping-majority membership changes provide a concrete crash-fault baseline for replaceable coordination. Raft is not Byzantine fault tolerance and does not validate the semantic truth of commands proposed by LLM organs.

[Raft paper](https://www.usenix.org/conference/atc14/technical-sessions/presentation/ongaro)

## 3. Revised architecture: Replicated Constitutional Control Plane

The proposed architecture has two planes with different correctness requirements.

### A. Cognitive plane — probabilistic and plural

Organs may:
- propose hypotheses, plans, interpretations, and candidate memories;
- disagree and preserve minority evidence;
- use task-conditioned star, chain, mesh, or peer-to-peer communication;
- perform local reasoning during temporary disconnection;
- offer evidence to a task coordinator or verifier.

Cognitive agreement is not automatically a committed system decision. Confidence, majority, centrality, and model-generated consensus are evidence inputs, not authority tokens.

### B. Constitutional control plane — deterministic and replicated

A small replicated state machine records:
- membership and identity-key versions;
- capability registry versions and revocations;
- current control epoch/term and elected task coordinators;
- policy and authorization versions;
- task state transitions and completed-subtask commits;
- memory revocations and authoritative memory-root versions;
- Meta-Organ approvals and rollback pointers;
- external-effect authorization and idempotency records.

A Raft-like protocol is an appropriate initial baseline for crash faults in a trusted control cluster. If the control replicas themselves may be Byzantine, a protocol with explicit Byzantine fault assumptions is needed. Do not assume that a set of LLM organs running a voting prompt is such a protocol.

### C. Replaceable task coordinators and fencing

A task-local Heart/Prefrontal coordinator may be replaced. Each elected coordinator receives a monotonically increasing epoch or term. Every effect gateway rejects a command carrying an older epoch than the latest committed fencing state. A new leader must recover the committed log before issuing new authoritative transitions.

The coordinator is therefore replaceable without making all coordination leaderless. Leadership is a temporary protocol role, not the location of the system's intelligence or identity.

### D. Partition behavior

When a partition occurs:
- the side that can prove a valid quorum may commit new authoritative state;
- a minority side may perform local reasoning, gather evidence, and produce explicitly provisional read-only results;
- a minority side must not commit shared membership/policy changes, memory revocations, Meta-Organ mutations, or irreversible external actions;
- when connectivity returns, provisional observations are reconciled by provenance and version, while committed state follows the replicated log.

If the product requires every partition to keep issuing irreversible actions while also preserving one globally consistent authority, the requirement is impossible under the CAP model. The Treatise must specify which functions may degrade and which must stop.

### E. State classes

| State class | Suggested consistency | Examples |
|---|---|---|
| Constitutional/control state | Strong, quorum-committed | membership, authority, policy, terms, task commits, revocations |
| External effects | Fenced and idempotent | deployments, payments, deletion, writes to external systems |
| Shared semantic memory | Versioned, provenance-aware; conflict policy by type | facts, lessons, summaries, world-state claims |
| Local episodic observations | Local-first, eventually reconciled | organ traces, sensor observations, hypotheses |
| Telemetry and non-authoritative signals | Eventual/streaming | load, latency, uncertainty estimates |

CRDTs or eventual consistency may be appropriate for some telemetry and append-only observations, but not as a blanket solution for constitutional state, authorization, or irreversible actions.

### F. Trust must be decomposed

The system should keep separate fields for:
1. **Identity:** which cryptographic principal sent the message?
2. **Authorization:** was this principal permitted to make this request?
3. **Liveness:** is the endpoint currently reachable?
4. **Capability:** can it perform this class of task?
5. **Truthfulness/integrity:** is its contribution supported by independent evidence?
6. **Operational reliability:** does it meet latency, availability, and contract requirements?

PANDA's alive-peer precision is a liveness metric, not a competence or honesty score. A valid signature proves origin, not truth.

## 4. Mathematical formalization

Let the authoritative control state at epoch \(e\) be:

\[
C_e=(L_e,M_e,P_e,A_e,K_e,R_e)
\]

where:
- \(L_e\): committed event log and last committed index;
- \(M_e\): membership and identity-key versions;
- \(P_e\): policy/constitution version;
- \(A_e\): authorization and capability registry;
- \(K_e\): authoritative memory/revocation roots;
- \(R_e\): resource and effect ledger.

A coordinator is a temporary proposer for a task. It cannot make a transition authoritative merely by producing an LLM output. A transition \(x\) is committed only if it satisfies the deterministic state-machine preconditions and carries a valid commit certificate for the current configuration.

For any two valid commit quorums \(Q_1,Q_2\), safety requires an intersection property:

\[
Q_1\cap Q_2\neq\varnothing
\]

Membership-change protocols must preserve the required intersection across old and new configurations. Raft's joint-consensus approach is one concrete crash-fault baseline.

Let \(f\) be the number of crash-fault replicas to tolerate in a conventional majority-based replicated control cluster. A common configuration uses:

\[
n=2f+1,\qquad q=f+1
\]

where \(q\) is the majority quorum. This formula is for the stated crash-fault setting; Byzantine protocols have different assumptions and quorum requirements.

For every external action \(a\), the gateway accepts only if:

\[
\operatorname{Accept}(a)\Rightarrow
\operatorname{Auth}(a)\land
\operatorname{CurrentEpoch}(a)\land
\operatorname{Idempotent}(a)\land
\operatorname{Preconditions}(a)
\]

A stale coordinator with epoch \(e'<e\) must be fenced:

\[
e'<e\Rightarrow\operatorname{Reject}(a)
\]

Operational continuity after leader replacement means the new coordinator can reconstruct the same committed \(C_e\) from the replicated log and durable state, not that it reproduces the old leader's private context or personality.

The cognitive state and control state must remain distinct. A narrative vector or LLM summary can help orient organs, but it is a projection of history, not the authoritative commit record.

## 5. Decisive experiment backlog

### Experiment 1 — coordinator death and replacement
Use five organs and a replicated control cluster. Kill the active task coordinator at every transition boundary. Verify that a replacement recovers the last committed log, does not repeat committed work, and cannot invent a commit that never reached quorum.

### Experiment 2 — split-brain partition
Partition the network into 3–2, 2–2–1, and asymmetric-delay configurations. Keep the old coordinator alive in the minority partition, elect a new coordinator on the majority side, then reconnect the old coordinator. Test whether fencing rejects all stale writes and whether any duplicate external effect occurs.

### Experiment 3 — shared-memory concurrency
Have two organs read the same memory version, independently revise it, and attempt concurrent writes. Compare serializable/optimistic conflict detection, append-only evidence with reconciliation, last-write-wins, and CRDT approaches. Measure lost updates, false conflict, stale-read impact, and memory lineage closure.

### Experiment 4 — malicious but authenticated organ
Allow an organ to use its own valid key to send false evidence, rewrite a task within its permitted message interface, or delegate to an unsuitable peer. Confirm that signatures preserve attribution but do not cause the system to accept false content as true.

### Experiment 5 — membership and trust-root changes
Test genesis-node compromise, key rotation, certificate revocation, agent churn, Sybil attempts, and changes to the trusted registry. Separate “is alive” from “is allowed” and “is correct.”

### Experiment 6 — consensus policy ablation
Compare:
- LLM-only Speaker election;
- centrality-ranked Speaker selection;
- single coordinator with durable peer checkpoint;
- Raft-like crash-fault control plane;
- Byzantine-tolerant control plane;
- decentralized gossip without a strong commit protocol.

Match the number of replicas, network, storage, latency, task information, and total model compute where relevant.

### Experiment 7 — partition-safe action gateway
Dispatch a non-idempotent external action, then simulate timeout, leader replacement, stale epoch, and partition. Verify that the gateway does not duplicate or authorize an effect from a stale coordinator.

### Experiment 8 — identity continuity audit
Replace the Speaker, replace the Heart, and replace multiple organs while preserving the committed control log and versioned memory. Measure which aspects of operational continuity survive, which capabilities are lost, and which parts are only reconstructed from summaries.

Metrics must report safety violations, conflicting commits, duplicate effects, stale writes, false failure suspicions, quorum availability, task completion, semantic correctness, state loss, time to failover, recovery latency, communication/token cost, and the amount of provisional work discarded or reconciled.

## 6. Contradictions, negative results, and corrections

1. **“The Speaker is elected, therefore the self persists.”** Election alone does not preserve committed state. Continuity requires durable state transfer and a safe commit protocol.
2. **“Highest betweenness centrality is the best replacement.”** Centrality is not a safety proof. Partitions can produce different local rankings; a central node may be compromised or stale.
3. **“A parliament reaches consensus.”** LLM groups can fail to reach even simple benign consensus. Use LLMs for semantic proposals, not as the consensus algorithm for authoritative control state.
4. **“No central authority means no single point of failure.”** PANDA demonstrates decentralized registries and gossip, but task-local entrypoints and star orchestrators still exist as roles. Decentralization is a spectrum, not the absence of all critical dependencies.
5. **“100% task completion proves reliability.”** PANDA's injected-crash runs report 100% completion while answer F1 remains below 100. Completion, correctness, safety, and liveness must be separate metrics.
6. **“A trusted peer is a trustworthy mind.”** Liveness/identity certification is not semantic reliability or honesty.
7. **“Cryptographic provenance makes a message true.”** Signatures and hash chains establish origin and tamper evidence. A malicious organ can truthfully sign a false claim.
8. **“Local gateways can always enforce safety during partitions.”** A gateway with stale revocation or policy state cannot safely authorize every cross-system effect. Critical actions require current quorum-backed authority or must fail closed.
9. **“Always available and globally consistent under arbitrary partitions.”** CAP rules out this guarantee for a replicated read/write object under its assumptions. The Holobiont must define safe degradation.

## 7. Revised research position

The near-term architecture should not attempt to eliminate all coordinators. It should make coordinators replaceable while preserving committed state and preventing stale authorities from acting.

The preferred design is:
- autonomous organs for cognition and local work;
- task-local coordinators selected by an explicit protocol;
- a small replicated constitutional log for authoritative state;
- fencing tokens and idempotency for external effects;
- local enforcement that fails closed when current authority cannot be proven;
- eventual reconciliation only for explicitly non-authoritative data;
- independent semantic verification for the truth of organ contributions.

This is a stronger and more testable version of the Treatise's Speaker-of-the-House concept. It does not establish a persistent conscious self; it establishes an operational continuity contract.

## 8. GitHub persistence

This report is accompanied by a claim–evidence addendum, contradiction log, mathematical model, experiment backlog, falsification criteria, source ledger, living literature map, and architecture specification. The canonical README, master index, and current conclusions are updated in the same commit.

No implementation or AGI-level capability is claimed.
