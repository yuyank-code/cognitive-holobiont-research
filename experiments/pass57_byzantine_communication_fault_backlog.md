# Pass 57 Experiment Backlog — Byzantine and Silent Communication Faults

## E1. SAC replication
Implement the published Self-Anchored Consensus baseline from EMNLP 2026. Verify paper-reported conditions before changing them. Test math and commonsense tasks first; then add heterogeneous specialist roles.

## E2. Adversary matrix
Vary Byzantine count, collusion, adaptive persuasion, equivocation, selective withholding, fabricated provenance, replay, and strategic agreement until late rounds. Include honest-but-wrong and correlated honest agents.

## E3. Communication fault injection
Inject delay, loss, duplication, truncation, partial-field omission, stale context, reordered events, semantic substitution and valid-schema false summaries at each workflow boundary.

## E4. Topology comparison
Compare flat, sequential, hierarchical, peer mesh, SAC-robust graph, lineage-aware alternate paths and adaptive rerouting. Match total tokens, calls, latency, evidence access and verifier budget.

## E5. Common-mode compromise
Compromise shared identity service, codec, memory, retrieval index, hypernetwork, system prompt, training source and upstream sensor separately and in combinations.

## E6. Falsification controls
Single model with union evidence; single model with same total inference; best-of-K; independent ensemble; MoE; shared-context/task queue; ordinary debate; SAC; ECF. Use ownership swaps and counterfactual source removal.

## Primary metrics
Task correctness; attack success; false acceptance/rejection; silent-fault rate; completeness detection; independent evidence coverage; false independence rate; minority-evidence retention; recovery success; cost/latency/bandwidth; unsafe external effects; abstention and useful degraded completion.

## Preregistration
Freeze tasks, model versions, fault schedules, random seeds, stopping rules, primary outcomes and budget accounting before evaluation. Report confidence intervals and per-task distributions, not only pooled means.
