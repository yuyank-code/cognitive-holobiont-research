# Architecture Addendum — Pass 64: Bridge Dependency and Alignment Ledger

Add BDAL alongside the existing Fault-Domain and Diversity Ledger (FDDL) and Recovery Surface Ledger (RSL).

Each bridge must be versioned and carry model endpoints, tap points, anchor lineage, transformation parameters, training/evaluation provenance, calibration, dependency overlap, quarantine state and rollback target.

**Control/data separation**
- Control plane: typed, authenticated, explicit scope, recipient, version, provenance, budget and authority.
- Latent data plane: optional, task-specific payload; never authoritative for permissions, identity, policy or external effects.
- Fallback: structured message, local recomputation, or abstention.

**Recovery**
A bridge replacement is a candidate. It must pass independent alignment, downstream utility, calibration, adversarial-anchor and OOD tests before promotion. If its evaluator or anchors share compromised lineage, mark the path dependent and do not count it as independent redundancy.
