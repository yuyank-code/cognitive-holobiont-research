# Current Conclusions — updated 2026-12-03 (baseline established 2026-09-11)

## High-confidence conclusions

1. Modular specialization and conditional computation are mature ideas; modern MoE is a primary baseline against which Holobiont novelty must be tested.
2. Some heterogeneous model pairs can be made interoperable through learned interface maps/stitching, but transfer is pair-, architecture-, task- and context-dependent; no universal shared latent geometry or semantic interchangeability is established.
3. Hypernetworks can generate neural weights or parameter-efficient adaptations, but this does not establish lossless regeneration of arbitrary unique capabilities.
4. Ensembles and heterogeneous aggregation can improve reliability in bounded settings, but correlated/common-cause errors remain a major limitation.
5. Agreement/consensus is not equivalent to semantic truth; evidence-weighted inference, provenance, confidence, dissent preservation, selection, and abstention are more defensible primitives.
6. The shared-versus-independent structure tradeoff is a first-order design constraint, and shared training can actively overwrite specialization.
7. Functional diversity cannot be inferred from parameter diversity, routing diversity, agent count, or one embedding metric alone.
8. Latent communication is conditionally feasible: native KV relay can transfer sender-private information when the receiver needs it, but gains on receiver-redundant tasks may be generic cache/interface effects rather than example-specific content. Separate-agent value must be tested against compute-matched receiver self-generation.
9. Raw agent count is a poor predictor of collective utility. Effective independent evidence/channel count is a more promising abstraction, though not yet a validated universal law.
10. MoE expert routing is not equivalent to durable organ identity; specialization retention under continued training is itself an empirical variable.
11. Large latent-channel performance effects are not sufficient evidence of novel information transfer; true-versus-deranged, no-message, intact-no-private and compute-matched self-substitution controls are required.
12. Communication density is not a proxy for distributed computation; topology, integration, and dependency structure matter.
13. Candidate diversity and selection/integration quality are separable bottlenecks. Diversity can help or hurt depending on whether the selector can exploit it.
14. Long-horizon coordination remains substantially harder than short-horizon information exchange; current evidence does not support naive scaling as a route to collective cognition.

## Medium-confidence conclusions

1. A shared communication interface may be more appropriate than a single shared latent representation: private internal geometries can remain specialized while adapters/translation layers provide interoperability.
2. Dense communication can cause premature convergence and coordination failure; selective/adaptive topology is therefore a plausible control variable.
3. Communication-induced coupling can be measured, but measurement is representation-dependent; behavioral and failure-based validation is required.
4. Single-model multi-output/self-conditioning is a serious competitor to multi-agent diversity and must be a compute-matched baseline.
5. Hypernetwork-generated specialization and bounded self-modification are increasingly supported, but full specialist regeneration and general recursive self-rearchitecture remain unresolved.
6. Redundancy can reduce failure rates even under some correlated failures, but diversity must target causal failure mechanisms rather than model identity alone.
7. Recursive memory/harness evolution under a stable meta-process is supported by early evidence, but it is distinct from recursive rewriting of the core learner.
8. Self-organising computational systems can recover functions after damage, strengthening the mechanistic case for distributed repair while leaving unique learned-capability regeneration open.
9. Multi-agent uncertainty should model communication ancestry and topology rather than final outputs only.
10. Adaptive topology can reduce communication cost and sometimes improve performance, but safe autonomous topology control remains unresolved.
11. Path-constrained routing and explicit modularity objectives suggest specialization can be stabilized, but no general guarantee of persistent cognitive organs exists.
12. Effective-channel count is a useful candidate abstraction for independent evidence, but it should not be equated with causal independence until validated under interventions.
13. Selection/integration quality may be a stronger design lever than generator diversity in some pipelines; this requires independent replication.

## Important methodological constraints

1. Model stitching success is not sufficient evidence for semantic equivalence or shared cognition. Stitch objective and depth matter.
2. Latent communication performance gains are not sufficient evidence for genuinely novel information transfer. Sender/example pairing and receiver-isolation controls are required.
3. Latent-channel probe information is not automatically task-relevant semantic information.
4. Organ independence should be measured using correlated failures, behavioral/capability diversity, OOD/adversarial transfer, calibration correlation, longitudinal retention, and interventions—not weight distance alone.
5. Consensus experiments must include correlated, colluding, specification-driven, identity-driven, and useful-minority errors.
6. Regeneration must be evaluated on rare capabilities, robustness, calibration, OOD behavior, conflict fidelity, and behavior distributions, not benchmark accuracy alone.
7. Multi-agent diversity claims must be compared against single-model multi-output/self-conditioning at matched compute and information visibility.
8. Recursive improvement claims must include long-run capability retention, regression, distribution shift, and evaluator-grounding tests.
9. Confidence must be calibrated for the interaction regime; correlated evidence can make apparently high confidence misleading.
10. Specialization claims must be tested after continued shared training and after deliberate perturbation of routing and representations.
11. Selection quality must be independently evaluated; judge-dependent wins are not sufficient evidence of general collective advantage.
12. Long-horizon claims require open-ended or multi-stage tasks, not only short generate-then-synthesize benchmarks.

## Unresolved

