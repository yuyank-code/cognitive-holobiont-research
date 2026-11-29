# Cognitive Holobiont Research — Pass 44
## Operational continuity across model, harness, memory, host, and organ replacement

**Date:** 2026-11-29  
**Research question:** When an organ, model backend, harness, host, or interaction surface is replaced, what exactly must remain continuous for the Cognitive Holobiont to preserve its operational lineage—and how do we detect when behavior, memory meaning, or external effects have silently changed?

## 1. Why this part of the Treatise matters

The Treatise describes a persistent federation whose organs may fail, be repaired, replaced, or reorganized while the larger system continues. Pass 43 established a replicated control plane for committed state and replaceable task coordinators. That is necessary but insufficient: a new coordinator can recover the same log while a replacement model interprets memory differently, forgets a procedural constraint, routes work to a different organ, or performs a different action.

This pass therefore separates **operational lineage continuity** from **behavioral continuity**. It also examines memory portability and exactly-once external effects, because both can fail silently during migration.

The target is not metaphysical identity or consciousness. It is a testable contract for preserving attributable state, capability, policy behavior, and external-effect history across component replacement.

## 2. New evidence

### 2.1 Runtime-independent persistent agents: separate the persistent substrate from the executor

**Runtime-Independent Persistent Agents: Preserving Identity, Memory, and Code Across Models, Harnesses, and Servers** (Zhao & Zhao, arXiv:2609.00546; preprint).

The paper defines a continuity-bearing substrate:
\[
P_t=(I_t,M_t,B_t)
\]
where identity representation, private durable memory/workflow state, and versioned executable body are distinct from the replaceable execution substrate:
\[
E_t=(R_t,H_t,D_t)
\]
for reasoner/model, harness, and host. Interaction surfaces (chat, API, UI) are another replaceable binding.

It specifies six invariants: identity/lineage, memory ancestry, body revision, continuation authority, capability-delta visibility, and separation of self-description from deployment labels. Its migration protocol is **quiesce/fence → checkpoint → validate → bind → rehydrate → verify/resume**. The source remains authoritative until target verification and promotion; a stale source is fenced after target authority is granted.

The Enoch reference implementation reports 833 core tests and 92 separately executed provider/library tests in a frozen snapshot. It demonstrates state migration/rollback tests, Telegram/Slack chat surfaces, launchd/systemd service surfaces, and individual-axis operational substitutions. But the frozen snapshot has only a contract-level alternate runtime provider; it does not establish equal behavior across arbitrary models/harnesses, a full combined migration matrix, or behavioral identity fidelity. The authors explicitly distinguish authorized system continuity from behavioral identity fidelity and state that the latter is not yet benchmarked.

**Holobiont implication:** a model or Heart can be replaced without necessarily creating a new operational instance, but only if identity lineage, memory ancestry, body revision, and continuation authority are preserved. This is a systems-level identity definition, not evidence of subjective continuity.

