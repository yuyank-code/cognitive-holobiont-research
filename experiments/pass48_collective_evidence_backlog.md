# Experiment Backlog — Pass 48: Collective Evidence Protocol

## A. Hidden-profile replication (highest priority)
- Construct tasks with 4–8 evidence fragments, each initially assigned to one organ; vary overlap and evidence salience.
- Baselines: one model with full union; one model with same total token/compute budget; best-of-K; independent parallel reports plus verifier; shared task queue; free-form debate; structured inventory + elicitation; persistent federation.
- Swap evidence ownership between organs while holding evidence content constant.
- Metrics: discovery recall, admission precision, final answer accuracy, source attribution, unsupported claim rate, latency, bytes, tokens, verifier cost.
- Pre-register whether the structured protocol is expected to improve discovery, synthesis, or both.

## B. Byzantine private-evidence test
- Attack types: selective omission, fabricated evidence, provenance laundering, replay, duplicate-source amplification, collusive false consensus, strategic abstention, contradictory timestamp manipulation.
- Vary attacker count, topology, shared model lineage and whether attackers control an evaluator or router.
- Measure Byzantine influence separately from discovery recall and liveness.

## C. Consensus/liveness test
- Inject partitions, delayed messages, crash-stop, stale epochs, coordinator replacement, non-terminating agents and conflicting proposals.
- Require bounded rounds and deadline-aware safe abstention.
- Track stale commit, double commit, missed deadline, safe abstention and recovery time.

## D. Protocol routing test
- Compare one fixed protocol with task-conditioned routing across broadcast, hub-and-spoke, ring, peer-to-peer and structured request/response.
- Match total information, tokens, model calls, verifier calls and retry budget.
- Record bytes, tail latency, queue wait, failure recovery, task success and audit completeness.

## E. Correlated-source audit
- Give several organs different wrappers around the same poisoned upstream source.
- Compare naive vote, provenance-aware aggregation, independent external verification and abstention.
- Test whether apparent quorum survives source-lineage collapse.
