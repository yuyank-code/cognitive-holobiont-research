# Pass 52 — experiment backlog: peer-assisted specialist recovery

## Primary experiment
A controlled specialist with a preregistered rare capability is removed. Vary exactly where capability-bearing information survives.

### Conditions
A. Full checkpoint available (backup control).
B. Only adapter/checkpoint fragments available.
C. Raw task demonstrations survive in one peer.
D. Teacher outputs survive, but teacher weights do not.
E. Shared hypernetwork/generator survives.
F. Only compressed episodic summaries survive.
G. Capability-bearing information is absent from all surviving organs and permitted external sources (strict-erasure control).
H. Same permitted evidence is supplied to a single-model learner (union-of-information baseline).

### Recovery methods
- Restore checkpoint.
- Fine-tune fresh initialization.
- Distill from peer teacher.
- Data-free distillation.
- Hypernetwork-generated adapter.
- Multi-peer evidence aggregation.
- Retrieval/replay from episodic records.

### Controls
- Same total training/inference compute.
- Same permitted examples, teacher queries and synthetic-data budget.
- Equal verifier and evaluation access.
- Blind held-out test set; rare/OOD slices.
- Multiple seeds and task families.
- Remove hidden caches and stale replicas in strict-erasure condition.
- Corrupt shared generator/teacher to test common-mode failure.

### Outcomes
Exact parameter recovery; behavioral distance; capability retention by slice; calibration; safety; privacy leakage; false confidence; training cost; recovery latency; rollback rate.

### Stop rule
Do not reintegrate a candidate with unresolved safety regression, unmeasured rare-slice failure, provenance gaps or shared-source compromise. “Not recovered” is an acceptable experimental outcome.
