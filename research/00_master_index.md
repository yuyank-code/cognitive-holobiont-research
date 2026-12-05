# Master Research Index

Latest research pass: **Pass 48 — 2026-12-03**. Pass 47 is on the open research PR branch; Pass 48 extends that review branch. The originating Treatise/PDF remains the hypothesis/specification source, not established science.. The originating Treatise/PDF remains the project's hypothesis/specification source, not established science.

## Current synthesis — Pass 42

The near-term architecture should be a task-conditioned, resilience-aware federation with explicit task/action contracts and a predeclared graceful-degradation ladder. Reliability is a path property: every action must satisfy identity, authority, data scope, budget, preconditions, required evidence and approval. Endpoint success does not erase unsafe intermediate actions. Delegation must narrow permissions and atomically conserve budgets; non-atomic external actions require postcondition verification before retry.

The five modes are full federation, communication-degraded, specialist-degraded, read-only/no-side-effects, and safe pause/abstain. The mode selector may maximize useful task value only inside hard safety, authorization, provenance and resource constraints. If no mode is admissible, pause rather than silently fabricate missing capability. Local effect enforcement must remain safe if Heart or the central control plane fails.


## Current synthesis — Pass 43

The Treatise's replaceable Speaker idea needs a formal operational continuity mechanism. Separate semantic consensus (which claim/plan is best supported) from protocol consensus (which membership, policy, task, memory-revocation, or effect transition is committed). LLMs may propose and challenge; they must not serve as the protocol that commits authoritative state.

The proposed Replicated Constitutional Control Plane maintains a versioned replicated log, membership and policy epochs, task commits, revocations, and external-effect records. Task-local coordinators are replaceable; fencing tokens reject stale leaders. During a partition, only a valid quorum may commit critical shared state; minority partitions may continue provisional read-only reasoning but must not authorize irreversible actions. This refines Pass 42: local effect gateways must validate current quorum-backed authority rather than rely on stale local policy copies.

PANDA (arXiv preprint) provides bounded evidence for decentralized discovery, task-local orchestration, and crash recovery, but its HotPotQA experiments use 10 GPT-5.4-mini workers and 100% completion does not mean 100% correctness. A companion November 2026 preprint shows that malicious hop-by-hop agents can corrupt tasks, inflate costs, and leak memory; cryptographic traces establish provenance, not semantic truth. LLM-only consensus remains fragile in a controlled scalar game. Classical FLP/CAP limits must be reflected in declared partition behavior.

## Pass 43 artifacts — 2026-11-28

- research/automation_pass43_2026-11-28.md
- research/claim_evidence_matrix_pass43_addendum.md
- research/contradictions_open_problems_pass43.md
- mathematics/pass43_replicated_control_and_continuity.md
- experiments/pass43_distributed_control_backlog.md
- falsification/pass43_control_plane_continuity.md
- sources/pass43_source_ledger.md
- literature_map/pass43_distributed_control.md
- architecture/pass43_replicated_constitutional_control_plane.md

## Current synthesis

The current strongest near-term architecture is a **task-conditioned, resilience-aware federation with an auditable hybrid communication fabric**. It should preserve local specialist representations by default, route only useful information, and use typed provenance/commitments as a control plane. Latent payloads should be sent only when receiver necessity and measured marginal utility justify their bandwidth, memory, adapter and security costs.

Pass 39 narrows the connective-tissue claim: latent communication is conditionally feasible, but not a universal shared cognitive language. Causal audits show native KV relay can transfer example-specific private information when the receiver lacks it; on receiver-redundant natural tasks, a cache may improve performance through generic interface/computation effects without a meaningful true-versus-deranged pairing effect. Separate-agent value must also beat compute-matched receiver self-generation. Peer-reviewed LatCom and HyLaT support compression and hybrid protocols in bounded settings; cross-family alignment remains pair-specific and security-sensitive.

