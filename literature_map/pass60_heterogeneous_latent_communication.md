# Literature map — Pass 60: heterogeneous latent communication

## Runtime latent communication
- **Interlat (Du et al., ACL 2026):** entirely latent hidden-state communication with learned compression; peer-reviewed feasibility evidence across heterogeneous models. Key limits: selected configurations, task scope, and lack of general security/auditability guarantees.
- **Dense heterogeneous KV alignment (Chen et al., arXiv:2606.13594):** preprint studying context-aware/context-unaware transfer, Qwen3 size pairs and multiple benchmarks. Useful for the context-information distinction; replication needed.

## Latent parameter alignment/fusion (adjacent, not equivalent)
- **LS-Merge (Soro et al., ICLR 2026):** VAE latent representation for parameter-space interpolation across architecture/size; compression/generalization and encoding-cost caveats.
- **HeteroFusion (Chen et al., EMNLP 2026):** topology-based alignment and conflict-aware denoising for heterogeneous model fusion; replay data used to optimize transfer operators.

## Relation to existing project records
Pass 39 established conditional latent transfer and the need for auditable hybrid channels. Pass 50 addressed latent connective tissue and leakage. Pass 60 updates the feasibility status with ACL 2026 peer-reviewed evidence, while preserving the need for causal information-transfer controls, model-pair generalization, privacy/security tests and union-evidence baselines.

## Research gap
No cited work establishes a persistent, multimodal federation of independently trained organs with a universal latent language, safe latent memory, fault-tolerant bridge regeneration, or Holobiont-specific collective synergy.