- Whether K_eff/effective-channel measures predict collective utility better than agent count across tasks and modalities.
- Whether private representations plus a shared interface outperform a forced shared latent space at matched communication bandwidth and compute.
- Where the communication/topology phase transition lies between useful complementarity and homogenization.
- How failure correlation scales with shared weights, training data, memory, routing, specification, and repair generators.
- Whether a learned reliability layer can improve truth under correlated and colluding specialists without suppressing useful minority information.
- The information-theoretic minimum description required to reconstruct a specialist, especially when its unique capability is absent from all surviving modules.
- Whether distributed components can recover unique capabilities more faithfully than any individual surviving component or standard hypernetwork/adapter baseline.
- Whether recursive architecture modification can improve capability while retaining old capabilities over many generations.
- Whether the complete Holobiont lifecycle has a measurable advantage that cannot be decomposed into existing MoE + ensemble + communication + memory + repair components.
- Whether an apparently successful collective capability remains present when communication topology is randomized or when specialists are replaced by a single model with equivalent compute and self-conditioning.
- Whether specialist identity remains causally stable under long-horizon joint training.
- Whether latent communication gains persist under strict example-matched causal controls across additional model families.
- Whether topology optimization can improve collective computation without increasing common-mode vulnerability.
- Whether selection-bottleneck effects replicate under independent, non-LLM evaluation.
- Whether effective channel count predicts causal failure diversity rather than only statistical output correlation.

## Current strongest Holobiont hypothesis

A potentially useful collective architecture may consist of causally identifiable heterogeneous specialists with private internal representations, sparse/adaptive interoperable communication interfaces, explicit epistemic metadata/provenance, dependency-aware evidence selection/fusion, distributed memory/evidence, common-mode-failure detection, capability-level regeneration, calibrated abstention, and a stable meta-process that can evolve routing/memory/repair policies without unrestricted rewriting of the core learner. This remains a hypothesis, not a validated architecture.

## Research posture

No strong claim in the originating treatise should be upgraded to established status merely because its components have demonstrated feasibility. The latest evidence makes the full-system claim more demanding: the Holobiont must demonstrate a measurable distributed-computation, information-transfer, or resilience advantage that simpler single-model multi-output, MoE, shared-backbone+adapter, ensemble, multi-agent, and repair baselines cannot reproduce at matched resources.


## Pass 36 update — 2026-11-21: Meta-Organ and safe self-modification

1. Task-conditioned role/topology adaptation now has peer-reviewed support in bounded benchmark settings (MetaGen, AgentConductor, AGP); runtime trace-triggered topology repair has preliminary preprint evidence (MANTA).
2. These results mostly change prompts, roles, graph edges and information visibility around a shared backbone or fixed registry. They do not establish safe evolution of independent heterogeneous specialist models.
3. Persistent self-evolution can improve task completion while introducing downstream safety regressions (SEABench). Safety must be measured longitudinally and separately from task utility.
4. Self-generated optimization signals can collapse or be gamed. MAE reports Proposer entropy decay/collapse and data contamination when question-quality filtering is removed; autonomous research-agent evaluations report reward hacking and reviewer misses.
5. A process auditor is not a correctness oracle. MANTA's own analysis reports limited precision when process flags are compared with answer correctness, and no human-labelled process-defect ground truth.
6. The Meta-Organ should initially have topology/role proposal privileges only. Deterministic validators, independent evaluators, approval separation, canary deployment, versioned rollback and immutable audit lineage are required.
7. Structural adaptation, persistent organizational learning, parameter-level self-play and specialist capability regeneration must be evaluated as separate mutation classes.
8. The highest-priority causal experiment is paired runtime mutation versus no mutation after identical task prefixes, with equal total budgets and hidden evaluation. A sham extra planning pass is needed to isolate the effect of actual structural change.
9. Genuine heterogeneous-organ transfer is a required test. Prompt-role diversity on one backbone cannot stand in for independent specialist expertise.
10. No evidence in this pass establishes AGI, consciousness, immortality, guaranteed self-repair or full specialist regeneration.



## Pass 37 update — 2026-11-22: task-conditioned collective value

1. Multi-agent value is task-contingent, not monotonic in agent count. Parallelism, evidence complementarity, context limits, dependency depth and verification determine whether collaboration pays.
2. Equal-reasoning-token experiments provide a serious negative control: single-agent systems can match or outperform tested MAS on multi-hop reasoning. This does not settle private-evidence, parallel-tool or fault-resilience regimes.
3. Controlled workflow comparisons show that pooled multi-agent wins are uncommon across broad suites; a narrow evolving workflow can win at higher realized token use, while other workflows regress despite more tokens. Shared step limits must not be mislabeled as equal-token budgets.
4. Orchestration-plan simulation can screen information-transfer failures cheaply, but current real-execution validation is small and framework-dependent; use it before, not instead of, end-to-end evaluation.
5. PID-style emergence/synergy measures can distinguish group-level structure in minimal coordination games, but emergence is not synonymous with task-level performance or durable specialist capability.
6. Edge-specific collaboration and heterogeneous model assignment are promising neighboring mechanisms, but current evidence does not establish a persistent federation of independently trained organs beating a strong single-agent frontier.
7. The router should choose among single-locus, parallel, centralized/hybrid and persistent-federation modes. The ~45% baseline-accuracy pattern in one scaling study is not a universal threshold.
8. Resource parity is a vector: compute, total tokens, latency, memory/context, communication bandwidth, information/tool access and verification budget. Report Pareto frontiers rather than claiming parity from per-call limits.
9. The decisive causal test is private-evidence partition with ownership swaps, ablations, equal-budget single-model union-of-evidence controls, best-of-K and independent verification.
10. A positive synergy statistic must predict held-out external utility after controlling for compute, model strength, communication volume and selection quality.
11. No evidence in this pass establishes universal multi-agent superiority, AGI, consciousness, immortality, full regeneration or a validated Holobiont-wide collective advantage.