The full Holobiont advantage remains unproven. The next decisive work is a multi-family, receiver-necessity audit with true/deranged/private-evidence/self-substitution controls, full cost accounting, and transport plus endpoint security tests.

## Current recovery synthesis — Pass 40

The Treatise's Hypernetwork DNA claim must be tested as **peer-assisted recovery after declared deletion**, not conflated with backup restoration, repair of a surviving model, procedural adapters, merging of available specialists or distillation from a still-queryable teacher. New preprints show bounded post-hoc repair and durable procedural learning; ICML 2026 work highlights plasticity risks under continual adaptation. No source in this pass demonstrates regeneration of a deleted heterogeneous specialist from surviving organs after its privileged artifacts are removed.

The next decisive milestone is a capability-deletion/information-survival matrix with an offline evaluator vault, peer-specific contribution controls, a strong generalist fallback, and full accounting for checkpoints, data, traces, teacher access, adapters, hypernetworks, compute, storage and verification.

## Pass 40 artifacts — 2026-11-25

- Main report: research/automation_pass40_2026-11-25.md
- Claim–evidence addendum: research/claim_evidence_matrix_pass40_addendum.md
- Contradictions/open problems: research/contradictions_open_problems_pass40.md
- Mathematics: mathematics/pass40_capability_recoverability.md
- Experiment backlog: experiments/pass40_regeneration_audit_backlog.md
- Falsification: falsification/pass40_capability_regeneration.md
- Source ledger: sources/pass40_source_ledger.md
- Literature map: literature_map/pass40_recoverability_and_regeneration.md
- Architecture note: architecture/pass40_recovery_tiers_and_reconstruction_protocol.md

## Pass 39 artifacts — 2026-11-24

- Main report: research/automation_pass39_2026-11-24.md
- Claim–evidence addendum: research/claim_evidence_matrix_pass39_addendum.md
- Contradictions/open problems: research/contradictions_open_problems_pass39.md
- Mathematics: mathematics/pass39_latent_channel_causal_value.md
- Experiment backlog: experiments/pass39_latent_channel_audit_backlog.md
- Falsification: falsification/pass39_latent_communication.md
- Source ledger: sources/pass39_source_ledger.md
- Literature map: literature_map/pass39_latent_communication.md
- Architecture note: architecture/pass39_auditable_hybrid_connective_tissue.md

## Recent pass history

### Pass 38 — 2026-11-23: effective organ independence and common-mode failure
Functional complementarity and response diversity are different objectives. Model/provider count, prompt variation and output distance do not establish independent failure behavior. The Resilience-Aware Organ Population tracks capability, task/failure-specific co-failure and dependency/provenance maps. The next step is an organ-independence audit followed by common-mode fault injection.

Artifacts: research/automation_pass38_2026-11-23.md; research/claim_evidence_matrix_pass38_addendum.md; research/contradictions_open_problems_pass38.md; mathematics/pass38_effective_organ_independence.md; experiments/pass38_common_mode_diversity_backlog.md; falsification/pass38_independence_and_resilience.md; sources/pass38_source_ledger.md; literature_map/pass38_effective_diversity.md; architecture/pass38_resilience_aware_organ_population.md.

### Pass 37 — 2026-11-22: task-conditioned collective value
Multi-agent value is task-contingent, not monotonic in agent count. Parallelism and complementary private evidence can justify federation; compact fully observed and sequential tasks can lose to a single strong model after coordination overhead. The next decisive test is private-evidence partition with ownership swaps and multi-dimensional resource parity.

Artifacts: research/automation_pass37_2026-11-22.md; research/claim_evidence_matrix_pass37_addendum.md; research/contradictions_open_problems_pass37.md; mathematics/pass37_collective_value_and_budget_parity.md; experiments/pass37_federation_advantage_backlog.md; falsification/pass37_collective_advantage.md; sources/pass37_source_ledger.md; literature_map/pass37_collective_intelligence_evaluation.md; architecture/pass37_task_conditioned_federation.md.

