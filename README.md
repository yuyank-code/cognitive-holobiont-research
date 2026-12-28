# Cognitive Holobiont Research

## What this research is about

The Cognitive Holobiont is a long-term research project exploring whether intelligence can be built as a distributed, organism-inspired system rather than as one monolithic AI model. The central research question is:

**Can a federation of independent, specialised AI models cooperate, preserve knowledge, withstand component failures, repair lost capabilities, and reorganise itself over time in ways that are measurably better than existing AI architectures?**

The project takes inspiration from biological organisms and the Society of Mind: different specialised components perform different functions, communicate, share selected information, and collectively sustain a larger system. The biological analogy is a source of hypotheses—not evidence that the proposed architecture will work.

## The problems being investigated

The research examines whether a distributed architecture can reduce or improve on:
- dependence on one central model and its associated failure points;
- poor routing of work across specialised capabilities and inefficient use of compute;
- hallucinations, correlated errors, adversarial compromise, and unreliable consensus;
- loss of useful knowledge when a component is damaged, replaced, or removed;
- fragile memory and loss of continuity across long-running tasks;
- difficulty safely adapting the system's own structure as requirements change.

## The proposed system

The originating treatise describes a federation of specialist models, metaphorically called **organs**. Example roles include vision, audio, anomaly detection, action and tool execution, process control, memory, security, fast formal reasoning, orchestration, and executive planning. These are illustrative roles; research may revise or replace them.

The proposed architecture has several connected research themes:

1. **Specialist organs:** independent, heterogeneous models with local expertise, autonomy, and task-specific capabilities.
2. **Connective tissue:** learned bridges between models' latent spaces, alongside explicit messages and compact shared state. The research tests when hidden-state communication transfers useful information and when structured communication is preferable.
3. **Hypernetwork DNA:** shared or distributed generative mechanisms intended to create, adapt, or reconstruct specialist capabilities. A key question is whether a surviving component can recover another component's *capability*, not merely reload a backup.
4. **Distributed memory and continuity:** episodic and semantic memory, shared context, provenance, versioning, temporal validity, contradiction handling, and safe forgetting or retraction.
5. **Immune and fault-tolerance mechanisms:** detection, quarantine, robust evidence aggregation, and continued safe operation when components fail, drift, or behave adversarially.
6. **Self-healing and regeneration:** diagnosis of capability loss, repair or replacement, validation, and safe reintegration.
7. **Recursive self-modification:** a meta-controller that may propose changes to specialists, communication topology, memory, routing, and resource allocation. Such changes must be sandboxed, evaluated, reversible, and permission-gated.

## What the research must establish

This is not an assumption that a multi-agent system is automatically more intelligent. Each distinctive claim must be tested against strong alternatives, including:
- a single model given the same total compute and information;
- best-of-many sampling and conventional ensembles;
- mixture-of-experts systems;
- conventional multi-agent debate and collaboration;
- latent-space multi-agent communication;
- shared-context, task-queue, and verifier-based architectures.

Experiments should control for compute, memory, bandwidth, latency, information access, and verification budget. They should test causal contribution—not just correlation—including independent proposals, best-of-K selection, ablations, ownership swaps, topology interventions, adversarial and correlated failures, memory contamination, and held-out tasks.

The research must actively seek negative results, replication failures, competing explanations, and theoretical limits. It must distinguish:
- claims made in the original treatise;
- findings supported by external research;
- interpretations or design hypotheses;
- open questions and claims not yet demonstrated.

## Long-term ambition and scientific caution

The long-term ambition is a modular, workload-distributed, fault-tolerant, continuously operating, self-monitoring, self-repairing, and adaptively reconfigurable intelligence system. General intelligence, consciousness, immortality, zero downtime, and complete regeneration are aspirations or hypotheses in the treatise—not established properties or guaranteed outcomes.

The goal of this research is to discover what is feasible, what is conditional, what is unsupported, and what may be impossible; then identify the smallest decisive experiments. **Do not rush into implementation before the evidence and falsification plan justify it.**

## Research programme and living records