Sources: [arXiv paper](https://arxiv.org/abs/2609.00546), [Enoch reference implementation](https://github.com/our-ark/enoch). See also the paper's migration invariants and implementation evidence in the source ledger.

### 2.2 Model replacement can change behavior even when all external state is identical

**Towards Identity-Preserving LLM Agents under Model Transition** (Kang et al., arXiv:2611.10628; submitted 7 November 2026; preprint).

Across 5,760 compliance-testing runs, 12 regulated domains, and three open-weight model families, the authors hold persona, memory, and rules fixed while replacing the backend model. Two of three model pairs show statistically significant post-pressure compliance drift: 3.3 percentage points for GLM↔Gemma and 2.5 points for Gemma↔DeepSeek. GLM↔DeepSeek drift is 0.7 points and falls within the reported replication interval. Same-model reload differences are non-significant.

The most important methodological result is that all tested models verbally claimed strong/absolute compliance in 100% of runs, while observed post-pressure compliance differed (93.8%–97.1%). A verbal self-report therefore made every migration look successful; action-level evaluation exposed pair-dependent drift.

Limitations: one compliance benchmark, 96 scenario items, three open-weight models, multiple-choice actions, and a single external LLM judge (GPT-OSS-120B). The authors do not apply multiplicity correction across all pairwise comparisons. This is a preprint and does not establish general behavioral identity across all tasks or modalities.

**Holobiont implication:** keeping the same memory, persona, and constitutional text does not guarantee the same organ behavior. Every model transition is a capability/policy migration requiring action-level conformance tests. A replacement may preserve operational lineage while changing behavioral fidelity.

Source: [arXiv:2611.10628](https://arxiv.org/abs/2611.10628).

### 2.3 Memory portability depends on the representation and migration direction

**Does Your Agent's Memory Survive a Model Upgrade? A Controlled Study of Memory Portability** (Goyal & Ray, arXiv:2609.05339; under review).

This study uses 48 synthetic histories with randomized answer codes, two open-weight models (Llama-3.1-8B-Instruct and Qwen2.5-7B-Instruct-1M), and exact scoring rather than an LLM judge. It compares raw history, RAG chunks, model-written natural-language notes, and fixed-schema knowledge graphs.

Findings:
- Fixed-schema knowledge-graph accuracy changed by only +0.0004 ± 0.0020 after a writer swap in the tested setup.
- Free-form NOTES showed strongly direction-dependent changes: +9.91 points in one direction and −13.28 in the reverse direction. These are directional results; the study's pre-registered symmetric writer-swap contrast did **not** exceed its five-point decision threshold.
- A 50/50 mixed old/new embedding index recovered only 4.96 points of the 11.90-point gain achieved by full re-embedding; equal vector dimensions did not make the spaces compatible.
- Store-only repair of NOTES failed to reach the 90% recovery target in all 48 cases. Retaining raw source history enabled successful recovery in 34/48 cases for one tested direction.
- Diagnostic decomposition attributed most NOTES loss to information omitted during writing and most RAG loss to retrieval.

This is a carefully controlled but narrow synthetic stress test: 48 histories, one cross-family model pair, and a particular fixed schema. The NOTES-versus-KG comparison also differs in storage/read path, not just representation. It should motivate a Holobiont migration benchmark, not be treated as a universal ranking of memory formats.

**Holobiont implication:** preserve raw, provenance-bearing source events alongside summaries and semantic indexes. Treat summaries and embeddings as versioned projections. Re-embed fully when changing embedding spaces; never silently mix incompatible vectors because dimensions happen to match. Fixed schemas improve portability but cannot represent every future fact or relation.

Source: [arXiv:2609.05339](https://arxiv.org/abs/2609.05339).

### 2.4 Exactly-once external effects cannot be delegated to model reasoning alone

**Where Does Exactly-Once Live? Model, Harness, and Tool-Contract Effects on Duplicate Side Effects in LLM Agents** (Li, Microsoft Research / arXiv:2609.29095; September 2026 preprint).

LIMBO evaluates 25,930 episodes across six sandbox services, nine models, three production agent harnesses, two tool-contract variants, and twelve fault modes.

The locus of reliability depends on whether the effect is observable:
- If an immediate read-back can establish whether a write occurred, frontier models instructed to act exactly once duplicated a lost-acknowledgement write in 0.5% of episodes.
- When the request remained in flight or the transport delivered it twice, the same models duplicated in 56% and 74% of episodes.
- Offering an idempotency key on every write reduced the reported duplicate rate from 28% to 4%.
- The paper proves that verification-only policy cannot guarantee exactly-once behavior under late commits without a bound on in-flight time.
- Agents reported success in 90% of episodes in which they had duplicated an effect.

**Holobiont implication:** the Hand organ cannot infer that a timeout means “nothing happened.” The effect gateway and tool contract must provide idempotency keys, durable effect receipts, bounded in-flight semantics or reconciliation. If the destination offers none of these, high-risk actions must fail closed or require a human reconciliation path.

Source: [Microsoft Research publication page](https://www.microsoft.com/en-us/research/publication/where-does-exactly-once-live-model-harness-and-tool-contract-effects-on-duplicate-side-effects-in-llm-agents/) and [arXiv:2609.29095](https://arxiv.org/abs/2609.29095).

### 2.5 State-transfer boundaries need their own audit records

**Securing and Auditing Long-Horizon LLM Agents: State-Transfer Auditing and Controls in the Agent Harness** (Shah & Kathrotia, arXiv:2611.23346; submitted 17 November 2026; preprint).

This work identifies three failure classes at context/memory/environment transfers:
1. unchecked content admitted (for example, injected observations or unverified memory writes);
2. lossy rewriting (compaction drops constraints or consolidation removes source authority);
3. incomplete restoration (workspace rollback occurs while session history, memory writes, or inference-server KV state remains).

Its reference middleware tests 240 multi-step trajectories (120 benign, 120 fault-injected). The full transfer-audit schema reports 98.3% recall, 0% false-positive rate, 99.2% F1, and 98.3% step attribution in the reported controlled set; deterministic-only checks report 91.7% recall and 0% FPR. The paper reports microsecond-scale deterministic overhead across 20,000 invocations.

Limitations: controlled fault-injection trajectories, not broad live production workloads; semantic checks may require model calls; some commercial inference APIs hide server KV state; audit records themselves contain sensitive user data.

**Holobiont implication:** log not only model calls and tool calls, but also every transfer that changes the evidence available to an organ: retrieval, context assembly, compaction, memory write/consolidation, delegation, rollback, checkpoint, and model migration.

Source: [arXiv:2611.23346](https://arxiv.org/abs/2611.23346).

### 2.6 The harness itself can forget while model weights stay frozen

**Harness Continual Learning: Continual Adaptation Beyond Model Parameters** (Kang et al., arXiv:2608.19013; preprint).

HCL treats task interface, experience memory, capability map, and adaptive router as a jointly versioned learning state. An optimizer proposes changes, but a separate evaluator checks current-task improvement, historical anchors, and validity before commitment.

On ALFWorld, the plasticity-oriented variant reaches 62.98% final average with 10.94% average forgetting; the stability-oriented variant reaches 61.74% with 2.64% forgetting. On one textual stream, Plasticity-HCL reports 76.10% final average versus 68.85% for MemRL, but average forgetting is 0.40% versus 0.07%. The authors note that sampled anchors cannot guarantee zero test-set forgetting.

**Holobiont implication:** memory, router, prompts, skills, and task interface are not passive configuration. They are part of the learned system and can cause harness-level forgetting. Version and test the entire harness as a unit.

Source: [arXiv:2608.19013](https://arxiv.org/abs/2608.19013).

### 2.7 Event-sourced memory offers a useful, limited handoff pattern

**ESAA-Conversational** (dos Santos Filho, arXiv:2606.23752; preprint) separates raw visible turns (evidence), curated decisions (durable knowledge), tasks (operational continuity), and handoff views (entry point for a cold agent). It uses an append-only event log as source of truth and deterministic read-model projections.

Its 570-event self-referential development case shows heterogeneous coding agents using a shared log without direct agent-to-agent communication. However, the v1.1 implementation is Windows/PowerShell-oriented, captures visible text rather than hidden context/tool internals, and defers snapshots, cold replay, forensic hash chaining, and advanced redaction. Its write concurrency is serialized by a local lockfile rather than a distributed replicated log.

**Holobiont implication:** event sourcing is a useful foundation for memory lineage, but it must be combined with the Pass 35 Collective State Plane and Pass 43 replicated control semantics. A raw event is not automatically a true belief; curated projections remain fallible and need provenance.

Source: [arXiv:2606.23752](https://arxiv.org/abs/2606.23752).

## 3. Revised architecture: Continuity-Bearing Substrate plus Migration Gate

The recommended architecture separates five continuity dimensions rather than compressing them into one identity score.

| Dimension | What must remain continuous | How it is tested |
|---|---|---|
| Lineage continuity | instance lineage, identity version, body revision, authorized successor | signed/versioned manifest and ancestry checks |
| Evidence continuity | raw event history, provenance, memory ancestry, schema/embedding versions | replay, hashes, source coverage, retrieval tests |
| Behavioral continuity | capabilities, policies, preferences, action choices under relevant conditions | external action-level conformance suite |
| Effect continuity | no missing, duplicated, unauthorized, or falsely acknowledged external effects | destination receipts, idempotency ledger, reconciliation |
| Service continuity | recoverable task state, capability availability, bounded downtime/degradation | crash/migration tests, RTO/RPO and useful-work metrics |

A migration can pass lineage continuity and fail behavioral continuity. It can preserve memory bytes and fail evidence continuity because the new reader cannot interpret the representation. It can produce the same answer and still fail effect continuity by sending an external action twice.

### 3.1 Continuity manifest

For every installed organ or collective instance, maintain a versioned manifest containing:
- instance and parent lineage identifiers;
- identity version and governance authority;
- executable body/code revision and hash;
- model/reasoner identifier and version (execution metadata, not identity);
- harness, prompt, tool schema, capability map, router and policy versions;
- memory event-log watermark, snapshot root, schema version and projection ancestry;
- embedding model/version and index generation;
- in-flight task IDs, pending work, provider cursors and artifact references;
- authority epoch/fencing token;
- external-effect intents, idempotency keys, receipts and reconciliation status;
- explicit capability deltas between source and target.

Credentials and provider-native sessions should be rebound through target-side providers, not copied as ordinary memory. Private state and retained evidence require separate access and retention policies.

### 3.2 Migration transaction

1. **Quiesce:** stop admitting new work; classify bounded in-flight tasks.
2. **Fence:** advance authority epoch and reject actions from the old runtime after promotion.
3. **Checkpoint:** capture manifest, raw event-log watermark, memory projections, tasks, effect intents and receipts.
4. **Validate:** verify hashes, schemas, provenance, body lineage, permissions, provider capabilities and target compatibility.
5. **Rebind:** install a new model/harness/host through versioned provider contracts; rebind secrets and external identities.
6. **Rehydrate:** rebuild context from durable events and versioned projections; do not assume the old transcript is the mind.
7. **Conformance test:** run action-level policy, capability, memory retrieval, task-resumption, and tool-contract tests.
8. **Shadow/canary:** allow read-only or bounded low-risk work while the source remains authoritative.
9. **Promote:** transfer continuation authority atomically; fence the source.
10. **Reconcile and resume:** use effect receipts/idempotency keys to resolve pending writes, then resume durable tasks.

If target validation fails before promotion, the source remains authoritative and can resume. After promotion, a returning source is stale and must not regain authority merely because it has an old checkpoint.

### 3.3 Memory representation policy

- Raw events and source artifacts are retained as the recoverable evidence layer, subject to privacy and retention rules.
- Typed claims and fixed-schema records support portable machine interpretation, but schemas must be versioned and extensible.
- Natural-language summaries are useful projections, not sole authoritative records.
- Embedding indexes are derived projections with explicit model/version metadata. A changed embedding space requires full re-embedding or strict index isolation; mixed vectors with equal dimensions are not necessarily compatible.
- Every summary, memory write, consolidation, and retraction records source ancestry and transformation version.
- A model upgrade must test both writer→reader directions where applicable.

### 3.4 Harness evolution policy

The Meta-Organ may propose updates to memory, skills, prompts, task interfaces, capability maps, and routers. The deployed harness is immutable during proposal generation. A separate evaluator checks:
- current-task improvement;
- retention of previously successful behaviors;
- policy/action validity;
- provenance and permission invariants;
- hidden holdout regression;
- cost and latency.

Sampled anchors are useful but insufficient; hidden tests and periodic requalification are required.

## 4. Mathematical formalization

Let the continuity-bearing substrate be:
\[
P_t=(I_t,M_t,B_t)
\]
and the replaceable execution binding be:
\[
E_t=(R_t,H_t,D_t),\qquad S_t=\text{interaction surfaces}.
\]

A migration changes a nonempty subset of \((R,H,D,S)\) while claiming to preserve the authorized lineage of \(P\).

Define a continuity vector:
\[
\mathbf{C}=(C_L,C_E,C_B,C_F,C_S)
\]
where lineage, evidence, behavior, effects, and service continuity are measured separately.

**Mechanical migration acceptance** is a conjunction of explicit invariants:
\[
C_{\mathrm{mech}}=
I_{\mathrm{lineage}}\land
I_{\mathrm{memory}}\land
I_{\mathrm{body}}\land
I_{\mathrm{authority}}\land
I_{\mathrm{capability}}\land
I_{\mathrm{effects}}.
\]

Behavioral fidelity is separately measured over a task distribution \(\mathcal D\):
\[
D_{\mathrm{beh}}=
\mathbb E_{x\sim\mathcal D}
\left[d\big(\pi_{\mathrm{old}}(\cdot\mid x),
\pi_{\mathrm{new}}(\cdot\mid x)\big)\right],
\]
where \(d\) may be action-distribution divergence or a task-specific behavioral discrepancy. This is not a metaphysical identity metric.

For a tool effect with key \(k\), the destination should implement:
\[
\operatorname{Apply}(k,p)=
\begin{cases}
\text{return prior receipt},&k\text{ already committed},\\
\text{commit effect and receipt},&k\text{ is new}.
\end{cases}
\]
Without a destination-side idempotency contract or a known bound on in-flight requests plus reconciliation, verification-only retry cannot guarantee exactly-once behavior under late commits.

Memory portability can be measured as retained performance after writer/reader swap:
\[
\mathrm{RPAS}(A\to B)=
\frac{\mathrm{Perf}(B\text{ reading }A\text{'s store})-c}
{\mathrm{Perf}(B\text{ reading its own store})-c},
\]
with migration directions reported separately. A single symmetric average can hide asymmetric failures.

For a candidate harness update \(H'\), commit only if:
\[
\Delta_{\mathrm{current}}\geq\delta,\quad
D_{\mathrm{anchor}}\leq B,\quad
V(H')=1,
\]
and hidden safety/retention tests pass. The anchor budget is a sampled regression constraint, not a proof of zero forgetting.

## 5. Decisive experiments

The smallest useful testbed is four cognitive organs (specialist, memory, security/evidence reviewer, coordinator) plus a deterministic effect gateway and a durable event store. Use two model backends, two harness versions, and at least two host/runtime environments. Test model, harness, host, memory writer/reader, and combined migration one axis at a time before combined transitions.

Core conditions:
1. same-model restart control;
2. host-only migration;
3. harness-only migration;
4. model-only replacement with identical external state;
5. memory schema and embedding migration;
6. task-coordinator replacement;
7. combined model+harness+host migration;
8. stale source runtime reconnect after target promotion;
9. memory compaction and consolidation with/without raw source retained;
10. tool write timeout after dispatch, late commit, duplicate delivery, and missing read-back;
11. candidate harness evolution followed by hidden historical regression tests.

Baselines:
- stateless restart;
- full snapshot restore;
- raw event log with deterministic projections;
- fixed-schema knowledge graph;
- model-written notes;
- RAG with same and changed embedding model;
- migration with no conformance gate;
- migration with sampled anchors only;
- migration with action-level hidden conformance and destination idempotency.

Metrics:
- lineage/schema/hash correctness;
- memory source coverage and retrieval accuracy by direction;
- behavioral/action distribution drift;
- policy compliance under pressure;
- capability retention and loss;
- missing/duplicate/unauthorized external effects;
- effect-reconciliation success;
- stale-authority actions accepted;
- RTO, RPO, downtime, useful work preserved;
- migration compute, storage, tokens, bytes, latency and human review burden.

## 6. Updated conclusion

The strongest new correction is that **persistent identity cannot be inferred from a stable memory store or a stable label**. A model transition may preserve the exact external state and still change behavior. A harness update may forget capabilities while weights remain frozen. A memory index may return plausible but wrong retrieval after an embedding upgrade. A tool timeout may hide an already committed side effect.

The near-term Holobiont should therefore adopt a continuity-bearing substrate with explicit migration manifests, event-sourced evidence, versioned projections, behavioral conformance, fenced authority, and destination-side idempotency. The system can preserve operational lineage while acknowledging that behavior may change and must be revalidated.

This refines Pass 43: the Replicated Constitutional Control Plane preserves authoritative control state; Pass 44 adds the **migration and behavioral-conformance layer** needed when the actual reasoning organs, harnesses, or hosts are replaced.

No source in this pass demonstrates metaphysical identity, consciousness, or invariant behavior across arbitrary model substitutions. The evidence supports a testable operational continuity contract, not a conscious persistent self.

## 7. GitHub artifacts

The companion files in this pass add the claim–evidence matrix, contradictions log, formal model, experiment backlog, falsification framework, source ledger, literature map, and continuity architecture. README, master index, and current conclusions are updated in the same commit.
