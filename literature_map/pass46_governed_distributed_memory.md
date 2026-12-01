# Living Literature Map — Pass 46: Governed Distributed Memory

## Topic map

### Memory formation and maintenance
- **UMA (EMNLP 2026):** learned policy updates structured memory with CRUD and raw-context retrieval; supports proactive maintenance.
- **Hindsight (ACL Demo 2026):** separates world facts, experiences, observations, and opinions; temporal entity graph.

### Temporal validity and dependency
- **PACMI (arXiv:2610.05732):** typed provenance graph, validity states, cascading invalidation, historical preservation. Strong controlled result; supplied graph topology and small fixed benchmark limit generalization.
- **Governed Shared Memory (arXiv:2606.24535):** explicit time/supersession primitives in a production memory service; reveals write-path ordering conflicts.

### Admissibility and access control
- **MemGov (AACL-IJCNLP 2026):** deterministic pairwise constraints, certified safe memory sets, obstruction certificates.
- **The Right Memory in the Wrong Context (NeurIPS 2026 workshop):** separates relevance/support from permission and prompt exposure.
- **Governed Shared Memory:** scope must be enforced on every access path, not just semantic search.

### Provenance and causal use
- **Cited but Unused (arXiv:2611.17161):** counterfactual source substitution exposes parametric-memory claims paired with supportive citations; ordinary NLI verification fails in tested settings.
- **Beyond Corrected Memory (arXiv:2610.08101):** memory records alone may omit the execution relations needed to judge whether duties were fulfilled.

## Synthesis

A robust Hippocampus requires at least four separate dimensions: provenance, temporal validity, admissibility, and epistemic status. Causal reliance is an empirical question requiring interventions. One trust score cannot represent all of these.

The strongest near-term design is an append-only evidence log plus versioned claim/dependency graph, deterministic scope and constraint enforcement before prompt exposure, historical preservation, and explicit unresolved states. Learned memory managers can propose consolidation and updates, but should not be the sole authority for permissions, revocation, or conflict resolution.

## Missing evidence

- Real-world multi-tenant replications at larger fleet sizes.
- Automatic dependency-graph induction under noisy summaries.
- Cross-model and cross-modal provenance preservation through latent communication.
- Revocation guarantees across vector caches, model context, and latent state.
- Reliable causal-use attribution across modern model families.
- Direct single-model versus federation comparison with the same governed memory substrate.
