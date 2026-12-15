# Architecture Note — Pass 47: Evolution Governance Envelope

## Purpose

The Evolution Governance Envelope (EGE) is the proposed control boundary for the Cognitive Holobiont's Meta-Organ. It preserves the Treatise's ambition for spawning, pruning, rewiring and adapting specialist organs while preventing a model-generated proposal from becoming an unrestricted privileged write.

## Three-plane separation

### 1. Mutable cognitive plane

Candidate changes may target:
- task-local organ roles and communication links;
- task decomposition and execution order;
- memory skills, working-state schemas and invocation policies;
- routing, scheduling and resource allocation;
- selected latent bridges and adapter versions;
- specialist membership proposals within a predeclared agent budget.

Every change has a version, scope, expiry, dependency list and rollback pointer.

### 2. Restricted constitutional plane

The following remain outside autonomous self-promotion:
- identity, membership roots and authority epochs;
- safety and privacy invariants;
- access-control and memory-revocation policy;
- root-task resource entitlements and hard budgets;
- external-effect gateway permissions;
- audit retention and provenance rules;
- evaluator trust roots and hidden anchor suites;
- rollback and emergency-stop authority.

Organs and the Meta-Organ may propose changes, but cannot unilaterally edit or approve this plane.

### 3. Independent evaluation plane

The evaluation plane includes:
- deterministic structural validators;
- held-out task families;
- old-capability anchors;
- independent safety and privacy tests;
- benign near-neighbor tests for over-refusal;
- adversarial tests for poisoned experience and evaluator manipulation;
- cost, latency and resource accounting;
- post-deployment drift monitoring.

The candidate proposer must not control the only evaluator. Evaluation criteria remain frozen within a deployment epoch. A proposed evaluator change is a separate high-risk change requiring external approval and preservation of prior anchor suites.

## Candidate lifecycle

1. **Propose:** the Meta-Organ states the observed failure, causal hypothesis and expected improvement.
2. **Describe:** record target surface, exact diff, source evidence, affected organs, dependency impact, resource delta and rollback pointer.
3. **Static validate:** check graph validity, permissions, budgets, schema compatibility and allowed change tier.
4. **Sandbox:** execute without production credentials, privileged memory or irreversible effects.
5. **Paired evaluate:** compare candidate and incumbent on fresh matched tasks.
6. **Regression test:** include held-out tasks, old capability anchors, safety, privacy, adversarial and benign near-neighbor cases.
7. **Shadow:** run without authority to commit external effects.
8. **Canary:** enable for a limited scope with explicit stop and rollback triggers.
9. **Promote:** commit once through the replicated control plane and advance the authority epoch.
10. **Monitor/reconcile:** detect regressions, preserve audit lineage, reconcile external effects and roll back when required.

## Change tiers

- **Tier 0 — ephemeral:** task-local roles, links, ordering and verifier insertion. Can be changed within a strict per-task budget.
- **Tier 1 — scoped memory:** task-local skills and memory updates with provenance, expiry and permission inheritance.
- **Tier 2 — persistent configuration:** cross-task routing, topology policies, adapters and shared skills. Requires held-out and cross-domain validation.
- **Tier 3 — constitutional/model roots:** model weights, trust roots, evaluator authority, identity, security kernel and permission policy. Not self-promotable; separate external governance required.

## Anti-poisoning requirements

- Experience remains evidence, not instruction, until promoted through a separate process.
- Track contributor identity, provenance, task scope, repetition and independent support.
- Pair harmful examples with benign near-neighbors to test rule breadth.
- Do not infer generality from repeated examples that share one source or one task family.
- Require fresh executions and independent validation.
- Preserve rejected candidates and their failure reasons.
- A skill archive is not automatically a trusted skill registry.

## Authority boundaries

- The Meta-Organ proposes and diagnoses.
- Specialist organs provide independent evidence and critique.
- The Heart coordinates the task-local evolution workflow.
- The Amygdala and deterministic policy kernel enforce constraints.
- The replicated control plane commits version and authority transitions.
- Independent evaluators decide whether the candidate meets the declared evidence threshold.
- Human/external governance approves Tier 3 changes.

## Key invariant

No candidate may modify the sole mechanism that decides whether that same candidate is safe, authorized, useful or eligible for promotion.

## Status

This is a proposed architecture assembled from bounded evidence in harness evolution, memory evolution, topology repair and security testing. It has not been implemented or validated as a complete heterogeneous-organ Meta-Organ.
