# Architecture note — Typed control plane, optional latent data plane

## Purpose
Translate new bounded evidence for heterogeneous latent communication into a conservative Cognitive Holobiont connective-tissue design.

## Plane separation
### Typed control plane
Carries explicit, enforceable metadata:
- sender and receiver identity;
- organ/model/adapter/codec version;
- task and purpose scope;
- evidence lineage and provenance ancestry;
- timestamp, expiry, sequence and replay protection;
- payload shape, compression and sensitivity labels;
- integrity/authentication material;
- declared fallback and revocation policy.

### Optional latent data plane
Carries the continuous representation only when:
- receiver lacks relevant evidence or state;
- a held-out evaluation shows incremental task utility;
- the pair-specific bridge is validated for the current versions;
- disclosure is authorized and bounded;
- a structured fallback exists.

## Required safeguards
1. Pair- and task-specific bridge registry; no implicit universal compatibility.
2. Bridge is a separately versioned and quarantinable dependency.
3. Keep visible evidence commitments and provenance handles beside opaque payloads.
4. Use least-sufficient disclosure and recipient allowlists.
5. Test stale/replayed/corrupted/poisoned payloads.
6. On model upgrade, codec drift or failed validation, disable latent route and fall back to typed messages.
7. Do not let a hub codec silently become a single point of failure; compare hub, cluster and pairwise topologies.

## Organ roles
Heart may route and schedule a bridge but cannot certify payload truth. Hippocampus records lineage, versions, expiry and revocation. Amygdala governs disclosure scope and quarantine. Independent evaluators measure receiver utility and leakage. No organ gets unrestricted access to all hidden states.

## Status
Research proposal only. No implementation or safety guarantee is claimed.