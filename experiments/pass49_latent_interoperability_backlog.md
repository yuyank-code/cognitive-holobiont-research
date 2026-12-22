# Experiment Backlog — Pass 49: latent interoperability audit

## E49.1 — Pairwise causal transfer
**Question:** Does a latent payload carry sender-private task evidence?
- Sender and receiver are independently initialized or independently trained models; use at least two model families and two modality/task families.
- Partition evidence so the sender alone sees a held-out fact required for the answer.
- Conditions: true sender payload; shuffled/deranged sender payload; zero payload; receiver self-generated payload; typed-text evidence; typed structured summary; latent+typed hybrid.
- Keep total inference compute, context tokens/bytes, wall-clock cap and verifier calls matched. Report unavoidable hardware differences separately.
- Outcomes: task accuracy, calibration, source attribution, latency, bytes, peak memory, failure rate.
- Required test: true payload must beat all non-sender controls, not merely the zero-payload condition.

## E49.2 — Stitching versus semantics
Use model-stitching baselines and random/irrelevant source representations. Test whether an interface's downstream success survives source ablation, payload permutation and semantic counterfactuals. Measure representational similarity only as a diagnostic, never as the primary success criterion.

## E49.3 — Hybrid protocol ablation
Compare all-text typed, all-latent, and HyLaT-like hybrid channels. Vary critical-signal fraction and latent compression. Include multi-round workflows, not only one-shot transfer. Measure whether critical typed fields preserve auditability and reduce unsafe action errors.

## E49.4 — Generalization and drift
Train an adapter on one sender/receiver checkpoint pair; test on held-out tasks, domains, quantization settings, checkpoint updates and nearby model variants. Record when the interface must be revoked and retrained.

## E49.5 — Collaboration value threshold
For each task, compare one strong model, best-of-K, ensemble, independent parallel agents, centralized, decentralized and hybrid coordination. Match total compute and information access. Fit a task-conditioned router only on training tasks; evaluate on held-out task families. Do not hard-code the ~45% result from the 2026 study as a universal threshold.

## E49.6 — Security and privacy
Inject adversarial latent payloads, sender compromise, adapter poisoning, payload replay and cross-task contamination. Test authentication, version binding, provenance commitments, least-privilege receiver interfaces and fail-closed typed fallback. Audit whether hidden payloads reveal memorized or private source information.

## Stop/go criteria
Do not implement a persistent latent bloodstream unless at least one pair/task family shows a reproducible sender-specific causal gain over self-generation and typed baselines, with positive net value after full cost and security accounting. If only efficiency gains survive, classify the interface as a compression/cache mechanism, not a new cognitive communication capability.
