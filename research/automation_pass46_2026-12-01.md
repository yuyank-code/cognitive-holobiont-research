# Cognitive Holobiont Research — Pass 46
## Epistemic memory governance: provenance, validity, admissibility, and causal use

**Date:** 2026-12-01  
**Research question:** How can the Hippocampus preserve useful knowledge across specialist organs without laundering untrusted claims, reviving stale facts, exposing one principal's information to another, or pretending that a citation proves what caused an answer?

## 1. Why this part of the Treatise matters

The Treatise proposes distributed episodic and semantic memory with provenance, versioning, contradiction handling, and continuity across organ replacement. Pass 44 established that raw events and versioned projections should survive model/harness migration. This pass addresses a different failure: even intact memory can be epistemically unsafe.

A memory can be:
- relevant but unauthorized for this organ or task;
- historically correct but no longer current;
- asserted by a source whose reliability is unknown;
- contradicted by newer evidence without being decisively refuted;
- derived from a poisoned source whose origin was lost in summarization;
- cited by an answer that did not actually rely on it.

Therefore, relevance, truth, temporal validity, access permission, provenance, and causal influence must not be collapsed into one confidence score.

## 2. New evidence

### 2.1 MemGov — deterministic governance after retrieval (AACL-IJCNLP 2026, peer-reviewed)

Christou et al. introduce MemGov, a middleware layer that wraps retrieved items as explicit memory objects, checks must-link and cannot-link constraints, and either returns a repaired admissible set or an auditable obstruction certificate. In its controlled governance and MemoryAgentBench-style evaluation, raw retrieval returned detected unsafe memory combinations in 47–51% of cases. MemGov reduced unsafe merges to 0% while preserving answer utility within approximately 2–4 percentage points.