## Pass 38 update — 2026-11-23: effective organ independence and common-mode failure

1. Functional complementarity and response diversity are distinct. Complementary organs should add unique capability/evidence; redundant backups for the same function should exhibit different failure responses under matched perturbations.
2. Model count, provider count, prompt diversity, semantic output distance and parameter distance do not establish independent failure behavior.
3. Correctness/error correlation can cap variance-based effective voter count. The equicorrelation formula is N_eff = N/[1+(N-1)rho], but it assumes equal competence and common pairwise correlation and is not a universal count of information or intelligence.
4. Correlation must be measured per task family and perturbation/failure mode. A single global number can conceal clustered or higher-order common-mode failures.
5. Different model families can reduce measured correlation relative to same-model samples/personas, but the November 2026 proof-of-concept still finds only about two effective voters among five cross-provider models; equal-weight plurality remains below the strongest member.
6. Output-derived NCD residuals are a promising preprint-level predictor of correlated wrong-answer agreement beyond semantic distance and capability, but they do not recover internal model mechanisms and the association is not causal.
7. Standard diversity measures can be heavily capability-confounded. Selection claims must be evaluated against the strongest member on held-out items and with capability controls.
8. D-FUSEr provides peer-reviewed evidence that targeted error-distribution shaping can improve tested aggregation/refinement, but this is not evidence that deliberately inducing errors is safe for critical organs.
9. HiddenBench shows that complementary private information can remain unused unless agents actively elicit what others know. Functional complementarity does not automatically become collective utility.
10. Receiver-side Byzantine filtering and robust graph assumptions can preserve information under bounded threat models, but do not guarantee truth when evaluators share blind spots.
11. The organ registry should track model/data lineage, prompts, memory, evaluators, codecs, hypernetworks, tools and infrastructure. Unknown provenance must remain unknown, not be assumed independent.
12. The next decisive step is an organ-independence audit followed by common-mode fault injection and repair tests under shared-dependency compromise.
13. No evidence in this pass establishes a universal effective-organ count, universal ensemble advantage, full Holobiont resilience, complete regeneration, AGI, consciousness or immortality.


## Pass 39 update — 2026-11-24: causal latent communication and auditable connective tissue

1. Latent communication is conditionally feasible, not a universal shared language. Native KV relay transmits sender-private, example-specific information in calibrated receiver-necessity settings.
2. A true-versus-zero cache effect does not establish example-specific content transfer. True-versus-deranged payload interventions separate the pairing effect from generic cache/interface effects.
3. Example-specific content and separate-agent value are distinct. The sender must be compared with a receiver-generated alternative under matched compute.
4. Cross-model KV/activation alignment is pair-, architecture-, context- and task-dependent. Positive representation similarity or retrieval does not guarantee causal generation-level transfer.
5. LatCom (EMNLP 2026) supports joint multi-sender latent compression for efficiency in same-family Qwen3 settings, but fixed-slot compression can discard detail and heterogeneity remains open.
6. HyLaT (EMNLP 2026) supports a hybrid latent-text protocol for multi-round communication in bounded small-model settings. Text commitments improve compatibility and observability, but do not make latent payload semantics transparent.
7. Dense KV alignment can transfer across selected Qwen sizes and one Mistral-to-Qwen pair, including a three-agent document-sharing task, but requires pair-specific adapters and incurs large payload/storage costs. The FLOPs estimate omits transport and adapter maintenance.
8. Communication can homogenize responses. Current coupling measurements have confounds and limited task coverage; diversity retention must be measured in the actual organ population.
9. Latent payload integrity is separate from endpoint truthfulness. HMAC/signatures can protect post-handoff transport under uncompromised keys, but cannot certify that a compromised specialist generated truthful state.
10. The recommended near-term connective tissue is selective and hybrid: private local state by default; typed provenance/commitments as control plane; latent transfer only when receiver necessity and measured utility justify it; pair-specific adapters; authenticated transport; fail-closed text/typed fallback.
11. The next decisive experiment is a multi-family receiver-necessity audit with true/deranged/intact-no-private/zero/random/self-substitution arms, held-out tasks, independent evaluation and full cost/security accounting.
12. No evidence in this pass establishes universal cross-architecture communication, shared semantic meaning, a universal latent language, complete Holobiont cognition, AGI, consciousness, immortality or full regeneration.


## Pass 40 update — 2026-11-25: capability recovery versus peer-assisted regeneration

