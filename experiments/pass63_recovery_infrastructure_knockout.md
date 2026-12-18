# Pass 63 — Experiment Backlog: Recovery Infrastructure Knockout
**Priority:** highest next experiment for Hypernetwork DNA.

## Aim
Test whether peers can recover a deleted specialist when the generator, teachers, memory, bridges or validator are separately or jointly unavailable/compromised.

## Setup
- One target specialist with sealed capability suite and deterministic oracle.
- At least three candidate peer organs with recorded training/data lineage.
- One hypernetwork or conditional generator.
- Versioned adapter/memory/bridge artifacts.
- Independent evaluator and safety test suite.

## Arms
1. Intact recovery ecosystem.
2. Generator absent.
3. Generator poisoned.
4. One teacher poisoned.
5. All same-lineage teachers poisoned.
6. Validator compromised.
7. Shared codec/bridge compromised.
8. Generator plus target-specific artifacts removed.
9. All target-specific artifacts removed; only general priors/environment remain.

## Baselines
Backup restore; adapter/task-vector recomposition; single-teacher distillation; multi-teacher distillation; peer inference; hypernetwork generation; fresh retraining; generalist fallback; abstention.

## Controls
- Match compute, data, tokens, wall-clock, bandwidth, tools and verifier budget.
- Hide target facts in one peer only; perform randomized ownership swaps.
- Include style/format perturbations and normalize output before scoring.
- Use independent task oracle and evaluator implementation.
- At least three seeds; report intervals and all failed runs.

## Primary endpoints
Held-out task performance; harmful behavior; inherited-defect rate; false acceptance; recovery time; total cost.

## Falsification
If peer inference fails to exceed prior-only fallback after all target-specific artifacts are removed, do not claim peer regeneration for this domain. If performance depends on a surviving target-specific generator or teacher artifact, classify as restore/recompose/distill, not regeneration.