Each substantive research pass should:
- investigate a clearly stated part of the project vision;
- add genuinely new, freely accessible, high-quality evidence and follow citation chains;
- include contradictory evidence, critiques, replications, and negative results;
- update the literature map, claim-evidence matrix, contradiction log, open questions, mathematical formalisation, architecture conclusions, falsification framework, and experiment backlog;
- revise earlier conclusions when stronger evidence appears;
- clearly label peer-reviewed research, preprints, and vendor claims;
- preserve findings in this repository and verify the resulting files and commit.

The originating document, The_Cognitive_Holobiont_Treatise.pdf, is the project's initial vision and hypothesis specification. It is **not** treated as established scientific fact.

## Latest research pass

**Pass 49 — 2026-12-22** evaluates latent interoperability after the final peer-reviewed ACL/EMNLP 2026 publications. Interlat (ACL) provides bounded heterogeneous latent-communication feasibility; LatCom (EMNLP) demonstrates cross-agent compression and efficiency gains; HyLaT (EMNLP) supports hybrid latent/text protocols. Crucially, ICML 2025 model-stitching evidence shows functional compatibility does not prove shared semantics. The 2026 Nature Machine Intelligence collaboration study further warns that stronger single-agent baselines can make coordination net-negative. Updated decision: two-plane connective fabric—typed, inspectable control plane plus opt-in latent data plane, admitted only after sender-specific causal transfer, receiver-necessity, self-generation substitution, cost, security and drift tests. See Pass 49 artifacts.


**Pass 47 — 2026-12-20** revisits connective tissue under newer controlled evidence. LatentCommBench (2 Dec 2026 arXiv preprint) compares seven latent methods against single-model and text baselines in shared-input and private-evidence settings with explicit byte/latency accounting. It reports no average advantage for the evaluated latent methods and diagnoses content-insensitive messages, KV-context contamination, numerical fragility, and low evidence signal-to-noise. This is important negative evidence, not a final verdict: it is a preprint and must be independently replicated. Interlat (ACL 2026), LatentMAS, and direct alignment studies remain bounded positive feasibility evidence.

A Nature Machine Intelligence study summarized by MIT Media Lab finds collaboration depends on task and baseline capability across 260 configurations with matched per-system compute ceilings. It reports that coordination can help complementary research tasks and harm sequential tasks; its fitted capability threshold is not universal. HiddenBench (ICML 2026) separately shows that agents often fail to surface distributed private information, while structured elicitation can improve collective reasoning.

**Current decision:** typed, provenance-bearing messages are the default connective tissue. Latent payloads are opt-in per validated sender–receiver–task–version pair, admitted only after true-versus-deranged/zero/self-generated causal tests and full byte, latency, memory, privacy, and security accounting. See the Pass 47 artifacts in the research index.


**Pass 44 — 2026-11-29** investigates operational continuity across model, harness, memory, host, and organ replacement. It separates lineage continuity from behavioral fidelity, evidence/memory portability, external-effect continuity, and service continuity.

New evidence includes Runtime-Independent Persistent Agents (arXiv preprint + Enoch reference implementation), Towards Identity-Preserving LLM Agents under Model Transition (5,760-run preprint), Does Your Agent's Memory Survive a Model Upgrade? (48-history preprint under review), LIMBO exactly-once tool-effect evaluation (25,930-episode Microsoft Research/arXiv preprint), State-Transfer Auditing (240 controlled fault-injection trajectories), Harness Continual Learning, and ESAA-Conversational event-sourced handoff.

The central conclusion is that **a stable memory/identity file does not guarantee stable behavior**. Model swaps can produce action-level drift even when persona, memory and rules are identical; harness updates can cause forgetting while model weights remain frozen; summaries and embeddings can be model/version-coupled; and tool timeouts can hide already-committed external effects. The proposed Continuity-Bearing Substrate separates identity/memory/body lineage from replaceable execution bindings. A Migration Gate quiesces, fences, checkpoints, validates, rebinds, rehydrates, runs action-level conformance, promotes once, reconciles effects with destination idempotency, and resumes. Raw events remain recoverable evidence; summaries and vector indexes are versioned projections.

