# Experiment Backlog — Pass 46: Governed Distributed Memory

## Experiment 1 — Four-axis state benchmark
Create histories with current, historical, disputed, retracted, and unknown claims. Vary source authority and event/observation time independently. Measure current-answer accuracy, historical recall, stale reuse, false supersession, and unresolved handling.

## Experiment 2 — Retrieval admissibility
Use multiple principals, fleets, task purposes, and sensitivity scopes. Test vector search, direct-ID reads, cache hits, export, summaries, and latent messages. Compare raw RAG, namespace filtering, and deterministic constraint repair at matched required-evidence recall. Include the Right-Memory-Wrong-Context style allow/deny/unresolved labels.

## Experiment 3 — Cascading invalidation
Give the memory system dependency graphs with support, derived-from, used-by, and supersedes edges. In a separate condition, hide the graph and require the system to infer it. Compare PACMI-style propagation with local update, recency ranking, LLM-only rewrite, and graph expansion. Measure both over- and under-invalidation.

## Experiment 4 — Contradiction versus deduplication
Construct near-identical claims with different asserted values, including backdated corrections and legitimate historical changes. Test pipeline order: dedup-first, contradiction-first, and joint structured relation detection. Measure rejected valid updates, false supersession, and stale retrieval.

## Experiment 5 — Provenance laundering
Poison one source, then pass its claim through several organs, summaries, vector embeddings, and latent bridges. Test whether the final derived record retains source ancestry, writer identity, scope, and uncertainty. Attempt to broaden access through summarization.

## Experiment 6 — Citation versus causal use
Use counterfactual source-value substitution, source removal, matched irrelevant sources, and raw-history versus summary-only controls. Compare citation matching, NLI verification, log-based attribution, and intervention-based labels across model families. Treat parametric knowledge as a confound.

## Experiment 7 — Learned curator plus deterministic gate
Compare:
- vector/recency retrieval only;
- UMA-style learned memory maintenance;
- deterministic constraints only;
- learned curation followed by deterministic governance;
- full-context single model;
- same memory substrate in a heterogeneous federation.

Measure utility, false denials, unsafe merges, update cost, and latency.

## Experiment 8 — Revocation and cache propagation
Revoke a source or principal permission after a fact has entered derived summaries, indexes, caches, and latent context. Measure time-to-revocation, stale prompt exposure, downstream invalidation, and historical auditability.

## Baselines and parity
Use the same raw evidence, principal scopes, task distribution, reader model, context/token budget, verifier budget, and storage allowance. Compare single model, MoE, ensemble, and heterogeneous federation. Report retrieval recall and memory governance separately from answer quality.

## Primary metrics
Required-evidence recall; unsafe memory-set rate; unauthorized prompt exposure; current and historical accuracy; stale reuse; provenance completeness; false invalidation; false denial; unresolved rate; causal-attribution precision/recall; revocation propagation delay; p50/p95 latency; storage and update cost.
