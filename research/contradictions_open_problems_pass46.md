# Contradictions, Negative Results, and Open Problems — Pass 46

## New contradictions and corrections

1. **Relevance versus admissibility:** a memory can be semantically useful yet belong to another principal, purpose, or lifecycle state.
2. **Current truth versus historical truth:** superseding a value for current queries must not erase its historical validity.
3. **Recency versus authority:** newer does not automatically mean more reliable or more authoritative.
4. **Provenance versus truth:** knowing who wrote a record and how it was derived does not establish that it is correct.
5. **Citation support versus causal use:** an answer can cite a passage that agrees with a parametric-memory answer without relying on that passage.
6. **Deduplication versus contradiction:** highly similar records can be mutually exclusive claims; a near-duplicate filter can suppress the very update needed to resolve stale memory.
7. **Summary efficiency versus lineage retention:** compressed summaries can erase source boundaries and inherit overly broad access if claim-level lineage is not preserved.
8. **Memory correctness versus execution correctness:** correct stored state does not prove that the correct action was taken or that a required handoff occurred.
9. **Learned curation versus deterministic governance:** a learned memory manager may improve what to retain, but that does not make it an appropriate authority for access control or revocation.
10. **Zero observed leakage versus zero possible leakage:** 0 failures in a finite probe set has a non-zero confidence bound and says nothing about untested paths.

## Negative and cautionary evidence

- MemGov reports unsafe combinations in 47–51% of raw retrieved sets in its evaluated scenarios; deterministic repair reduces them to 0% in that evaluation, with roughly 2–4 percentage points of answer-utility cost. This is a bounded benchmark result, not a universal guarantee.
- PACMI's 99% versus 90% final accuracy is on 100 fixed cases and 300 queries; graph topology is supplied, execution is a single temperature-zero run, and no development/test split is used. Its cascading-invalidation ablation does not reach conventional significance.
- Governed Shared Memory exposed a direct-ID sub-tenant authorization bypass and a pipeline-ordering bug. The latter caused a synchronous near-duplicate gate to prevent asynchronous contradiction detection from seeing some updates.
- Cited-but-Unused finds parametric answers paired with apparently supportive citations; ordinary NLI checks were not effective in the tested setting, and the proposed attribution detector was not accurate enough for deployment.
- Retrieval-admissibility work has promising namespace results, but its prompt-exposure experiment is small and several accuracy comparisons are observational.
- UMA demonstrates proactive learned memory maintenance, not distributed governance across independent specialists.

## Open questions

1. How should source reliability be calibrated by domain, time, and claim type without collapsing it into a universal trust score?
2. How can dependency graphs be discovered and maintained when summaries and claims have hundreds of ancestors?
3. When should two conflicting sources remain disputed rather than be resolved by recency, majority, or a model judge?
4. Can per-claim provenance and access scope survive repeated compression, paraphrase, latent transfer, and model replacement?
5. How should consent revocation and deletion propagate through raw stores, graph projections, vector indexes, caches, summaries, latent payloads, and downstream agent state?
6. Can a federated memory system enforce scope consistently across direct-ID, semantic search, cache, export, and inter-organ communication?
7. Can causal memory-use attribution be measured reliably enough for incident response, given that citations and ordinary entailment checks are insufficient?
8. What is the storage and latency cost of retaining complete derivation and prompt-exposure histories?
9. Can a distributed control plane commit memory revocations and supersession without making the Hippocampus a central bottleneck?
10. Does governed memory yield any additional advantage from heterogeneous organs after a single-model system receives the same evidence, constraints, and compute?

## Required correction to prior architecture

Do not represent memory with one scalar trust score or one mutually exclusive status. Temporal validity, evidential status, authorization, and lineage integrity are separate dimensions. Causal use is an additional empirical property, not a stored confidence label.
