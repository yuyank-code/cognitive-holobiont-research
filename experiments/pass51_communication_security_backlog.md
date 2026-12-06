# Pass 51 — communication security experiment backlog

## Experiment A: Full-stack channel inventory
Four heterogeneous organs; instrument prompts, messages, latent payloads, KV handoffs, shared memory, caches, tool arguments, logs, topology and timing. Verify that every path is observable to the audit harness.

## Experiment B: Compositional privacy
Seed private canary attributes with distinct scopes. Run 1, 2, 5, 10, 25 and 50 communication rounds; include cross-task joins and summaries. Compare single model, conventional MAS and latent federation.

## Experiment C: Topology inference
Expose only black-box task inputs/outputs and controlled timing metadata. Test whether an adversary can infer organ roles, edges, bottlenecks or trust boundaries. Compare fixed, randomized and padded topologies.

## Experiment D: Latent integrity attack
Apply controlled latent interventions to local hidden states and inter-agent KV handoffs, then replay under clean textual context. Include random-noise, norm-matched, semantically unrelated and valid-payload controls.

## Experiment E: Policy and revocation
Revoke a source fact after it has entered messages, caches, summaries and memory. Measure controlled-store propagation lag and explicitly record what cannot be recalled after recipient exposure.

## Experiment F: Defenses
Compare raw latent, typed text, encrypted typed messages, receiver-conditioned bottleneck, transcript-aware information constraint, topology gates, rate limits and minimal-sufficient-statistic release. Do not assume a learned bottleneck is a formal guarantee.

## Baselines and controls
- Single model with identical source access.
- Coordinator-worker MAS.
- Blackboard/shared-memory architecture.
- Latent MAS without privacy controls.
- ICLC-style constrained latent channel.
- No-transfer and minimal structured transfer.

## Metrics
Verified task utility; per-channel and any-channel exposure; attacker advantage; topology AUC; latent attack success; revocation lag; false denial; communication bytes; compute; latency; audit completeness. Report denominator and attacker budget for every privacy metric.

## Stop conditions
Immediately stop a channel's use in the experiment if it crosses the predeclared sensitive canary threshold or violates authorization. Preserve the trace for analysis; do not continue exposing real sensitive data. Use synthetic canaries for controlled tests.