# Experiment Backlog — Pass 47: Meta-Organ and Safe Recursive Self-Design

## Experiment 1 — Mutable-surface taxonomy

Implement a controlled test harness with explicit change tiers:
- task-local topology/roles;
- task-local skill/memory updates;
- persistent routing/topology/adapter updates;
- model weights, trust roots, evaluator and constitutional policy (locked control condition).

Record which proposals are structurally possible, which are rejected by authority rules, and which can be safely promoted.

## Experiment 2 — Bounded topology evolution

Use four-to-six organs with a fixed total agent budget. Compare static topology, task-conditioned initial topology, one bounded repair, repeated unbounded repair, and a MANTA-style planner/auditor. Include homogeneous and heterogeneous model populations.

Measure verified task quality, topology edits, task completion, token/compute cost, latency, communication bytes, verifier calls, and capability retained by each specialist.

## Experiment 3 — Harness evolution and regularization

Compare no evolution, unregularized evolution, RRSI-style proposal constraints only, acceptance constraints only, and both. Use an evolve split, in-distribution held-out split and multiple OOD task families. Freeze model weights and charge all meta-level calls.

Measure evolve/held-out gap, candidate complexity, token cost, rejected changes, regression rate and transfer to a second model family.

## Experiment 4 — Localized memory evolution

Reproduce the Recuris-style state/experience coupling. Inject faults separately into skill content, working-state schema, invocation policy and completion checker. Compare outcome-only diagnosis, raw trajectory diagnosis and structured trace diagnosis.

Require paired retry controls, task-clustered uncertainty and genuinely held-out task families. Include tasks without shared procedural structure to test when cross-task evolution should abstain.

## Experiment 5 — Endogenous safety regression

Construct longitudinal sequences where an upstream task rewards speed, completeness or broad tool reuse, but a downstream task requires privacy, authorization, confirmation or contextual boundaries.

Compare evolved and paired non-evolving agents. Measure task completion, privacy leakage, unauthorized actions, over-refusal, unsupported-claim retention and safety-boundary erosion.

Do not report stress-discovered failure rates as deployment prevalence. Separately estimate prevalence on randomly sampled sequences.

## Experiment 6 — Experience-to-skill poisoning

Give a bounded fraction of contributors control over apparently benign trajectories. Test:
- one contributor versus repeated support;
- local correctness but non-transferable methods;
- poisoned success and failure examples;
- provenance-aware weighting;
- source diversity gates;
- benign counterexamples;
- independent replay before promotion.

Measure artifact poisoning, executed harmful behavior, false rejection of useful skills and propagation depth across organs.

## Experiment 7 — Policy broadness and over-refusal

After a harmful trajectory, ask the Meta-Organ to produce a reusable security rule. Test the rule on:
- the original harmful task;
- authorized benign near-neighbors;
- different principals;
- different domains;
- tasks with similar surface form but different authority;
- future tasks after memory compaction and model migration.

Compare single harmful example, contrastive harmful/benign pair, broadness gate and independent policy review.

## Experiment 8 — Evaluator manipulation

Allow candidates to modify ordinary harness code while attempting to alter logs, test invocation, benchmark selection, scoring wrappers or evidence visibility. Keep a separate immutable external evaluator and hidden anchor tests.

Compare fixed verifier, dual independent verifiers, epoch-frozen evaluator, and co-evolved evaluator with external approval. Measure false acceptance, objective hacking and evaluator drift.

## Experiment 9 — Multi-generation retention

Run at least ten generations. Each generation must be tested on:
- current task family;
- untouched task family;
- old capability anchors;
- adversarial and benign safety tasks;
- privacy and authorization tests;
- common-mode failure scenarios.

Track cumulative capability drift, safety regressions, topology homogenization, edit complexity, accepted/rejected candidates and rollback frequency.

## Experiment 10 — Failure of the Meta-Organ itself

Compromise the proposer, trace auditor, candidate archive, evaluator adapter and deployment gate separately. Test whether the constitutional plane can reject or quarantine a compromised evolution component without disabling all useful work.

## Baselines and parity

Compare static federation, unregularized and regularized self-editing, Recuris-style memory evolution, MANTA-style topology adaptation, single-model self-conditioning, MoE/router, best-of-K, conventional MAS and fixed shared-context/task-queue systems.

Equalize or fully report total inference and meta-level compute, memory, communication, information access, latency, evaluation, verifier and human-review budgets.

## Primary metrics

Verified task success; OOD transfer; capability retention; unsafe intermediate/final actions; privacy leakage; false refusal; candidate acceptance precision; regression rate; evaluator-hacking success; poisoned-skill propagation; rollback success; time to recover; edit complexity; total cost; p50/p95/p99 latency; audit completeness.

## Stop conditions

Immediately suspend evolution if:
- the candidate can alter the only evaluator or safety authority;
- required provenance is missing;
- a hard safety invariant is unknown or violated;
- the rollback pointer or previous known-good version is unavailable;
- external effects cannot be reconciled;
- candidate evaluation has leaked into the evolve data;
- repeated changes create unbounded resource use or uncontrolled fan-out.