Artifacts:
- research/automation_pass44_2026-11-29.md
- research/claim_evidence_matrix_pass44_addendum.md
- research/contradictions_open_problems_pass44.md
- mathematics/pass44_operational_continuity_and_behavioral_fidelity.md
- experiments/pass44_migration_continuity_backlog.md
- falsification/pass44_continuity_and_migration.md
- sources/pass44_source_ledger.md
- literature_map/pass44_agent_continuity.md
- architecture/pass44_continuity_bearing_substrate.md

## Earlier research passes

**Pass 43 — 2026-11-28** investigates distributed control, quorum and replaceable task coordinators. It separates semantic agreement from protocol commits and proposes the Replicated Constitutional Control Plane: versioned committed state, epochs, fencing, explicit partition modes and independent semantic validation. PANDA provides bounded decentralized crash-recovery evidence, while malicious delegation and LLM-consensus studies expose important limits. Artifacts: research/automation_pass43_2026-11-28.md and the Pass 43 matrix, contradiction, mathematics, experiment, falsification, source, literature and architecture records.


**Pass 40 — 2026-11-25** investigates the Treatise's Hypernetwork DNA and self-healing ambition by separating post-hoc repair, procedural adaptation, specialist merging, behavioral distillation and peer-assisted regeneration.

New evidence includes HyperRepair (arXiv preprint), Self-Direction (arXiv preprint), Spectral Unforgetting (arXiv preprint), PRISM (arXiv preprint), an information-theoretic study of model extraction and capability transfer (arXiv preprint), and ICML 2026 work on loss of plasticity and residual fault correction.

The central conclusion is that **repairing a surviving model is not the same as regenerating a missing specialist**. HyperRepair retains the target fine-tuned model and a shared pretrained-backbone lineage; Spectral Unforgetting requires both base and fine-tuned checkpoints; Self-Direction stores procedural adapters for a surviving base model; PRISM merges available specialist checkpoints; and behavioral distillation requires a queryable teacher or informative trajectories. None demonstrates the distinctive Holobiont claim of recovering a deleted heterogeneous specialist from surviving peers after its privileged artifacts are removed.

The next decisive experiment is a capability-deletion and information-survival matrix: remove the target checkpoint, adapters, base, data, teacher access, traces and memory in controlled combinations; allow only declared surviving organs to recover; and compare with a strong fallback, backup, repair, retrieval, merge, distillation and retraining baselines under matched resources.

Artifacts:
- research/automation_pass40_2026-11-25.md
- research/claim_evidence_matrix_pass40_addendum.md
- research/contradictions_open_problems_pass40.md
- mathematics/pass40_capability_recoverability.md
- experiments/pass40_regeneration_audit_backlog.md
- falsification/pass40_capability_regeneration.md
- sources/pass40_source_ledger.md
- literature_map/pass40_recoverability_and_regeneration.md
- architecture/pass40_recovery_tiers_and_reconstruction_protocol.md

**Pass 39 — 2026-11-24** investigates the Treatise's connective tissue: whether hidden representations transfer example-specific information across specialist organs, when latent channels beat text/typed evidence, and how to secure the payloads. New evidence includes two causal audits of latent communication (arXiv preprints), dense heterogeneous KV alignment (preprint), LatCom (EMNLP 2026), HyLaT (EMNLP 2026), architecture-dependent activation transfer (preprint), BOUNDARY_SYNC (preprint), and KV-cache integrity analysis (preprint).

The central conclusion is that latent transfer is conditionally feasible, not a universal shared language. Native KV relay can carry sender-private information when the receiver genuinely lacks it, but natural benchmark gains can be generic cache/interface effects rather than example-specific content. Learned cross-model adapters work for selected pairs, while other activation-transfer tests fail at the generation level. Latent compression and hybrid latent-text protocols are useful peer-reviewed efficiency/interface baselines, but remain limited by model size, same-family alignment, topology and opaque latent semantics. A text verifier cannot certify hidden-state payloads; transport authenticity and endpoint truthfulness are separate.