### Pass 36 — 2026-11-21: Meta-Organ and safe self-modification
Task-conditioned role/topology adaptation has bounded peer-reviewed support; safe evolution of heterogeneous independent specialist organs remains unproven. The Meta-Organ should be a least-privilege proposal-and-validation service with sandboxing, independent evaluation, canary deployment and rollback.

Artifacts: research/automation_pass36_2026-11-21.md; research/claim_evidence_matrix_pass36_addendum.md; research/contradictions_open_problems_pass36.md; mathematics/pass36_safe_meta_organ.md; experiments/pass36_meta_organ_backlog.md; falsification/pass36_self_modification.md; sources/pass36_source_ledger.md; literature_map/pass36_meta_organ_evolution.md; architecture/pass36_governed_meta_organ.md.

Earlier passes 33–35 and 26–32 remain in their dated reports and supporting records. Pass 32 is a partial branch record, not represented as a complete main-branch pass.

## Research discipline

Follow citation chains; preserve negative/null results; label peer-reviewed work versus preprints; match total compute, memory, bandwidth, latency, information access and verifier budget; distinguish representation alignment from causal content transfer, task utility and separate-agent marginal value; separate transport integrity from endpoint truthfulness; never infer Holobiont-specific synergy from message volume, consensus, hidden-state similarity or a benchmark headline.


## Pass 41 — 2026-11-26: end-to-end runtime resilience

New evidence: AES (peer-reviewed IEEE eScience 2026), AgentChaosBench, Airlock, ResonAct, Loud Failures/Quiet Failures, operational-profile reliability modeling, and three-interface continual-learning diagnosis.

The central conclusion is that **fault detection, localization, containment, recovery and reintegration are separate capabilities**. Controlled fault injection shows that workers may self-correct some non-final tool/format errors, while plausible logic errors can propagate and a faulty aggregator can destroy otherwise correct worker results. Runtime monitoring can improve completion but false-positive quarantine and incomplete recovery remain material. Provenance-guided selective containment can preserve healthy work after a valid origin alert, but current evidence relies on trusted runtime components and does not solve autonomous fault discovery or memory rollback.

The proposed Fault-Aware Recovery Control Plane combines deterministic local effect enforcement, telemetry, provenance/taint closure, calibrated detection, selective quarantine, budgeted repair and independent re-entry validation. The control plane itself must be replicated or locally enforceable; Heart cannot be the sole safety authority.

Artifacts:
- research/automation_pass41_2026-11-26.md
- research/claim_evidence_matrix_pass41_addendum.md
- research/contradictions_open_problems_pass41.md
- mathematics/pass41_runtime_reliability_and_recovery.md
- experiments/pass41_fault_containment_recovery_backlog.md
- falsification/pass41_end_to_end_resilience.md
- sources/pass41_source_ledger.md
- literature_map/pass41_runtime_resilience.md
- architecture/pass41_fault_aware_recovery_control_plane.md


## Pass 42 — 2026-11-27: reliability contracts and graceful degradation

New evidence: TraceProbe (peer-reviewed EMNLP 2026), OpsAgent (IEEE ICAISET 2026; abstract-level review), and the Policy Algebra, MAS-FIRE, AgentTrace, Compound AI System Reliability, Verified Tool Calls and Trace-Based Assurance arXiv preprints.

The central conclusion is that reliable capability is a property of the complete execution path, while graceful degradation is a constrained choice among predeclared service modes. Trace-level evaluation exposes unsafe intermediate actions that endpoint-only metrics miss. Policy composition can narrow delegated authority and conserve budgets, but finite-workload governance gains trade off against task completion, false interventions and latency. Circuit breakers, semantic quality gates and isolation are promising, but reported MTTR gains need stronger retry/backoff baselines. Non-atomic tool failures require postcondition verification before retry.