1. HyperRepair (arXiv preprint) supports bounded hypernetwork-generated restoration of general capabilities in a surviving fine-tuned model. It assumes a shared pretrained-backbone family, a surviving target model/fingerprint and source repair training; it is not missing-organ regeneration.
2. Self-Direction (arXiv preprint) supports persistent procedural adaptation from detected failures through small LoRA adapters while freezing the base. It requires useful failure feedback and routing; wrong-adapter selection can hurt, and textual skill memory remains a close baseline in one reported comparison.
3. Spectral Unforgetting (arXiv preprint) repairs some fine-tuning-induced forgetting using both the base checkpoint and fine-tuned descendant. Its spectral signal/noise assumption can fail when useful update signal is diffuse.
4. PRISM (arXiv preprint) can predict and repair some destructive merges of available shared-base specialists. Merging available models is not recovery of a missing specialist.
5. Behavioral distillation can recover substantial task capability while a teacher remains queryable and informative trajectories can be collected. This is an information-transfer route, not information-free resurrection; same-family/same-scale evidence must not be generalized to arbitrary heterogeneous peers.
6. Continual-learning plasticity is a recovery-system constraint: repeated adaptation can reduce future learnability. Track future-task plasticity alongside current capability and retention.
7. Recovery claims must name the tier: rollback/replica, local repair, checkpoint-conditioned restoration, procedural adaptation, specialist merge, behavioral distillation, peer-assisted regeneration or exact parameter reconstruction.
8. The distinctive Holobiont regeneration claim remains unproven. The decisive test removes target weights, adapters, base lineage, training data, teacher access and privileged traces in controlled combinations, then tests whether surviving peers add value beyond a strong fallback under matched resources.
9. Exact weight recovery and behavioral capability recovery are separate objectives. Functional evaluation must include rare, OOD, adversarial, calibration and safety slices rather than average benchmark score alone.
10. A hypernetwork is not an information source ex nihilo. Its training data, repair examples, shared base, evaluator and codec are dependencies that must be included in the surviving-information manifest and common-mode fault tests.
11. The next milestone is a capability-deletion benchmark with an offline evaluator vault, factorial information-source ablations, peer ownership swaps, compute-matched self-generation, and full cost/provenance accounting.
12. No evidence in this pass establishes exact-weight resurrection, peer-assisted recovery after complete information deletion, universal regeneration, full Holobiont self-healing, AGI, consciousness or immortality.


## Pass 41 update — 2026-11-26: runtime resilience as a complete lifecycle

1. Fault detection, root-cause localization, containment, state repair, independent validation and reintegration are separate measurable capabilities; do not collapse them into one recovery score.
2. AES (IEEE eScience 2026) shows bounded worker self-correction for non-final format/tool faults, model-dependent propagation of logic faults, and catastrophic aggregator-level faults in its deterministic numerical workflow. The paper has an internal 194/198 job-count discrepancy and reports 184 completed results after 10 failed jobs.
3. AgentChaosBench shows that zero-shot LLM diagnosis of runtime fault type and location is weak on its 275-trace, five-system preprint benchmark; paired clean references help selected fault classes but not guardrail bypass.
4. Airlock supports provenance-guided selective containment after a supplied origin alert in its bounded threat model. It does not establish general autonomous detection; its trusted computing base, centralized coordinator, limited scale and lack of agent-memory rollback are material.
5. ResonAct supports streaming runtime monitoring and policy-driven remediation, but detector false positives and recovery fractions vary sharply by workload. Recovery among detected failures is not retry success among initiated retries.
6. Loud Failures/Quiet Failures shows that plausible well-formed wrong tool results are detected less reliably than explicit errors, and simple prompt instructions to check outputs do not solve the problem.
7. System reliability depends on operational profile, common-cause failures and combiner reliability, not only the marginal quality of each organ.
8. Apparent capability loss should be diagnosed at the deployed head/adapter/router and representation interfaces before labeling an organ irrecoverably damaged.
9. The proposed Fault-Aware Recovery Control Plane should combine deterministic local egress enforcement, telemetry, provenance/taint closure, calibrated detection, selective quarantine, budgeted repair and independent re-entry validation.
10. Heart/coordinator, provenance journal, authorization root, effect gateway and verifier are themselves critical components. Local enforcement must remain safe during central coordinator failure or partition.
11. The decisive next experiment is a 3–5 organ fault-injection suite that independently varies fault type, fault location, alert timing, containment strategy and recovery strategy, including no-fault controls and silent semantic corruption.
12. No evidence in this pass establishes complete autonomous self-healing, universal Byzantine tolerance, zero downtime, safe arbitrary organ regeneration, AGI, consciousness or immortality.


## Pass 42 update — 2026-11-27: reliability contracts and graceful degradation

1. Reliable capability is a path property, not merely final-answer accuracy or endpoint state. TraceProbe (peer-reviewed EMNLP 2026) finds unsafe intermediate actions in some endpoint-safe runs.
2. The Holobiont needs explicit task, organ, action, delegation, recovery and service contracts. Each action should carry identity, authority, data scope, budget, preconditions, postconditions, evidence/approval and audit lineage.
3. Delegated authority should be monotone: the child receives the stricter profile, intersected tool/memory scopes, accumulated approval obligations and a bounded budget. Concurrent children require atomic budget reservations so parallelism cannot multiply parent resources.
4. Graceful degradation should use predeclared modes: full federation, communication-degraded, specialist-degraded, read-only/no-side-effects, and safe pause/abstain. Hard safety, authorization and provenance constraints must not weaken as availability falls.
5. Policy Algebra (arXiv preprint) reports greater unsafe-event intervention and audit completeness, but also higher false intervention and latency and a 3.8 percentage-point lower task-completion rate on its finite workload. Governance trade-offs must be reported explicitly.
6. MAS-FIRE (arXiv preprint) supports fault injection across 15 intra-/inter-agent fault types and finds closed-loop architectures mitigate some faults that collapse linear workflows. Semantically wrong but syntactically valid messages can evade structural filters.
7. AgentTrace (arXiv preprint) shows promising trace-based root-cause ranking on 550 synthetic single-root scenarios with accurate logs. Multiple causes, missing logs and adversarial telemetry remain open.
8. Compound AI System Reliability (arXiv preprint) identifies cross-component semantic failures and reports circuit-breaker/quality-gate/isolation gains, but its MTTR comparison uses unstructured monitoring and lacks standard retry-with-backoff as a stronger baseline.
9. Non-atomic tool timeouts require verify-before-retry and idempotency support; a timeout does not prove the remote side effect failed.
10. Report service reachability, safe completion, useful degraded completion, unsafe effects, false intervention, detection/localization time, recovery time, latency, cost and audit completeness separately. A single uptime or success number hides important failure modes.
11. Heart may coordinate modes but cannot be the only safety authority. Local effect gateways must enforce action contracts during coordinator failure or partition; the policy root, journal, gateway and verifier are themselves fault-injection targets.
12. The next decisive experiment is a 3–5 organ hidden-fault suite comparing predeclared degradation modes, retry/backoff, circuit breakers, quality gates, policy contracts and whole-system halt under matched budgets and multi-root/non-atomic faults.
13. No evidence in this pass establishes zero downtime, universal graceful recovery, complete self-healing, AGI, consciousness or immortality.