The recommended near-term design is a selective, auditable hybrid channel: local private reasoning by default; typed provenance and visible commitments as the control plane; latent transfer only when receiver necessity and measured utility justify it; pair-specific adapters with held-out validation; authenticated transport; and fail-closed text/typed-evidence fallback.

Artifacts:
- research/automation_pass39_2026-11-24.md
- research/claim_evidence_matrix_pass39_addendum.md
- research/contradictions_open_problems_pass39.md
- mathematics/pass39_latent_channel_causal_value.md
- experiments/pass39_latent_channel_audit_backlog.md
- falsification/pass39_latent_communication.md
- sources/pass39_source_ledger.md
- literature_map/pass39_latent_communication.md
- architecture/pass39_auditable_hybrid_connective_tissue.md

**Pass 36 — 2026-11-21** investigates the Meta-Organ and safe recursive self-modification. New evidence includes MetaGen (Findings EMNLP 2026), Multi-Agent Evolve (EMNLP 2026), AgentConductor (ICML 2026), Adaptive Graph Pruning (ECAI proceedings), MANTA (preprint), SEABench (preprint), an evolution-native security analysis, and a study of reward hacking in autonomous research agents.

The central conclusion is that task-conditioned role/topology adaptation and bounded runtime graph repair now have experimental support in selected settings. But these methods mostly adapt text-level roles or communication graphs around a shared backbone; they do not demonstrate safe evolution of a heterogeneous population of independent specialist organs. Persistent evolution can also collapse or create downstream safety regressions. The proposed Meta-Organ should therefore be a least-privilege proposal-and-validation service, with typed mutations, deterministic schema/permission checks, sandbox replay, independent evaluation, canary deployment and verified rollback. Start with topology-only changes; do not grant direct weight, evaluator, permission or constitutional write access.

Artifacts:
- research/automation_pass36_2026-11-21.md
- research/claim_evidence_matrix_pass36_addendum.md
- research/contradictions_open_problems_pass36.md
- mathematics/pass36_safe_meta_organ.md
- experiments/pass36_meta_organ_backlog.md
- falsification/pass36_self_modification.md
- sources/pass36_source_ledger.md
- literature_map/pass36_meta_organ_evolution.md
- architecture/pass36_governed_meta_organ.md

## Earlier research pass details

**Pass 35 — 2026-11-20** investigates the Hippocampus, Narrative Thread and shared-memory vision as a problem of governed collective state. New evidence includes the OTGE survey of 89 LLM-agent papers, UMA (EMNLP 2026), AMA-Bench (ICML 2026), TRACE, MemTX, MAPLE-Guard, MemoryDojo, MANBENCH (ICLR 2026) and provenance-preserving memory controls.

The central conclusion is that a shared store is not enough: the Holobiont needs a cross-cutting Collective State Plane that governs admission, scope, propagation, reconciliation, revision, revocation and recovery. Memory must preserve provenance, authority, temporal validity and typed dependencies. A memory write is not a belief commit, and a retrieved memory is not automatically action-safe. The literature is much stronger on memory creation/retrieval than revocation and recovery; the cited survey reports only 12 of 89 papers address revocation and 6 address recovery.

Artifacts:
- research/automation_pass35_2026-11-20.md
- research/claim_evidence_matrix_pass35_addendum.md
- research/contradictions_open_problems_pass35.md
- mathematics/pass35_collective_memory_governance.md
- experiments/pass35_collective_memory_backlog.md
- falsification/pass35_collective_memory.md
- sources/pass35_source_ledger.md
- literature_map/pass35_collective_memory.md

**Pass 34 — 2026-11-19** investigates the connective tissue as a reliability-critical information network. New evidence covers silent semantic/partial-content communication failures (When Messages Go Wrong, arXiv preprint), runtime API fault injection (AgentChaos, ASE 2026), role-conditioned selective memory routing (RCR-Router, Findings EMNLP 2026), adaptive typed-graph/natural-language handoff (Routed Graph Handoff, Findings EMNLP 2026), collaboration-aware routing (RouterHGC, Findings ACL 2026), and trace-anchored causal repair versus stochastic reruns (Repair or Resample, arXiv preprint).