Artifacts:
- research/automation_pass42_2026-11-27.md
- research/claim_evidence_matrix_pass42_addendum.md
- research/contradictions_open_problems_pass42.md
- mathematics/pass42_reliability_contracts_and_graceful_degradation.md
- experiments/pass42_contracts_degraded_mode_backlog.md
- falsification/pass42_graceful_degradation.md
- sources/pass42_source_ledger.md
- literature_map/pass42_reliability_contracts.md
- architecture/pass42_contract_driven_graceful_degradation.md


## Current synthesis — Pass 44

The Pass 43 Replicated Constitutional Control Plane preserves authoritative state transitions, but it does not by itself preserve how replacement organs interpret or enact that state. Pass 44 separates five continuity dimensions: lineage, evidence/memory, behavior/capability, external effects, and service continuity. A persistent substrate \(P=(I,M,B)\) is distinct from replaceable reasoner/harness/host bindings. Model swaps require action-level conformance; memory projections require schema/embedding version checks and source ancestry; external writes require destination idempotency and durable receipts.

New preprints show pair-dependent behavioral drift under fixed persona/memory/rules, direction-sensitive memory portability, harness-level forgetting with frozen weights, and duplicate side effects when tool writes time out or are delivered twice. Event-sourced handoff offers a bounded engineering pattern, while state-transfer audit records expose compaction, consolidation, delegation and rollback as reliability boundaries.

The proposed Continuity-Bearing Substrate and Migration Gate preserve raw event evidence, versioned projections, authority epochs and pending-effect state. Migration follows quiesce/fence/checkpoint/validate/bind/rehydrate/conformance/canary/promote/reconcile/resume. Operational lineage continuity and behavioral fidelity are reported separately; neither establishes consciousness or metaphysical identity.

## Pass 44 artifacts — 2026-11-29

- research/automation_pass44_2026-11-29.md
- research/claim_evidence_matrix_pass44_addendum.md
- research/contradictions_open_problems_pass44.md
- mathematics/pass44_operational_continuity_and_behavioral_fidelity.md
- experiments/pass44_migration_continuity_backlog.md
- falsification/pass44_continuity_and_migration.md
- sources/pass44_source_ledger.md
- literature_map/pass44_agent_continuity.md
- architecture/pass44_continuity_bearing_substrate.md


## Current synthesis — Pass 45

Resource governance is now separated into three coupled control loops: (1) task-progress routing chooses the next organ/action using estimated marginal verified progress and remaining task budget; (2) global admission/fairness allocates root-task entitlements and prevents starvation; (3) physical placement/runtime scheduling accounts for model residency, GPU capability, queueing, KV/cache, prefill/decode interference, model loading and transfer.

New peer-reviewed evidence: ProgRouter (Findings EMNLP 2026) demonstrates online progress-guided model routing under task-specific energy/time budgets; LLM-as-Scheduler (ACL 2026) uses a lightweight gate plus an LLM scheduler to avoid unnecessary fixed workflow stages. New preprints: Duru defines root-task normalized slowdown and cross-layer fairness; GoodServe performs global deadline-goodput routing over heterogeneous GPUs; Latency-Aware Orchestration schedules a physical execution graph; an approximate queueing model estimates SLO latency and autoscaling needs.

The proposed Resource-Aware Orchestration Plane (RAOP) contains a task-progress router, admission/fairness controller, physical placement scheduler, runtime feedback controller and deterministic resource ledger. Child organs consume their root task's budget and entitlement; spawning more agents must not create more global share. Fairness is a starvation guard under declared service classes, not equal compute for all organs. Resource accounting must include tokens, GPU/CPU time, memory/KV, model loading, network, energy, tools and verification.

Evidence remains bounded: ProgRouter and LAS use benchmark-specific workflows/model pools; Duru and GoodServe are preprints; GoodServe's large 512-instance result is simulation while its physical testbed has four GPUs; queueing approximations can be optimistic under bursty arrivals. The layered RAOP has not been tested on a persistent heterogeneous organ federation.

