# Architecture Note — Recovery-Root Independence
**Date:** 2026-12-18

## Position
Hypernetwork DNA should be treated as a replaceable, versioned recovery service, not as a privileged omniscient “genetic code.” Its output is a candidate specialist, never a trusted organ by construction.

## Required separation
- **Generator plane:** emits candidate parameters/adapters/configuration.
- **Evidence plane:** records where training and task information originated.
- **Probe plane:** searches for omissions, shortcuts, style sensitivity and inherited defects.
- **Validation plane:** independently scores held-out capability, safety and calibration.
- **Promotion plane:** deterministic permissioned canary and rollback.
- **Audit plane:** immutable provenance and cost record.

No plane should be able to rewrite the acceptance criteria or erase its own provenance. Shared roots across planes must be declared and fault-injected.

## Integration with existing architecture
- Pass 38 Fault-Domain and Diversity Ledger: add generator, teacher, data, evaluator and signing-root lineage.
- Pass 41 Fault-Aware Recovery Control Plane: add candidate recovery and independent re-entry validation.
- Pass 46 Epistemic Memory Fabric: require provenance for teacher-derived claims and reversible quarantine.
- Pass 62 Recovery Surface Ledger: add trust-root dependencies and compromise blast radius.

## Recommendation
Do not increase generator complexity until the Recovery Infrastructure Knockout experiment demonstrates a measurable peer-inference advantage over strong restore/recompose/distill/retrain/fallback baselines under matched resources.