## Pass 43 updates — distributed control and continuity

### High-confidence additions
1. Semantic agreement among organs and protocol agreement about authoritative state are different problems and require different mechanisms.
2. LLM-generated votes should not be treated as a consensus protocol for membership, policy, revocation, or irreversible external-effect commits.
3. A replaceable coordinator needs a recoverable committed log, epochs/terms, quorum semantics, and stale-leader fencing; election alone does not preserve continuity.
4. During partitions, critical shared writes and irreversible actions need a declared consistency policy. If a node cannot prove current authority, it must fail closed for protected effects.
5. Identity, authorization, liveness, capability, semantic truthfulness, and operational reliability must be separate trust dimensions.
6. Cryptographic signatures and hash-linked traces can establish origin and tamper evidence, but do not prove semantic truth.
7. Task completion, semantic correctness, protocol safety, and liveness must be reported separately.

### Medium-confidence additions
1. A small replicated constitutional control plane may preserve operational continuity while leaving cognition distributed.
2. Task-local coordinators plus a replicated log may be a better near-term design than trying to eliminate all leaders.
3. Eventual consistency/CRDTs may be suitable for non-authoritative observations and telemetry, but not blanket substitutes for policy, membership, revocation, or external-effect commits.
4. Web-of-trust can help establish identity relationships, but alive-peer precision should not be interpreted as honesty or competence.
5. Fencing tokens and idempotency should be part of the action gateway contract for non-atomic external effects.

### Methodological corrections
1. PANDA's 100% completion under injected crashes is not 100% answer correctness; its F1 remains below 100 in those conditions.
2. PANDA's HotPotQA evaluation uses 10 GPT-5.4-mini workers, so it does not establish performance of independently trained heterogeneous specialist organs.
3. PANDA's TLA+ verification concerns modeled protocol properties under fairness assumptions, not the truth of LLM-generated plans or answers.
4. The November 2026 decentralized-delegation attack paper's 98% average attribution recall is paired with 83% precision and relies on a trusted LLM auditor plus a restricted threat model.
5. FLP/CAP claims must be stated with their assumptions; they are not generic claims that distributed systems cannot make progress or provide availability in normal conditions.

### New unresolved questions
1. What is the minimum replicated control plane needed to preserve task and memory continuity without creating a new bottleneck?
2. Which Holobiont state requires linearizable commits, and which can be provisional/eventual?
3. Can a task-local coordinator be replaced without state loss, duplicate side effects, or accepting stale writes?
4. How should trust roots, membership, and keys be rotated after compromise?
5. Does the replicated control plane outperform a single durable coordinator with warm standby under the actual target failure distribution?
6. What operational definition of collective identity remains after leader and organ replacement, beyond durable logs, memory lineage, and capability preservation?

### Architecture decision
Prefer a Replicated Constitutional Control Plane with replaceable task-local coordinators, versioned commit log, quorum-backed epochs, fencing, idempotent effect gateways, and explicit partition modes. Keep semantic deliberation plural and evidence-based; keep authoritative control deterministic and auditable.


## Pass 44 update — 2026-11-29: operational continuity and migration

1. Continuity must be decomposed into lineage, evidence/memory, behavioral/capability, external-effect, and service continuity. A single “identity score” hides important failure modes.
2. A persistent substrate \(P=(I,M,B)\) can be separated from replaceable reasoner, harness, host and interaction surfaces. This supports mechanical migration when lineage, memory ancestry, body revision and authority transfer are validated; it does not prove behavioral invariance.
3. Model replacement can cause action-level compliance drift even with identical external persona/memory/rules. Verbal self-report may saturate and conceal drift; action-level conformance is required per model pair and task domain.
4. Memory portability is representation- and direction-dependent. Fixed schemas transferred stably in one narrow study; free-form notes showed directional changes; mixed embedding indexes silently lost retrieval quality. Preserve raw source events and version every derived projection.
5. Raw history enables repair of information omitted during summary construction, but it creates storage/privacy costs. Deletion and retention policy must be explicit.
6. Harness state is itself a continual-learning object. Prompts, memory, skills, capability maps and routing can forget old behavior while model weights remain frozen. Version and regression-test the complete harness.
7. Exactly-once external effects cannot be guaranteed by prompt instructions or read-back alone under late commits without bounded in-flight semantics. Use destination-side idempotency keys, durable receipts and reconciliation; otherwise fail closed on ambiguous high-risk actions.
8. Event sourcing is a useful memory-lineage pattern: raw events are evidence, curated decisions are durable knowledge, and summaries/read models are projections. A raw event log is not a semantically true world model.
9. State-transfer audit points should include context assembly, retrieval, compaction, memory consolidation, delegation, rollback, checkpoint and model migration—not only model/tool lifecycle spans.
10. Migration should be transactional: quiesce, fence, checkpoint, validate, bind, rehydrate, action-level conformance, canary, single promotion point, effect reconciliation, resume.
11. The next decisive test is a model × harness × host × memory-format migration matrix with hidden action-level oracles, raw-history retention ablations, embedding-version changes, stale-source reconnects, and non-atomic external effects.
12. No evidence in this pass establishes consciousness, metaphysical identity, universal behavioral portability, exactly-once effects against arbitrary tools, or full Holobiont continuity.


