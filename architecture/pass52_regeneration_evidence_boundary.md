# Architecture — Pass 52: Regeneration Evidence Boundary

## Purpose
Separate genuine capability recovery from backup restoration, behavioral imitation and hidden reuse of residual information.

## Components
1. **Surviving-state inventory:** enumerates checkpoints, adapters, examples, teacher outputs, memory, embeddings, latent caches, generators and external sources.
2. **Provenance and permission gate:** records source lineage, authority, sensitivity, time and permitted use.
3. **Coverage estimator:** identifies which capability slices are represented by retained evidence and which are unsupported.
4. **Recovery trainer:** may use distillation, replay, fine-tuning, adapters or hypernetwork generation under a fixed budget.
5. **Independent conformance evaluator:** tests rare, OOD, adversarial, calibration and safety behavior without access to training labels beyond the declared protocol.
6. **Common-mode auditor:** perturbs or removes shared teachers, codecs, generators and datasets.
7. **Canary and rollback gate:** prevents immediate reintegration after aggregate benchmark success.

## Operating rule
A candidate must be described by the exact recovery condition and evidence budget. The system must be allowed to conclude “capability not recoverable from currently retained information.” That is a correct diagnostic, not a failure of the architecture.
