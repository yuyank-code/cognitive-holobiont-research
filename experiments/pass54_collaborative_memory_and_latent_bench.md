# Experiment Backlog — Pass 54

## E54-1: LatentCommBench replication
Reproduce seven latent methods where feasible; record model/version, tokenizer, layer, KV format, bridge training data, context policy and hardware. Add matched text, single-model, best-of-K, MoE/router and hybrid baselines.

## E54-2: Private-evidence ownership swap
Partition gold facts across organs. Swap ownership while preserving content and task distribution. Measure whether the system actively asks the organ that owns a missing fact.

## E54-3: Message counterfactuals
For every latent message compare actual sender payload, other-example payload, receiver-self-generated payload and null. Measure factual contribution, not just score after adding tokens.

## E54-4: COLLABMEM-style memory audit
Probe correct role visibility, unauthorized disclosure, source attribution, authority conflict, temporal updates, retention and revocation. Compare shared vector archive, structured graph, role-filtered graph and append-only evidence log.

## E54-5: Integrity versus truth
Inject authenticated false sources, replayed old values, tampered KV caches, validly signed poisoned summaries and model-version mismatches. Separate transport authenticity from epistemic validity.

## E54-6: Revocation closure
Plant a fact, derive summaries/caches/latent states/decisions, revoke the root, then test every downstream retrieval path. Report residual influence and incomplete lineage.

## E54-7: Resource parity
Track accelerator time, FLOPs where measurable, tokens, context, bytes, memory, latency, energy and independent verifier budget. Publish Pareto frontiers; do not select only the most favorable metric.

## Stop criteria
Do not advance a latent bridge to production if it fails sender-specific counterfactual contribution, payload integrity, semantic constraint survival or end-to-end cost parity. Abstain when memory scope/provenance/authority cannot be established.