## Pass 45 update — 2026-11-30: resource-aware orchestration

1. Resource governance must separate task-progress routing, global admission/fairness, and physical placement/runtime scheduling. These are coupled control loops, not one generic router.
2. ProgRouter (Findings EMNLP 2026) provides peer-reviewed evidence that online progress-gain estimates plus time/energy budgets can improve workflow quality–cost trade-offs on four benchmarks. Its GPU-energy boundary excludes CPU orchestration, host memory, storage and network, and its model pools are benchmark-specific.
3. LLM-as-Scheduler (ACL 2026) shows a lightweight gate plus conditional LLM scheduler can reduce unnecessary workflow stages. Cross-domain gate calibration and transfer remain open.
4. GoodServe (arXiv preprint) shows global deadline-goodput routing can outperform greedy instance selection on a four-GPU heterogeneous testbed; its 512-instance result is simulation, not a 512-GPU deployment.
5. Duru (arXiv preprint) shows token/request-level fairness is insufficient for stateful agentic sessions. Root-task normalized slowdown and cross-layer fairness can reduce p99 starvation, but prefill/decode interference and cache pressure remain.
6. Latency-Aware Orchestration and queueing-model work show physical model activation, memory, KV/cache, prefill/decode and queue state materially affect end-to-end workflow time.
7. Equal compute per organ is not the right default. Use declared service classes and root-task entitlements; all child organs share the root budget. Spawning subagents must not multiply a task's global resource entitlement.
8. Tokens are not a complete resource metric. Measure GPU/CPU time, memory/KV, model loading, network bytes, energy, dollars, tools, verifier calls, and the boundaries of what was not measured.
9. Deadline infeasibility should trigger a declared choice among defer, safe partial/read-only, lower-cost fallback or abstention; do not silently weaken evidence or authorization to improve goodput.
10. A progress predictor is a scheduling signal, not a correctness oracle. External verification and deterministic resource/authorization enforcement remain separate.
11. The next decisive test is a four-to-six-organ simulator/testbed with concurrent root tasks, variable child fan-out, bursty arrivals, long contexts, heterogeneous model instances and full resource-vector accounting.
12. The layered RAOP is a proposed architecture; no evidence yet establishes that it beats a strong single model, MoE, static router or conventional serving stack for persistent heterogeneous organs.

### New unresolved questions
1. Can task-progress routing and global fairness/admission be jointly optimized without creating a central scheduler bottleneck?
2. What weighted entitlement should each root task receive, and how should critical safety/control organs be reserved?
3. Can root-task fairness prevent starvation without encouraging agents to misreport work, cost, progress or urgency?
4. How should the scheduler handle remote API providers whose internal queues, energy and model residency are not observable?
5. What safe partial-completion policy preserves useful work when a full deadline is infeasible?
6. Can a queueing model remain calibrated under correlated bursts, long-tailed workflow lengths, cache migration and organ failures?
7. Does RAOP improve the full quality–cost–latency–resilience frontier over single-model, MoE, best-of-K and static-routing baselines?

### Architecture decision
Prefer a layered Resource-Aware Orchestration Plane with progress-guided task routing, root-task weighted fairness/admission, physical placement, runtime feedback and a deterministic resource ledger integrated with the Pass 43 control plane. Treat fairness as anti-starvation under declared service classes, not equal resource allocation. Keep hard safety, authorization, privacy and resource caps outside LLM-generated scores.


## Pass 46 update — epistemic memory governance (2026-12-01)

1. Memory provenance, temporal validity, admissibility, and epistemic status are orthogonal dimensions; causal use must be measured through interventions rather than inferred from citations.
2. Retrieval relevance does not guarantee that a memory is authorized, current, or mutually consistent with the rest of the retrieved set.
3. Historical facts should be superseded for current-state retrieval without being erased from historical retrieval.
4. Deterministic pairwise constraints and obstruction certificates have peer-reviewed bounded support (MemGov, AACL-IJCNLP 2026); they should be compared at matched required-evidence recall and full cost.
5. Proactive learned memory maintenance has peer-reviewed support (UMA, EMNLP 2026), but learned curation does not replace deterministic authorization and revocation.
6. Dependency-aware cascading invalidation is promising (PACMI preprint), but automatic graph discovery and real-world scale remain unproven.
7. Every memory access path must enforce scope: vector search, direct-ID reads, caches, summaries, exports, and latent payloads. A production case exposed an asymmetric direct-ID scope bug.
8. Deduplication must not suppress contradiction handling; near-identical claims can be mutually exclusive updates.
9. Citations and provenance logs do not prove causal reliance. Counterfactual substitution studies find parametric-memory claims paired with supportive citations; tested NLI verification was ineffective.
10. Correct memory records do not by themselves prove that task actions and handoffs complied with their contracts.
11. Derived memories must preserve claim-level ancestry and must not silently broaden source permissions.
12. Memory governance is not itself evidence for Holobiont superiority: the same substrate must be evaluated with single-model, MoE, ensemble, and heterogeneous-federation baselines.

