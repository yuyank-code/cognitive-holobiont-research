# Pass 56 — 2026-12-30
## Organizational operating systems, causal state repair, and recoverable self-modification

### Project vision investigated
This pass examines whether the Cognitive Holobiont's Heart/Prefrontal Cortex can coordinate a persistent federation without becoming an irreplaceable bottleneck, and whether its Hippocampus and meta-organ can maintain useful state and safely reverse structural changes. The question is not whether agents can be scheduled, but whether adaptive organization improves task utility, recovery and resilience beyond a well-engineered shared-context/task-queue system.

### New evidence

1. **MAS-OS** (Kang et al., Findings of EMNLP 2026; peer-reviewed). Introduces a collaborative operating-system abstraction with Memory Manager, Agent Scheduler and Context Allocator. It maintains a structured memory pool and interaction summary, chooses the next active agent from evolving memory state, and allocates task-relevant context. Reports a 17.42% average improvement over its evaluated baselines under Llama-3.1-8B across four datasets. This is a strong conventional baseline for the Holobiont's orchestration and memory substrate, not evidence for heterogeneous organ-level intelligence. [ACL Anthology](https://aclanthology.org/2026.findings-emnlp.1716/); [code](https://anonymous.4open.science/r/MAS-OS-AD34).

2. **Causal Decomposition of LLM Agent Failure via Oracle-State Intervention** (Jia et al., REALM 2026 workshop; peer-reviewed workshop paper). Across 420 failed WebArena trajectories using Qwen3.5-27B and GPT-5.2, replacing accumulated context after failure with ground-truth structured state recovers under 10% of failed trajectories; annotators attribute 11.7% of failures to context-caused errors. Yet continuous oracle state throughout execution improves success by 19–38%, and the oracle/self-generated state gap widens as trajectories lengthen. This distinguishes post-hoc context repair from continuously maintained state, and shows that planning/execution failures remain after context restoration. [ACL Anthology](https://aclanthology.org/2026.realm-1.6/).

3. **Agensh** (Zhan et al., September 2026 arXiv preprint; Microsoft Research listing). Proposes a self-organized asynchronous harness without a central orchestrator: workers gather context, claim tasks, share findings, verify and merge progress through shared workspace, messages and context. Reports 19.31% to 28.78% mean final test-pass rate when scaling 1 to 128 agents on five hard ProgramBench tasks; on one pandoc task, 1 to 1,024 agents raises final pass rate 33.89% to 55.06%. These results are promising but narrow, use a particular model/harness/task set, and do not establish fault tolerance, heterogeneous-specialist synergy, matched total cost, or universal scaling. [Microsoft Research](https://www.microsoft.com/en-us/research/publication/agensh-scaling-organizational-intelligence-to-1024-agents/); [arXiv](https://arxiv.org/abs/2609.26781).

4. **EvoUndo: Recoverability-Constrained Self-Evolution for LLM Agent Harnesses** (Sah et al., August 2026 arXiv preprint). Evaluates 600 unseen one-shot harness self-evolution tasks. Of 197 capability-improving mutations, all 197 fail the paper's recoverability verification under its original representation; conventional repair recovers 0/197 natural failures. An extended recovery calculus reaches 191/197 in deterministic oracle analysis; exact state grounding and expressivity each matter. A Qwen replication preserves key effects but not every model-specific interaction. This directly supports treating rollback as a verified capability, not a static inverse patch or prompt instruction. It concerns harness-state recovery, not regeneration of model weights or specialist knowledge. [arXiv](https://arxiv.org/abs/2608.28363).

5. **HyperRepair** (Tang et al., October 2026 arXiv preprint). A hypernetwork generates a repairing side network from activation fingerprints to recover general capabilities forgotten during fine-tuning, across two model families and 12 LoRA adaptation datasets. Reports recovery to 93.4% of base-model general score while retaining 99.5% of fine-tuned domain score in its default split. Crucial limitation: models share a pretrained-backbone lineage; this repairs forgotten capabilities in surviving adapted models. It does not demonstrate regeneration of a deleted heterogeneous specialist after its unique weights, data, teachers and traces are removed. [arXiv](https://arxiv.org/abs/2610.41147).

7. **MAS-BENCH / CAMOC** (Yang et al., Findings of ACL 2026; peer-reviewed). Distributed sorting reveals sharp coordination degradation as agent count rises under broadcast, peer-to-peer and shared key-value interaction; CAMOC improves results with early global metadata exchange, collaboration-aware sharing and single-commit verification. This is a useful counterweight to Agensh: scale can help on decomposable coding work but harm even simple coordination when shared state, conventions and termination are underspecified. [ACL Anthology](https://aclanthology.org/2026.findings-acl.1698/).

6. **Agensh 1.6 release** (Microsoft Agensh repository, 29 December 2026; project release, not peer-reviewed research). The project announces a general-task harness/agent skill usable from Claude Code, Codex and Copilot, broadening the practical relevance beyond the original coding benchmark. This is a release claim and capability expansion, not independent evidence that the 1,024-agent result generalizes to arbitrary tasks. It makes Agensh a concrete reproducibility target for future comparisons. [Repository and dated release notes](https://github.com/microsoft/Agensh).

### Reassessment
- Pass 55's collective evidence protocol remains necessary, but is not sufficient: an organizational runtime must also schedule agents, allocate context, maintain live task state, and manage work ownership.
- MAS-OS makes a structured memory/scheduler/context allocator a strong baseline. The Holobiont should not claim novelty for those functions alone.
- Oracle-state intervention changes the memory hypothesis: repair after a failure is much less effective than maintaining correct state continuously. However, oracle state is privileged; practical systems must approximate it through validated event logs, typed state transitions and independently checked progress.
- Agensh is bounded positive evidence for self-organized scaling on selected coding tasks. MAS-BENCH is negative evidence against assuming scaling is monotonic. Task structure and protocol determine the outcome.
- EvoUndo adds a hard safety requirement to the meta-organ: every mutation needs a state-grounded recovery witness that is tested over counterfactual states before promotion.
- HyperRepair supports conditional hypernetwork repair under shared-backbone assumptions, not peer-assisted regeneration after unique information deletion.

### Architecture conclusions
Adopt a **Federation Operating Substrate (FOS)** as a research-level architecture, not yet an implementation mandate:
1. **Event-sourced task state:** append-only task events; derived current-state projections carry version, provenance and validation status.
2. **Scheduler:** chooses next organ using task dependency, capability evidence, uncertainty, cost, health and fairness; allows parallelism only when dependencies permit.
3. **Context allocator:** provides role-scoped, decision-relevant memory rather than broadcasting full histories.
4. **Work registry:** explicit proposed/claimed/active/blocked/completed work, ownership leases, expiry and single-commit verification.
5. **State oracle boundary:** distinguish authoritative environment facts from agent-generated estimates; never silently treat model summaries as ground truth.
6. **Recoverability gate:** meta-organ mutations must declare affected state, exact pre-state witnesses, inverse/recovery procedure, counterfactual tests, independent verifier and rollback deadline.
7. **Replaceable orchestration:** Heart is a logical service, not one unique model. Replicate deterministic control state and ensure workers can safely pause or continue under coordinator loss.

### Claim classes
**Treatise hypothesis:** a federation can self-organize, maintain continuous shared state and regenerate damaged capabilities through distributed generative mechanisms.

**External evidence:** peer-reviewed MAS-OS supports an OS-style scheduler/memory/context baseline; REALM 2026 causal interventions show post-hoc context repair is weak while continuous privileged state helps; peer-reviewed MAS-BENCH shows coordination fragility at scale; Agensh offers narrow preprint evidence for self-organized coding-task scaling; EvoUndo offers preprint evidence that mutation reversibility is nontrivial; HyperRepair offers preprint evidence for shared-backbone capability repair.

**Inference:** the nearest defensible system is a governed, event-sourced, task-adaptive federation with replaceable scheduling services and a formal recoverability gate. This may capture most practical benefits without requiring latent cognition or autonomous weight regeneration.

**Unresolved:** whether heterogeneous specialist organs outperform MAS-OS/Agensh-style harnesses under matched total compute, information, latency, context and verifier budgets; whether continuous state can be maintained without a privileged oracle; whether distributed survivors can regenerate a specialist after all target-unique information is removed.

### Mathematical formalization
Let task state at time t be x_t, event log E_{≤t}, derived projection P_t, and validation predicate V(P_t,E_{≤t}). The runtime should expose a state snapshot only when V=1; agent-generated summaries are proposals, not authoritative state.

For scheduler policy π, define net utility:
J(π)=U_task(π)-λ_c C_compute(π)-λ_b B_comm(π)-λ_l L(π)-λ_v C_verify(π)-λ_r R_risk(π).
Report each term separately; weights must be preregistered and sensitivity-tested.

For self-modification m on state s, define recoverability:
Rec(m)=Pr_{s∼D_cf}[Obs(Recover(Apply(m,s),w_m)) ≡ Obs(s)],
where D_cf is a declared counterfactual state distribution, w_m is the preserved recovery witness, and observational equivalence covers task state, permissions, tool effects, memory lineage and safety invariants. A mutation is not admitted merely because Rec on its construction state equals one.

For post-hoc state repair, measure Δ_post=P(success | restore validated state after failure)-P(success | no repair). For continuous state support, measure Δ_cont=P(success | validated state maintained throughout)-P(success | agent-generated state). These are distinct interventions and must not be conflated.

### Decisive experiment backlog
1. Compare MAS-OS-style memory/scheduler/context allocation, Agensh-style self-organization, fixed workflow, shared-context/task queue and Holobiont federation.
2. Vary task structure: independent parallel subtasks, dependency-heavy sequential tasks, private-evidence discovery, long-horizon environment control and fault recovery.
3. Match total model calls, tokens, FLOPs where measurable, context, memory, bandwidth, wall-clock latency and verifier budget; report Pareto frontiers rather than one scalar.
4. Compare continuous validated event-state, agent-generated summaries, periodic snapshots, post-hoc oracle restoration and no memory.
5. Inject scheduler loss, stale leases, duplicate work, worker gray failure, corrupted shared state and network partitions.
6. Apply reversible and irreversible candidate mutations to prompts, routing, tools, permissions, memory schemas and worker populations; evaluate counterfactual rollback before promotion.
7. For HyperRepair, repeat with shared backbone, different backbone, independent teacher, no teacher, deleted adapter, deleted target checkpoint and removal of all target-unique artifacts.
8. Compare scaling curves across agent counts and task types; include coordination correctness, termination, false-belief propagation, work duplication, cost and recovery time.

### Falsification criteria
The FOS/Holobiont organizational advantage is not established if MAS-OS or a conventional shared-context/task-queue system matches task utility and reliability at lower total cost; if continuous event-state does not outperform agent-generated state on held-out long-horizon tasks; if self-organization gains vanish under matched compute and wall-clock budgets; if scaling increases duplicate work or coordination errors faster than useful parallelism; or if mutation recovery fails counterfactual tests.

The regeneration claim remains unsupported if recovery depends on retained target checkpoints, shared backbone, privileged teachers, adapters, traces or target-specific artifacts. Capability recovery after those channels are removed must be tested separately.

### No overclaim
No implementation, universal scaling law, zero downtime, AGI, consciousness, full regeneration or Holobiont-wide superiority is claimed.