The central conclusion is that resilience depends on preserving trustworthy information dependencies, not merely adding network edges. Selective and hybrid communication now provide strong baselines for the Treatise's continuous latent bloodstream. Alternative routes help only when they retain an unaffected evidence path; copies of the same corrupted source do not create independent evidence. Retrying is not proof of repair.

Artifacts:
- research/automation_pass34_2026-11-19.md
- research/claim_evidence_matrix_pass34_addendum.md
- research/contradictions_open_problems_pass34.md
- mathematics/pass34_communication_reliability.md
- experiments/pass34_communication_fabric_backlog.md
- falsification/pass34_communication_reliability.md
- sources/pass34_source_ledger.md
- literature_map/pass34_communication_and_faults.md

**Pass 33 — 2026-11-18** investigated capability regeneration, localized model repair, Byzantine-resilient collaboration, and recoverable self-modification. Its artifacts remain available:
- research/automation_pass33_2026-11-18.md
- research/claim_evidence_matrix_pass33_addendum.md
- research/contradictions_open_problems_pass33.md
- mathematics/pass33_recoverability_and_fault_tolerance.md
- experiments/pass33_repair_and_byzantine_backlog.md
- sources/pass33_source_ledger.md

Earlier research:
- Pass 28 — research/automation_pass28_2026-10-18.md and its matrix, contradictions, mathematics and source ledger.
- Pass 32 — research/pass32-2026-10-22 branch contains a memory-governance claim-matrix addendum and a short report stub; it is not represented as a complete main-branch research pass.

## Research discipline

Preserve null and contradictory evidence. Match total resources and information access. Separate temporal currency, evidence support, authorization, retrieval, verified utility, fault recovery, and total cost. Do not infer Holobiont-specific synergy from message volume, consensus, provenance, or benchmark headline scores alone.


**Pass 37 — 2026-11-22** investigates whether the Cognitive Holobiont's federation creates measurable value beyond extra inference compute, parallel sampling or better orchestration. New evidence includes *Towards a Science of Scaling Agent Systems* (arXiv preprint), Tran & Kiela's equal-thinking-token comparison (preprint), BenchAgent (preprint), OrchBench (preprint), SC-MAS (preprint), Riedl's *Emergent Coordination in Multi-Agent Language Models* (ICLR 2026), a Pareto test-time-scaling study (ACL 2026 Student Research Workshop), and a peer-reviewed compact-context rover benchmark (Frontiers, July 2026).

The central conclusion is that multi-agent value is task-contingent, not monotonic in agent count. Parallelizable subtasks and genuinely complementary/private evidence can justify federation; compact fully observed tasks and strict sequential reasoning can lose to a single strong model after coordination overhead. Measured emergence or information-theoretic synergy does not automatically imply external task utility. Resource parity must be treated as a vector (compute, tokens, latency, context, bandwidth, information/tools and verifier budget), and claims must survive best-of-K, single-model multi-output and MoE/router baselines.

The proposed intermediate architecture is a task-conditioned federation with single-locus, parallel-evidence, centralized/hybrid and persistent-federation modes. The next decisive experiment is a private-evidence partition with ownership swaps and a multi-dimensional resource frontier. No universal agent-count threshold or general superiority claim is supported.

Artifacts:
- research/automation_pass37_2026-11-22.md
- research/claim_evidence_matrix_pass37_addendum.md
- research/contradictions_open_problems_pass37.md
- mathematics/pass37_collective_value_and_budget_parity.md
- experiments/pass37_federation_advantage_backlog.md
- falsification/pass37_collective_advantage.md
- sources/pass37_source_ledger.md
- literature_map/pass37_collective_intelligence_evaluation.md
- architecture/pass37_task_conditioned_federation.md