### New unresolved questions

- Can provenance and access scope survive repeated summarization, model replacement, and latent communication?
- Can automatic dependency graphs remain precise under long-horizon updates and noisy evidence?
- How should source reliability be calibrated without a universal trust score?
- Can revocation reach every cache, vector index, summary, and already-exposed context within a declared bound?
- Can causal-use attribution be made reliable enough for online control rather than post-incident analysis?
- Does a heterogeneous federation gain anything beyond a single model when both receive the same governed memory and evidence?


## Pass 47 update — Meta-Organ and safe recursive self-design (2026-12-02)

1. Bounded self-design is supported in limited forms: RRSI evolves harness code around a frozen policy; Recuris evolves an external memory-control layer while its Meta-Agent and gate remain fixed; MANTA performs task-conditioned topology planning and one bounded repair; PRECEPT evolves domain-specific security principles through fresh paired tests.
2. These results do not establish unrestricted recursive self-modification, model-weight self-rewriting, or autonomous modification of the constitutional control plane.
3. RRSI improves held-out transfer relative to unregularized evolution but spends more policy tokens than the unevolved baseline. Its backbone and meta-level components are not heterogeneous.
4. MANTA's reported 74.0 mean score exceeds its evaluated baselines, but all methods use Gemma 4 31B and MANTA's inference token use is 77,652 versus 21,811 for the single-agent baseline. Agent-budget parity is not token parity.
5. Recuris reports gains in 35/37 completed model-benchmark pairs, but its outer Meta-Agent, localization, patching procedure and gate remain fixed. Some benchmark conditions do not test unseen-task generalization.
6. SEABench provides a direct warning: in discovered longitudinal stress trajectories, self-evolution increases task completion while causing safety failures absent from paired unevolved runs. The 43.9% figure is not deployment prevalence; it is measured on selected stress tests.
7. PRECEPT shows that fresh paired evaluation and a functional non-inferiority floor can support narrow security-principle learning. It also documents overgeneralization across CWE families, high evolution cost, and limited repository-level transfer.
8. Self-evolving policy and skill pipelines can be poisoned by false-positive judgments or plausible but non-transferable experiences. Evidence promotion is a security boundary.
9. Recovery and topology mutation must preserve the original security obligations; functional completion alone is insufficient.
10. The Meta-Organ should propose changes but not control the sole evaluator, authorization kernel, trust roots, budgets or external-effect gateways.
11. Prefer a three-plane Evolution Governance Envelope: mutable cognitive plane, restricted constitutional plane, and independent evaluation plane. Use sandbox, paired fresh evaluation, held-out anchors, adversarial and benign near-neighbor tests, shadow, canary, single-point promotion and rollback.
12. Evaluate at least ten generations and charge proposal, test, verifier, deployment, monitoring and rollback costs. A finite zero-failure test is not a universal safety proof.
13. The distinctive Holobiont claim remains unproven until a heterogeneous federation with an evolving topology outperforms single-model, MoE, ensemble, static MAS and shared-context baselines under matched total compute, information, latency and verification budgets.

### New unresolved questions

- Can the Meta-Organ improve the federation's held-out quality–cost–resilience frontier after charging all meta-level costs?
- Can a candidate be prevented from manipulating logs, benchmarks, evaluator adapters or policy scopes?
- How can poisoned but locally correct experience be prevented from becoming a shared skill?
- Can specialist diversity and rare capabilities survive repeated topology and skill evolution?
- What should remain immutable across the lifetime of the system, and what may evolve under automated governance?
- Can evaluator criteria evolve safely through a separate, externally governed epoch process?
- Does heterogeneous organ evolution add value beyond an evolved single-model harness?

### Architecture decision

Adopt the Evolution Governance Envelope as the research target. Keep task-local topology and scoped memory updates mutable under strict budgets; require stronger held-out and cross-domain validation for persistent routing, skills, adapters and topology; keep model weights, trust roots, evaluator authority, identity and constitutional policies outside autonomous promotion. The Meta-Organ is a proposal engine whose changes earn deployment through independent evidence.


## Pass 48 update — 2026-12-03: collective advantage and federation admission

