# Architecture — Capability Transfer Contract

Every learned bridge must carry a machine-verifiable manifest:
- sender and receiver model IDs, versions and architecture metadata;
- bridge version, training lineage, data ownership and validation scope;
- payload type, dimensions, quantization, bandwidth and expiry;
- task classes and declared capability claims;
- receiver prior-information assumptions;
- held-out pairwise and OOD calibration;
- shuffled-payload and typed-message causal ablations;
- poisoning, replay, stale-version and codec-compromise test results;
- provenance, revocation, rollback and fail-closed fallback.

The bridge is not an authority. The typed control plane governs authorization, scope, provenance and versioning. The latent data plane is selectively enabled only when receiver need and causal utility are demonstrated.

The Hypernetwork DNA is a conditional recovery generator, not an oracle. Its outputs remain bounded by retained information, training support, capacity and compute. Avoid a single shared generator/codec/evaluator as a universal common-mode dependency.
