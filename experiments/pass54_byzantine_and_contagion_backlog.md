# Pass 54 — Byzantine and contagion experiment backlog

## Experiment A: bounded SAC replication
- Reproduce n=7 and n=9, F=3 configurations.
- Verify graph robustness conditions independently.
- Replicate MATH-500 and commonsense subsets where licensing permits.
- Record per-agent, per-round outcomes and all prompts/costs.

## Experiment B: adversary expansion
Inject equivocation, collusion, adaptive responses, Sybil nodes, replay, plausible false evidence, poisoning, and attacks targeting the local evaluator.

## Experiment C: specialist minority preservation
Give one organ unique correct evidence while several peers share a plausible but wrong prior. Measure whether filters preserve the evidence and whether it reaches the final decision.

## Experiment D: authority-plane compromise
Fault the Heart, policy root, replicated log, verifier, and effect gateway separately and jointly. Check stale epochs, partition behavior, fencing, idempotency and safe pause.

## Experiment E: multi-round contagion
Track a canary false belief through messages, latent payloads, summaries, episodic memory and model migration. Measure propagation depth and revocation residuals.

## Baselines
Plurality, debate, confidence weighting, SAC, provenance-aware filtering, external verifier, static robust graph, adaptive graph, single-model best-of-K and no-communication.

## Required metrics
Accuracy, false acceptance, false rejection, infection cascade, detection delay, quarantine precision/recall, recovery, unsafe effects, p50/p95/p99 latency, compute, tokens, bytes and verifier cost.

## Preregistration
Freeze model versions, graph generation, fault injection seeds, adversary budget, task splits, scoring oracle and exclusion rules. Treat tasks—not individual message exchanges—as the principal independent sampling units; cluster uncertainty by task family.