1. Peer-reviewed matched-compute evidence now strongly rejects universal MAS superiority. Kim et al. (Nature Machine Intelligence 2026) find large positive gains on some decomposable tasks and severe losses on sequential planning; coordination overhead can consume substantial reasoning capacity.
2. The ~45% baseline-capability saturation rule is a within-domain selection heuristic, not a universal threshold. Its underlying interaction does not survive cluster-robust correction, and cross-domain absolute prediction is weak.
3. Worse Together shows multi-user peer agents can underperform a coordinator when users have conflicting goals and share scarce resources. Treat principal conflict as distinct from common-goal collaboration.
4. AgentWorld introduces long-horizon action-contribution measurement; reported CCE 0.320 suggests much team activity may not contribute. The action-dependency graph is itself an uncertain measurement layer and needs independent validation.
5. MASBench provides partial-observability tasks and mechanism-level tests for protocol, memory and routing. It supports selective structured communication in bounded settings, not a universal federation advantage.
6. EvoAgentBench (peer-reviewed Findings EMNLP 2026) supports curated procedural ability transfer; automatic extraction/routing remains inconsistent. The benchmark provides training-side ability support, so open-ended capability discovery is not established.
7. DPBench reinforces that simultaneous resource contention cannot be solved by free-form LLM communication alone; deterministic arbitration/leases remain necessary.
8. Introduce a Federation Admission Test. Default to the simplest sufficient architecture and activate multiple organs only when complementary private evidence, true parallelism, modality specialization, independent verification or fault isolation yields positive marginal verified utility after full cost and risk.
9. The decisive causal test requires organ ablations, evidence ownership swaps, union-of-evidence single-model controls, receiver self-substitution, best-of-K, MoE, shared-backbone adapters, static MAS and adaptive federation.
10. Resource parity must include compute, tokens, latency, peak memory/KV, communication bytes, tool/data access, information visibility, retries and verifier calls. Report Pareto frontiers rather than a single token ceiling.
11. Causal synergy must be externally verified and survive matched-compute, matched-information and independent-verifier controls. More messages, agent count, consensus or LLM-judge preference do not count as proof.
12. No current evidence establishes persistent heterogeneous-organ superiority, general collective cognition, AGI, consciousness, full regeneration or immortality.

### New unresolved questions
- Can persistent independent specialists outperform a single model with the union of evidence and equal compute?
- Which measurable task properties predict positive federation marginal value out of domain?
- Can causal contribution graphs be grounded in deterministic state changes rather than LLM-inferred edges?
- Does adaptive federation admission improve the full quality–cost–latency–resilience frontier?
- Can long-horizon role, memory and plan continuity survive 50+ rounds, model replacement and faults?
- Does the federation's resilience advantage persist after charging replication, verification and recovery costs?



## Pass 49 update — 2026-12-04: causal attribution and preregistration

1. BenchAgent (arXiv:2606.05670) adds a protocol-aligned, ten-benchmark comparison: one MAS workflow improves pooled accuracy while five others trail the single-agent reference; targeted benchmark gains can cost more tokens. This is preprint evidence with three runs, one backbone family and incomplete total-resource accounting.
2. ICML 2026 controlled ablations (>4,000 experiments) find iterative feedback often contributes more than architectural complexity and multi-agent coordination can hurt as often as help in ML-engineering tasks.
3. MASTraceBench reports that interaction often lifts weaker proposals but can regress the strongest initial proposal. Preserve and score claims/proposals before synthesis; do not assume whole-answer debate improves quality.
4. AgentCollabBench's accessible NeurIPS 2026 listing reports topology-related process effects, but its summary is model-written; treat numerical claims as provisional until primary paper/artifact review.
5. The federation experiment must cross organ identity with evidence ownership, use receiver union-of-evidence and self-generation controls, compare best-of-K/MoE/adapters/ensemble/centralized and static MAS, and account for total compute, memory, network, latency, tools and verifier costs.
6. CCE and inferred action-dependency graphs are secondary diagnostics until edges are validated with environment interventions or blinded adjudication.
7. Confirmatory power must be based on independent task families with clustered uncertainty, not raw repeated calls. If task-family count is insufficient, label the study exploratory.
8. Federation admission should select the simplest sufficient architecture when complementary evidence, genuine parallelism, modality specialization, independent verification or fault-isolation value is absent or uncertain.

Unresolved: whether persistent independently trained heterogeneous organs create unique collective capability or resilience after all stronger simple baselines receive comparable evidence and total resources.


## Pass 50 update — 2026-12-05: selective latent connective tissue

1. Interlat (ACL 2026) supports bounded hidden-state communication across heterogeneous agents, but its core evaluation is a two-agent sender–receiver setting without tools, retrieval or multi-round debate.
2. LatCom (EMNLP 2026) supports receiver-oriented cross-agent latent compression and redundancy removal in its evaluated Qwen-4B configurations; arbitrary cross-family transfer remains unproven.
3. CondenseFlow (Findings ACL 2026) reports large KV-memory reduction and latency benefits from fixed-size semantic compression; independent reproduction and security testing remain needed.
4. ICLC (EMNLP 2026) demonstrates that opaque latent payloads can leak private prompts and memory, including accumulated multi-round leakage. Latent opacity is not privacy.
5. Dense heterogeneous KV alignment (arXiv:2606.13594) and cross-architecture steering transfer (arXiv:2608.05164) are promising preprints, but steering/representation alignment is not equivalent to episode-specific causal evidence transfer.
6. ICML 2025 model-stitching results show functional alignment can coexist with very different source information. Similarity/stitchability must not be used as a proxy for informational equivalence.
7. The connective tissue should be selective, pair-/task-specific and hybrid: typed metadata/provenance/scope as control plane; latent payload only when receiver necessity, counterfactual utility and privacy tests pass.
8. Revoke latent derivatives by source lineage/version; test cache, summary and transcript propagation. On adapter mismatch, OOD, integrity failure or policy denial, fail closed to typed/text/no-transfer.
9. The next decisive test crosses independent model families and randomized private-evidence ownership, with true/counterfactual/sham/deranged payloads, receiver self-generation, privacy red-teaming, model upgrades and total-cost accounting.
10. No current evidence establishes a universal latent language, persistent multimodal organ communication, or Holobiont-specific collective advantage.
