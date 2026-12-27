# Experiment backlog — Pass 53

## E1. Causal latent-channel audit replication
- Models: at least two model families with different tokenizers and layer geometries.
- Protocols: text, latent-only, hybrid, shared-context/task queue.
- Controls: no message, current-example message, length-matched other-example message, receiver-self-generated message.
- Metrics: PS, PL, CIC, CAG, SSG, accuracy/calibration, latency, bytes, peak memory, verifier cost.
- Preregister paired tests and ±1 pp or task-appropriate equivalence margins.

## E2. Topology integrity experiment
Randomly assign identical tasks and agent outputs to chain, tree, fully connected, and converging-DAG topologies. Place private constraints on minority branches. Inject false beliefs and contradictory evidence. Measure semantic constraint survival, tracer durability, false-belief contagion and final task utility. Preserve the same model calls and total token budget across graphs.

## E3. Immune diagnosis and containment
Inject unavailable/slow tools, malformed outputs, delayed or replayed messages, wrong recipient, latent codec drift, silent constraint deletion, prompt injection, cross-task leakage and correlated compromise. Compare LLM monitor, deterministic telemetry rules, independent verifier and hybrid monitor. Measure fault type/location precision and recall, time-to-detect, false quarantine, recovery time, unsafe action rate and degraded-service utility.

## E4. Cross-agent compression and minority evidence
Compare independent per-sender compression, concatenation, LatCom-like joint fixed-slot compression, and hybrid text+latent. Measure whether rare safety constraints and low-frequency evidence survive compression, especially under one malicious sender.

## E5. Protocol selection
Compare fixed protocol, confidence-triggered escalation, learned router and retrospective oracle under equal budgets. Test whether router identifies protocol-specific benefit, not merely baseline failure risk.

## Required baselines
Single strongest model, best-of-K, self-consistency, ensemble, MoE, text MAS, latent MAS, hybrid latent/text, shared-context/task queue, and independent verifier. Include matched total compute, memory, communication bytes, latency and verification.