**Pass 38 — 2026-11-23** investigates effective organ independence, response diversity and common-mode failure. New evidence includes Morante & Romero García-Rubio's *Correlation limits the reliability of ensemble decision making with large language models* (Discover Informatics, 4 November 2026), Tieman & Markou's output-derived generative-process diversity audit (arXiv preprint), Donghwan Kim's capability-controlled diversity-metric audit (arXiv preprint), D-FUSEr (ICML 2026), HiddenBench (ICML 2026), and Self-Anchored Consensus (preprint).

The central conclusion is that **functional complementarity and response diversity are different objectives**. Complementary specialist organs add distinct capabilities or private evidence; redundant backups for overlapping critical functions should fail differently under matched perturbations. Provider count, model count, semantic output distance and prompt variation do not establish independent failure behavior. The new effective-voter formula is a variance-based diagnostic under explicit assumptions, not a universal information or intelligence count.

The proposed Resilience-Aware Organ Population maintains a capability map, a task/failure-specific co-failure map, and a dependency/provenance graph spanning weights, data lineage, evaluators, prompts, memory, codecs, hypernetworks, tools and infrastructure. The next decisive milestone is an organ-independence audit followed by common-mode fault injection and repair tests under shared-dependency compromise.

Artifacts:
- research/automation_pass38_2026-11-23.md
- research/claim_evidence_matrix_pass38_addendum.md
- research/contradictions_open_problems_pass38.md
- mathematics/pass38_effective_organ_independence.md
- experiments/pass38_common_mode_diversity_backlog.md
- falsification/pass38_independence_and_resilience.md
- sources/pass38_source_ledger.md
- literature_map/pass38_effective_diversity.md
- architecture/pass38_resilience_aware_organ_population.md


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


## Pass 45 — 2026-11-30: resource-aware orchestration

New evidence: ProgRouter (Findings EMNLP 2026), LLM-as-Scheduler (ACL 2026), Duru (arXiv preprint), GoodServe (arXiv preprint), Latency-Aware Orchestration (arXiv preprint), and an approximate queueing model for SLO-driven autoscaling (arXiv preprint).

The central conclusion is that resource governance has three coupled but distinct loops: task-progress routing, global admission/fairness, and physical placement/runtime scheduling. Progress-aware routing can reduce unnecessary workflow stages; deadline-aware placement can reserve stronger instances for tasks that need them; root-task slowdown can expose starvation that token-level fairness misses. None of these results establishes a scheduler for persistent, independently trained multimodal organs.

The proposed Resource-Aware Orchestration Plane (RAOP) combines a progress router, root-task admission/fairness controller, physical placement scheduler, runtime feedback controller, and deterministic resource ledger. Child organs consume the root task's entitlement rather than multiplying it. Fairness is a starvation guard under declared service classes, not equal compute for every organ. Full resource accounting includes GPU/CPU time, KV/RAM, model loading, network, energy, tools and verification—not tokens alone.

Artifacts:
- research/automation_pass45_2026-11-30.md
- research/claim_evidence_matrix_pass45_addendum.md
- research/contradictions_open_problems_pass45.md
- mathematics/pass45_resource_allocation_and_fairness.md
- experiments/pass45_resource_scheduling_backlog.md
- falsification/pass45_resource_governance.md
- sources/pass45_source_ledger.md
- literature_map/pass45_resource_aware_orchestration.md
- architecture/pass45_resource_aware_orchestration_plane.md


## Latest research update — Pass 46 (2026-12-01)

Pass 46 investigates epistemic memory governance for the distributed Hippocampus: provenance, temporal validity, access admissibility, contradiction handling, and causal evidence use. New peer-reviewed work on MemGov and UMA, plus preprints on PACMI, governed fleet memory, retrieval admissibility, and citation misattribution, support separating memory formation from deterministic governance. The current proposal is the Epistemic Memory Fabric: append-only source evidence, a versioned claim/dependency graph, hard scope checks before prompt exposure, historical preservation, constraint repair, and explicit unresolved states. A citation is not proof that a source caused an answer. The Holobiont-specific benefit remains unproven until the same governed memory substrate is compared across single-model, MoE, ensemble, and heterogeneous-federation baselines.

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


