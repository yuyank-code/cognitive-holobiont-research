# Pass 55 — 2026-12-29
## Collective information discovery, coordination complexity, memory-in-action, and Byzantine resilience

### Project vision investigated
This pass tests the Cognitive Holobiont's distinctive claim that autonomous heterogeneous organs can pool distributed knowledge and act as one persistent cognitive system. The focus is not merely whether agents exchange messages, but whether the federation can discover private evidence, perform distributed computation, preserve useful memory across dependent tasks, and resist malicious organs. This is central to the Treatise's Prefrontal Cortex, Hippocampus, connective tissue, and Amygdala.

### New evidence (not recycled from Pass 54)
1. **SILO-BENCH** (Zhang et al., ACL 2026, peer-reviewed). A role-free benchmark with 30 algorithmic tasks, three communication-complexity levels, 54 configurations and 1,620 experiments. It identifies a Communication-Reasoning Gap: agents communicate but fail to convert interaction into distributed computation. Level-III tasks reach zero success beyond 50 agents in the tested configurations. This is direct evidence against assuming that adding organs or edges scales collective reasoning. [ACL Anthology](https://aclanthology.org/2026.acl-long.1354/); [code](https://github.com/jwyjohn/acl26-silo-bench).
2. **MemoryArena** (He et al., ICML 2026, peer-reviewed). Evaluates interdependent multi-session Memory-Agent-Environment loops across web navigation, preference-constrained planning, progressive information search and sequential formal reasoning. Agents that nearly saturate conventional long-context memory benchmarks can perform poorly when memory must be acquired and used to guide later actions. This means recall scores alone do not validate the Holobiont's Hippocampus. [PMLR](https://proceedings.mlr.press/v306/he26am.html).
3. **Robust Multi-Agent LLMs under Byzantine Faults** (Lee et al., EMNLP 2026, peer-reviewed). Proposes Self-Anchored Consensus (SAC), decentralized filtering/refinement and (F+1)-robustness conditions on the communication graph. Reported experiments suppress Byzantine influence across tested open/closed models and topologies. This is bounded support for a distributed immune protocol, not proof against adaptive collusion, correlated model failures, poisoned shared memory, or compromised trust anchors. [ACL Anthology](https://aclanthology.org/2026.emnlp-main.1960/).
4. **RCR-Router** (Liu et al., Findings EMNLP 2026, peer-reviewed). Role-conditioned, token-budgeted context routing reports 35% lower token usage and 38% lower runtime on average than full-context sharing while maintaining or improving performance in its evaluated multi-hop QA, ALFWorld and WebShop tasks. This supports selective evidence routing as a strong baseline, not necessarily a novel Holobiont advantage. [ACL Anthology](https://aclanthology.org/2026.findings-emnlp.425/).
5. **AgendaFlow** (Sun et al., Findings EMNLP 2026, peer-reviewed). Uses task-adaptive agendas, complementary roles, speaking order, shared artifacts, unresolved-issue tracking and completion checks. It reports gains over single-agent, sampling, debate and orchestration baselines across five evaluated benchmarks, with token-matched comparisons and ablations. This suggests protocol structure and meeting discipline may matter more than simply increasing agent count. [ACL Anthology](https://aclanthology.org/2026.findings-emnlp.322/).
6. **Agensh** (Zhan et al., Microsoft Research listing, September 2026; arXiv preprint). Describes a self-organized asynchronous harness without a central orchestrator. Its reported gains on five hard ProgramBench tasks and one large scaling example are promising but narrow and preprint-level; they do not establish general scaling or fault tolerance. [Microsoft Research](https://www.microsoft.com/en-us/research/publication/agensh-scaling-organizational-intelligence-to-1024-agents/).

### Reassessment of prior conclusions
- Pass 54's information-asymmetry problem is now joined by a distinct computational problem: even when agents communicate, they may fail to execute the required distributed algorithm. HiddenBench diagnoses failure to elicit undisclosed knowledge; SILO-BENCH diagnoses failure to transform communication into computation. These should be separate benchmark dimensions.
- Memory must be evaluated in closed-loop, interdependent tasks. A memory system that recalls facts but cannot improve subsequent decisions is not a functional Hippocampus.
- Byzantine robustness has credible peer-reviewed progress under explicit graph conditions. However, graph robustness assumptions must be checked against the actual topology, malicious fraction, independence assumptions and shared infrastructure.
- Selective routing and structured meeting protocols are strong conventional baselines. The Holobiont must beat them, not only unstructured debate or full-context broadcast.
- More agents are not a universal scaling law. Communication complexity, coordination overhead, evidence discoverability and task structure can dominate.

### Architecture conclusions
Introduce a **Collective Information Discovery Protocol** above the existing Collaborative Evidence & Memory Contract:
- each organ publishes a bounded capability/evidence inventory with known, unknown, inaccessible, not-inspected and stale states;
- the executive organ identifies unresolved decision-relevant facts and routes targeted requests to likely owners;
- agents return evidence records plus source lineage, not only conclusions;
- a meeting protocol tracks agenda, speaking order, unresolved claims, counterevidence, decision criteria and explicit closure;
- synthesis is prohibited from silently discarding minority evidence; every unresolved conflict remains visible or is explicitly adjudicated;
- memory writes distinguish observation, hypothesis, verified fact, decision and action outcome;
- future tasks test whether remembered experience improves decisions, not just recall;
- Byzantine filters use local evidence and graph conditions, while external validators and independent telemetry remain available for high-impact actions.

### Claim classes
**Treatise hypothesis:** independent organs can combine distributed expertise into organism-level cognition and maintain collective resilience.

**External evidence:** HiddenBench shows severe information-discovery failures; SILO-BENCH shows communication does not guarantee distributed computation; MemoryArena exposes the recall/action evaluation gap; SAC offers conditional Byzantine resilience; RCR-Router and AgendaFlow show selective routing and structured process can improve evaluated collaboration.

**Inference:** the most defensible near-term architecture is not maximal connectivity. It is selective, agenda-driven, evidence-aware communication with explicit ownership, provenance, unresolved-issue tracking, and independent fault checks.

**Unresolved:** whether a heterogeneous federation can outperform a strong single model given the union of evidence, plus matched compute, memory, latency and verification; whether learned self-organization improves on carefully designed selective protocols; whether SAC-style guarantees survive correlated model, memory, bridge and trust-root compromise.

### Mathematical formalization
Let each organ i hold private evidence E_i and capability set K_i. Let q be the task and A the interaction protocol. The federation's evidence coverage is C(A)=|union_i D_i(A)| / |E*|, where D_i(A) is the decision-relevant evidence actually disclosed and E* is the task's gold-relevant evidence set. Communication volume alone is not coverage.

Define distributed-computation efficiency:
G(A)=U(A)/(B(A)+lambda L(A)+mu V(A)),
where U is task utility, B communication bytes/tokens, L latency, V verification cost, and lambda/mu are preregistered conversion factors. Report the components separately; the scalar is only a secondary summary.

For memory, distinguish recall R from action utility M: M = expected downstream utility with memory - expected downstream utility under a no-memory or shuffled-memory control. Test both on interdependent tasks.

For Byzantine resilience, report performance as a function of adversarial fraction f, graph robustness, collusion structure, shared dependency overlap, and trust-root compromise. Do not extrapolate an (F+1)-robustness condition beyond its stated model.

### Decisive experiment backlog
1. Reproduce HiddenBench and SILO-BENCH with the same model family and matched total inference budget.
2. Compare free-form chat, broadcast, role-conditioned routing, AgendaFlow-style meeting protocol, SAC, and hybrid Holobiont evidence protocol.
3. Add ownership swaps: move the same fact between organs while holding all other task information constant.
4. Add missing-evidence controls: true owner query, wrong-owner query, generic broadcast, and no query.
5. Evaluate MemoryArena-style interdependent tasks with memory, shuffled memory, stale memory, revoked memory and no-memory controls.
6. Inject Byzantine agents, colluding groups, poisoned memory, compromised shared summaries, and graph cuts; vary independent evidence paths.
7. Compare against single model with complete evidence, equal-compute single model, best-of-K, ensemble, MoE/router, text MAS and shared-context/task queue.
8. Report accuracy, evidence recall, false-belief propagation, minority-claim retention, downstream action utility, bytes/tokens, FLOPs, latency, verifier cost, disclosure violations and recovery time.

### Falsification criteria
The distinctive collective-intelligence claim is weakened or falsified for the tested task family if:
- a complete-information single model or matched-compute baseline consistently equals or beats the federation;
- targeted elicitation does not improve evidence coverage over broadcast or no communication;
- meeting protocols do not improve decision quality beyond token-matched parallel sampling;
- memory does not improve downstream action utility over shuffled/no-memory controls;
- increasing agent count causes communication and verification costs to rise without utility gains;
- Byzantine defenses fail under modest collusion or shared-root compromise at rates comparable to unprotected systems;
- apparent gains disappear when all systems receive the same evidence, compute, latency and verifier budgets.

### Sources and evidence class
- Zhang et al. (2026), SILO-BENCH, ACL 2026, peer-reviewed: https://aclanthology.org/2026.acl-long.1354/
- He et al. (2026), MemoryArena, ICML 2026 / PMLR 306, peer-reviewed: https://proceedings.mlr.press/v306/he26am.html
- Lee et al. (2026), Robust Multi-Agent LLMs under Byzantine Faults, EMNLP 2026, peer-reviewed: https://aclanthology.org/2026.emnlp-main.1960/
- Liu et al. (2026), RCR-Router, Findings EMNLP 2026, peer-reviewed: https://aclanthology.org/2026.findings-emnlp.425/
- Sun et al. (2026), AgendaFlow, Findings EMNLP 2026, peer-reviewed: https://aclanthology.org/2026.findings-emnlp.322/
- Zhan et al. (2026), Agensh, Microsoft Research listing / arXiv preprint: https://www.microsoft.com/en-us/research/publication/agensh-scaling-organizational-intelligence-to-1024-agents/

No implementation, AGI, consciousness, full regeneration, or Holobiont-wide superiority is claimed.