This is strong evidence that retrieval quality and memory-set safety are different objectives. It is not a universal guarantee: the reported result belongs to the evaluated scenarios, constraint definitions, and benchmark distribution.  
Source: [ACL Anthology paper](https://aclanthology.org/2026.aacl-long.246/) · DOI: 10.18653/2026.aacl-long.246.

### 2.2 PACMI — cascading invalidation of stale dependencies (October 2026 preprint)

PACMI represents memory and new evidence as a provenance graph with typed dependency edges. It distinguishes current, historical, and affected downstream records, preserving old content rather than deleting it. On a 100-case, 300-query, five-domain stale-memory benchmark, it reports 99% final-answer accuracy versus 90% for its strongest A-MEM-style baseline: 3 versus 29 errors, with an exact paired McNemar p-value of 2.56e-6.

Important qualifications: the benchmark supplies the dependency topology; it contains a fixed 100-case evaluation set, temperature-zero single runs, and no development/test split. The reported premise checker is perfect on this controlled distribution. Removing cascading invalidation increases errors from 3 to 11, but that paired difference does not reach the 0.05 threshold. PACMI is a promising preprint, not evidence that arbitrary real-world dependency graphs can be inferred perfectly.  
Source: [arXiv:2610.05732](https://arxiv.org/abs/2610.05732).

### 2.3 Governed Shared Memory — production memory exposes enforcement bugs (June 2026 preprint)

This study formalizes scope, time, provenance, and propagation as separate fleet-memory controls. Its MemClaw/ArgusFleet production case reconstructs all 50 tested depth-four provenance chains with correct writer identity. It also reports 0 leaks in 80 cross-fleet probes after remediation, with a 95% Wilson interval whose upper bound is 4.6%—not proof of zero possible leakage.

The most useful negative result is architectural. An agent-scoped direct GET-by-ID path initially bypassed fleet/agent scope even though the search path had filters. The gap was remediated and re-probed. Separately, a synchronous near-duplicate rejection could reject a genuine contradiction before the asynchronous contradiction detector saw it. Detection was 49% across all fact-runs but 100% among the 90 runs where both writes were admitted. Strong-write latency reached p50 1.84 s, p95 4.86 s, and p99 19.32 s in the reported contradiction experiment.

This demonstrates why authorization must be checked on every read path and why deduplication must not suppress contradiction processing. The paper is a production case study/preprint, not an independent controlled benchmark comparison.  
Source: [arXiv:2606.24535](https://arxiv.org/abs/2606.24535).

### 2.4 Cited but Unused — a citation does not prove causal provenance (November 2026 preprint)

Abbas et al. use counterfactual value substitution: replace a fact in retrieved evidence with a false value and test whether the answer follows the changed evidence. They report that 1.2–15.7% of citable claims in the studied settings came from parametric memory rather than the retrieved context. On the tested ASQA settings, the Qwen family ranged from 1.2% at 0.5B to 13.3% at 14B; Llama-3.1-8B reached 15.7%.

The paper reports that standard natural-language-inference citation verification was indistinguishable from chance in its experiments. Its own attribution detector was not accurate enough to deploy as an automatic correction mechanism. This is a critical negative result: a supporting citation may be post-hoc agreement, not proof that the cited record caused the claim.  
Source: [arXiv:2611.17161](https://arxiv.org/abs/2611.17161).

### 2.5 Retrieval admissibility is distinct from relevance (NeurIPS 2026 workshop preprint)

Wang et al. assign each memory-query pair one of three states: admissible, inadmissible, or unresolved. Their reanalysis covers 3,767 queries from RHELM and MemOps; controlled exposure testing covers 16 scenarios. Namespace routing is associated with accuracy gains, but recall also changes, making that comparison observational. Only one of four reader-specific confidence intervals excludes zero for the reported literal-disclosure effect.

The contribution is the separation of candidate support, authorization/admissibility, prompt exposure, and answer disclosure. The small exposure set and workshop status mean the findings should motivate a benchmark, not be treated as a general privacy guarantee.  
Source: [arXiv:2610.07309](https://arxiv.org/abs/2610.07309).

### 2.6 Learned memory management and fact/belief separation

UMA (EMNLP 2026, peer-reviewed) trains a single policy to maintain a structured memory bank through CRUD operations while combining it with raw-context retrieval. It introduces Ledger-QA and evaluates long-horizon tracking across 13 temporal/state-tracking benchmarks. This supports proactive memory maintenance as a useful capability, but it does not establish safe distributed memory governance across independent organs.  
Source: [EMNLP 2026 paper](https://aclanthology.org/2026.emnlp-main.1299/).

Hindsight (ACL 2026 system demonstration) separates world facts, experiences, observations, and opinions into distinct memory networks, with retain/recall/reflect operations and temporal entity links. This is a useful representational direction: what the system observed should not be silently merged with what it believes. A system demonstration is not equivalent to a broad independent replication.  
Source: [ACL 2026 demo](https://aclanthology.org/2026.acl-demo.27/).

A further preprint argues that correct retained records alone cannot establish whether task duties were actually fulfilled; execution evidence and handoff relationships may be missing from ordinary logs. Memory governance must therefore connect to, but not replace, Pass 41–44 execution/effect provenance.  
Source: [Beyond Corrected Memory](https://arxiv.org/abs/2610.08101).

## 3. Revised architectural conclusion

The Hippocampus should not be a shared vector database with a trust score. It should be an **Epistemic Memory Fabric** with four independently enforced dimensions:

1. **Provenance:** who or what produced the record, from which source, at what time, and through which derivation chain?
2. **Temporal validity:** is it current, historical, superseded, or unresolved for the question being asked?
3. **Admissibility:** may this organ, principal, task, and action class access or use it?
4. **Epistemic status:** is it asserted, independently supported, disputed, refuted, retracted, or unknown?

A fifth property—**causal use**—must be audited separately. A citation or retrieval log does not prove that the answer relied on that record.

A memory object should retain stable ID, claim content, origin, writer identity/epoch, event time, observation time, valid interval, principal and purpose scope, version, parent IDs, typed relations, and a status vector. Confidence should be source- and task-calibrated; it must never override a hard authorization denial.

Derived summaries must retain claim-level lineage. If a summary mixes sources with different scopes and the system cannot preserve per-claim separation, it must inherit the most restrictive source scope unless an explicit declassification process approves otherwise.

## 4. Proposed retrieval and update pipeline

1. Ingest the raw event and immutable source pointer.
2. Let an organ propose atomic claims and relations; do not let it silently overwrite the source.
3. Check identity, namespace, purpose, and write permission.
4. Detect update, contradiction, support, derivation, and near-duplicate relations in an order that does not let deduplication suppress contradictions.
5. Run deterministic constraint checks; preserve unresolved conflicts and return an obstruction certificate when no safe set exists.
6. Commit a versioned event and update derived projections.
7. At read time, enforce authorization before exposing content to the model; then apply temporal validity and constraint-aware selection.
8. Preserve the exact memory IDs and claim-level evidence exposed in the prompt.
9. Require final claims to identify supporting evidence, while treating citation support and causal reliance as separate properties.
10. For incidents, use counterfactual replay, memory ablation, or source substitution to investigate causal influence; do not rely on an unvalidated automatic provenance detector.

Historical facts should remain queryable as historical facts. A new value does not make the old value never true. If two sources conflict and no admissible resolution exists, the correct state is disputed or unresolved—not last-write-wins.

## 5. What this changes in the Holobiont

The Hippocampus becomes a governed evidence service, not an unquestioned collective memory. Organs may contribute observations, hypotheses, summaries, and corrections, but they cannot promote their own assertions to authoritative system facts.

The Amygdala's policy layer controls admissibility; the replicated control plane commits memory versions and revocations; the Hippocampus stores lineage and temporal state; the Heart routes queries; independent organs can challenge evidence. This reduces the risk that a compromised organ writes a plausible policy-looking memory that later appears as trusted shared context.

Crucially, these controls can also improve a single-model system. They do not by themselves prove that a federation outperforms a monolith. The Holobiont-specific claim requires the same governed memory substrate to be compared under single-model, MoE, ensemble, and heterogeneous-federation conditions.

## 6. Next decisive experiments

Build a benchmark with multiple principals, organs, scopes, time intervals, source reliability levels, and multi-hop derived claims. Include:
- new evidence that supersedes a current fact while preserving its historical truth;
- unresolved contradictions from sources of similar authority;
- poisoned memories that are summarized and propagated across several organs;
- a direct-ID read path and vector-search path with intentionally asymmetric authorization;
- near-duplicate contradictions that collide with deduplication;
- derived summaries mixing private and public source claims;
- parametric-memory substitution where retrieved values are counterfactually changed;
- deleted/revoked evidence still present in caches, summaries, embeddings, or latent context.

Compare vector RAG, recency RAG, summary-only memory, graph memory, UMA-style learned maintenance, PACMI-style invalidation, MemGov-style deterministic constraints, and the same memory layer attached to a single model versus a federation.

Report answer utility, current/historical accuracy, stale reuse, required-evidence recall, unsafe memory merges, unauthorized prompt exposure, provenance completeness, false invalidation, false denial, unresolved rate, causal-reliance audit performance, propagation delay, p95 latency, storage, and update cost.

## 7. Falsification criteria

The distinctive memory-governance hypothesis is weakened or rejected if:
- deterministic constraints do not reduce unsafe memory combinations at matched required-evidence recall;
- derived summaries routinely lose source lineage or broaden access rights;
- temporal invalidation improves current answers only by destroying historical recall;
- direct-ID, vector, cache, and summary paths cannot enforce the same scope policy;
- citation/provenance logs fail counterfactual tests and no reliable causal-use audit is available;
- governance overhead removes all utility gains under realistic update/query rates;
- the same benefits are obtained by a single model with the same memory substrate and there is no additional resilience or complementary-evidence advantage from the federation.

## 8. Status

This pass adds a new memory-governance layer to the architecture. It does not claim that the system can establish truth automatically, eliminate poisoning, guarantee privacy against parametric knowledge, or maintain a perfectly consistent collective memory. The strongest near-term position is append-only source evidence, versioned claim graphs, hard access control before prompt exposure, temporal supersession with historical preservation, deterministic constraint repair, and explicit abstention when admissibility or conflict resolution is unresolved.