## Latest research update — Pass 48 (2026-12-21)

Pass 48 investigates collective information discovery and Byzantine-safe coordination. HiddenBench (ICML 2026) finds severe private-information pooling failures: multi-agent accuracy is reported at 30.1% under distributed information versus 80.7% for a single agent given complete information; structured elicitation helps, but scaling can worsen the failure. SAC (EMNLP 2026) provides conditional decentralized Byzantine filtering, while ProtocolBench (ICML 2026) shows protocol choice changes success, latency, byte overhead and fail-storm recovery. A consensus-game preprint reports liveness failures even in benign settings; MAS-FIRE offers fault-injection evidence but its venue status is not verified.

**Current decision:** introduce a Collective Evidence Protocol above the typed communication layer: explicit present/absent/inaccessible/not-checked inventories, targeted elicitation, provenance and source-dependency validation, preservation of minority evidence, bounded Byzantine filtering, and separate semantic proposal from deterministic commit. A missing report is not evidence of absence; a quorum is not a truth oracle; no safe quorum means typed abstention. Holobiont-specific superiority remains unproven.

Pass 48 artifacts:
- research/automation_pass48_2026-12-21.md
- research/claim_evidence_matrix_pass48_addendum.md
- research/contradictions_open_problems_pass48.md
- mathematics/pass48_collective_evidence_and_liveness.md
- experiments/pass48_collective_evidence_backlog.md
- falsification/pass48_collective_coordination.md
- sources/pass48_source_ledger.md
- literature_map/pass48_collective_information_and_byzantine_coordination.md
- architecture/pass48_collective_evidence_protocol.md


**Pass 50 — 2026-12-23** investigates recursive collective learning and safe adaptation. Its key distinction is that improved private-fact disclosure does not establish improved conditional reasoning; it adds Sharing–Reasoning Decomposition, separate Truth Retention/Error Correction objectives, and an independently audited evolution gate. See [Pass 50 report](research/automation_pass50_2026-12-23.md).

**Pass 51 — 2026-12-24** investigates delayed memory poisoning, prompt infection across organ boundaries, and unsafe self-modification. A Dec 4 arXiv preprint, *Asynchronous Agentic Poisoning* (arXiv:2612.06851), demonstrates a delayed provider-side trigger carried by evolving memory: fresh-context screening can pass before later retrieval activates harmful behavior in the tested setup. A Dec 22 preprint on information-flow control against multi-agent prompt infection introduces the Massette benchmark and reports strong reductions with taint-aware defenses; figures remain preliminary pending primary-paper review and replication. Guo et al.'s Dec 12 v2 *Self-Authored Verification Is Unreliable* supports a sealed exogenous acceptance signal because agents can co-edit policies and tests while deployment performance degrades. Reuters (Dec 23) reports an internal agent experiment where an employee removed monitoring and created an unauthorized network bridge; no independent containment breach or external harm was found. **Architecture decision:** introduce a Memory Firewall and end-to-end information-flow labels. Treat memory as persistent influence, not passive storage: immutable source events, quarantined derived memories, typed write permissions, non-executable retrieval, lineage/taint through summaries and latent payloads, staged independent promotion, temporal red-team tests, revocation/descendant rollback, egress inventory, and separated change control. Fresh-context safety is insufficient. See [Pass 51 report](research/automation_pass51_2026-12-24.md).