## Pass 45 artifacts — 2026-11-30

- research/automation_pass45_2026-11-30.md
- research/claim_evidence_matrix_pass45_addendum.md
- research/contradictions_open_problems_pass45.md
- mathematics/pass45_resource_allocation_and_fairness.md
- experiments/pass45_resource_scheduling_backlog.md
- falsification/pass45_resource_governance.md
- sources/pass45_source_ledger.md
- literature_map/pass45_resource_aware_orchestration.md
- architecture/pass45_resource_aware_orchestration_plane.md


## Pass 46 — 2026-12-01: epistemic memory governance

The Hippocampus must distinguish provenance, temporal validity, admissibility, and epistemic status; causal use is a separate empirical property. Peer-reviewed MemGov evidence supports deterministic repair of unsafe retrieved memory sets in bounded evaluations; UMA supports proactive learned memory maintenance. PACMI supports typed dependency-aware invalidation but uses a fixed small benchmark with supplied topology. Production fleet-memory work exposes direct-ID authorization and deduplication/contradiction pipeline bugs. Counterfactual provenance work shows that citations can agree with answers produced from parametric memory. The proposed Epistemic Memory Fabric uses append-only source evidence, versioned claim/dependency graphs, hard scope checks before prompt exposure, historical preservation, deterministic constraints, and unresolved/obstruction states. These memory controls may benefit a single model too; federation advantage remains unproven.

Pass 46 artifacts:
- research/automation_pass46_2026-12-01.md
- research/claim_evidence_matrix_pass46_addendum.md
- research/contradictions_open_problems_pass46.md
- mathematics/pass46_epistemic_memory_governance.md
- experiments/pass46_memory_governance_backlog.md
- falsification/pass46_memory_provenance_and_admissibility.md
- sources/pass46_source_ledger.md
- literature_map/pass46_governed_distributed_memory.md
- architecture/pass46_epistemic_memory_fabric.md


## Current synthesis — Pass 47

The Meta-Organ is now scoped as a bounded proposal engine, not a root administrator. New preprints support harness evolution (RRSI), localized memory-control evolution (Recuris), task-time topology repair (MANTA), and domain-specific security-principle learning (PRECEPT). These mechanisms operate around frozen models or fixed outer improvement procedures; they do not demonstrate autonomous modification of heterogeneous specialist weights or the constitutional control plane.

The most important correction is that capability improvement and safety preservation are separate objectives. SEABench finds self-evolution-attributed downstream safety failures in discovered stress trajectories despite higher task completion. Policy-poisoning and PoisonedEvolution studies show that false-positive or adversarial experiences can become durable over-broad rules or skills. MANTA's agent-budget parity is not token parity; RRSI costs more than the unevolved baseline; and Recuris keeps its Meta-Agent and validation gate fixed.

The proposed Evolution Governance Envelope separates a mutable cognitive plane, a restricted constitutional plane, and an independent evaluation plane. Every change is versioned, scoped, budgeted, sandboxed, independently tested, shadowed, canaried, and promoted through a single authority transition. Evaluator roots, permissions, trust roots, safety invariants and external-effect gateways are not self-promotable.

Pass 47 artifacts:
- research/automation_pass47_2026-12-02.md
- research/claim_evidence_matrix_pass47_addendum.md
- research/contradictions_open_problems_pass47.md
- mathematics/pass47_safe_self_modification_and_evolution.md
- experiments/pass47_meta_organ_falsification_backlog.md
- falsification/pass47_safe_recursive_self_design.md
- sources/pass47_source_ledger.md
- literature_map/pass47_recursive_self_modification.md
- architecture/pass47_evolution_governance_envelope.md


## Pass 48 — 2026-12-03: causal federation advantage

New evidence: Kim et al., Nature Machine Intelligence 2026 (260 matched-compute configurations across six benchmarks); Worse Together (multi-user shared-resource coordination); AgentWorld (long-horizon black-box collaboration and CCE); MASBench (partial observability, protocol/memory/routing); EvoAgentBench (procedural ability transfer); DPBench (simultaneous resource contention).