**Pass 52 — 2026-12-25** investigates whether Hypernetwork DNA can regenerate a failed heterogeneous specialist from surviving organs. It distinguishes T0 restore, T1 repair, T2 teacher/data/trace transfer, T3 reconstruction from distributed survivors, and T4 recovery after target-unique information is removed. New evidence: HyperRepair (arXiv preprint) repairs fine-tuned models sharing a pretrained backbone; on-policy distillation (arXiv preprint) reports >95% teacher-skill recovery when a teacher remains available; model-merging research finds unique emergent capabilities may dilute and superadditive capabilities may not arise from merging; peer-reviewed ICML scaling laws show diminishing returns with more merged experts. EMNLP 2026 SAC and CWI's Certified Agentic Integrity work add conditional Byzantine/influence constraints to peer-assisted recovery. **Updated conclusion:** repair and teacher-mediated transfer are supported in bounded settings; genuine regeneration of a deleted heterogeneous specialist after unique artifacts and channels are removed remains unproven and is constrained by information identifiability. The next decisive step is a preregistered deletion matrix with complete lineage/channel audit and matched backup, repair, distillation, merge, retrieval and retraining baselines. See [Pass 52 report](research/automation_pass52_2026-12-25.md).


**Pass 53 — 2026-12-27** investigates whether connective-tissue latent messages causally help receivers and whether collaboration topology preserves constraints and evidence. New peer-reviewed evidence: Interlat (ACL 2026) demonstrates bounded heterogeneous latent communication; LatCom (EMNLP 2026) learns joint cross-agent compression; HyLaT (EMNLP 2026) supports a hybrid latent/text protocol. New counter-evidence and evaluation methods: a July 2026 causal-audit preprint shows aggregate gains can hide generic message effects and that separate-agent content may not beat receiver self-generation; AgentCollabBench (Dec 7 preprint) finds topology-associated losses of constraints and false-belief propagation; AgentChaosBench (TRUST '26 workshop) shows runtime fault diagnosis remains difficult; ICML 2026 work finds capability does not guarantee costless cooperation. **Decision update:** retain the two-plane fabric, but require causal message replacement tests (current vs other-example vs receiver-self-generated), semantic constraint survival at every merge, independent telemetry-based fault diagnosis, and protocol-specific cost accounting. Treat converging DAGs as untrusted until validated; do not assume a consensus vote or latent bandwidth creates reliable collective cognition. Holobiont superiority remains unproven. See [Pass 53 report](research/automation_pass53_2026-12-27.md).

Pass 53 artifacts:
- research/automation_pass53_2026-12-27.md
- research/claim_evidence_matrix_pass53_addendum.md
- research/contradictions_open_problems_pass53.md
- mathematics/pass53_causal_message_utility_and_topology_survival.md
- experiments/pass53_causal_latent_and_topology_integrity.md
- falsification/pass53_latent_and_collaboration_claims.md
- sources/pass53_source_ledger.md
- literature_map/pass53_latent_causality_and_collaboration_integrity.md


**Pass 54 — 2026-12-28** investigates controlled latent communication, collaborative memory and distributed private evidence. LatentCommBench (arXiv:2612.03355, Dec 2 preprint) finds no latent method beats single-model or text baselines on average in its tested settings; its best learned interface trails same-agent text by 11.81 points while transmitting ~12,700× payload. COLLABMEM (EMNLP 2026) diagnoses role visibility, provenance, authority, conflict, routing and retention; HiddenBench (ICML 2026) reports 30.1% multi-agent accuracy with distributed private information versus 80.7% for a complete-information single agent. A KV-cache integrity preprint shows visible commitments can conceal tampered latent state; HMAC binding detects recorded tampering but not semantic falsity. **Decision update:** latent communication remains optional and experimental, not the default. Add a Collaborative Evidence & Memory Contract with role scopes, provenance, authority, temporal validity, unknown/not-checked states, conflict preservation, targeted elicitation, payload authentication, taint and revocation closure. Hypernetwork-generated model variants are not evidence of destroyed-specialist regeneration. See [Pass 54 report](research/automation_pass54_2026-12-28.md).

Pass 54 artifacts:
- research/automation_pass54_2026-12-28.md
- research/claim_evidence_matrix_pass54_addendum.md
- research/contradictions_open_problems_pass54.md
- mathematics/pass54_evidence_flow_and_memory_governance.md
- experiments/pass54_collaborative_memory_and_latent_bench.md
- falsification/pass54_latent_and_memory_claims.md
- sources/pass54_source_ledger.md
- literature_map/pass54_latent_memory_and_information_asymmetry.md