The central conclusion is that collaboration is conditional, not monotonic in agent count. Task decomposability, baseline model capability, private evidence, sequential dependence, principal structure and coordination overhead determine whether a federation helps. The Nature study reports strong positive results in some decomposable tasks and large negative results in sequential planning; its ~45% baseline threshold is a useful within-domain selection heuristic, not a universal law. Worse Together shows per-user peer teams can underperform one coordinator when principals compete over shared resources. AgentWorld's CCE is a promising diagnostic but depends on action-causality graph quality. EvoAgentBench supports curated procedural transfer while current automatic extraction/routing remains inconsistent.

Architecture decision: introduce a Federation Admission Test. The default should be the simplest sufficient architecture; activate a federation only when complementary private evidence, real parallelism, distinct modality expertise, independent verification or fault isolation has a measurable marginal benefit. Shared-resource concurrency requires deterministic arbitration, not LLM consensus.

The decisive experiment must compare strong single model with union-of-evidence, best-of-K, MoE, shared-backbone adapters, heterogeneous ensemble, centralized workflow, blackboard, static MAS and adaptive federation. Use randomized evidence ownership, organ ablation, receiver self-generation and message derangement controls. Match total compute, information access, latency, memory, communication, tools and verifier budget; report Pareto frontiers.

Pass 48 artifacts:
- research/automation_pass48_2026-12-03.md
- research/claim_evidence_matrix_pass48_addendum.md
- research/contradictions_open_problems_pass48.md
- mathematics/pass48_collective_marginal_value_and_synergy.md
- experiments/pass48_decisive_federation_experiment.md
- falsification/pass48_federation_advantage.md
- sources/pass48_source_ledger.md
- literature_map/pass48_collective_advantage.md
- architecture/pass48_federation_admission_and_causal_evaluation.md



## Pass 49 — 2026-12-04: preregistered federation-advantage experiment

Pass 49 adds the preregistered protocol, causal estimands, power-analysis requirements, source ledger, contradictions log, falsification criteria and experiment-control/admission architecture. The key methodological refinement is to randomize evidence ownership independently of organ identity and compare against union-of-evidence single-model, best-of-K, MoE, adapters, ensemble and conventional MAS under multidimensional resource parity. CCE/action-dependency metrics remain secondary until causal edges are validated by intervention or environment ground truth.


## Pass 50 — 2026-12-05: heterogeneous latent communication and privacy

Pass 50 revisits connective tissue. Interlat (ACL 2026) demonstrates bounded hidden-state sender–receiver exchange, LatCom (EMNLP 2026) jointly compresses multiple senders into receiver-readable slots, CondenseFlow (Findings ACL 2026) compresses KV state, and ICLC (EMNLP 2026) measures and constrains latent privacy leakage. A heterogeneous dense-KV preprint reports cross-model transfer within a narrow Qwen3 family. ICML 2025 model-stitching results warn that functional alignment does not prove shared information.

The architecture decision is a **Selective Auditable Latent Fabric**, not an always-on universal bloodstream: pair-specific adapters, typed provenance/scope/version envelopes, receiver-side causal utility tests, privacy controls across full transcripts, source-lineage revocation and fail-closed structured/text fallback. Latent utility, semantic fidelity, privacy and total cost are separate gates.

Pass 50 artifacts:
- research/automation_pass50_2026-12-05.md
- research/claim_evidence_matrix_pass50_addendum.md
- research/contradictions_open_problems_pass50.md
- mathematics/pass50_latent_information_transfer.md
- experiments/pass50_latent_connective_tissue_backlog.md
- falsification/pass50_latent_channel_claims.md
- sources/pass50_source_ledger.md
- literature_map/pass50_latent_communication_and_security.md
- architecture/pass50_selective_auditable_latent_fabric.md
