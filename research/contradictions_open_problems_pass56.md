# Contradictions and Open Problems — Pass 56

## New contradictions / negative evidence
1. **Scaling is task-dependent.** Agensh reports gains on selected coding tasks, while MAS-BENCH finds coordination failures increase with agent count in distributed sorting. Neither result supports a universal agent-count scaling law.
2. **Context repair is not general agent repair.** Oracle-state replacement after failure recovers under 10% of failed WebArena trajectories in the tested configurations; most failures persist after context and environment restoration.
3. **Continuous oracle state is not an ordinary memory system.** The 19–38% reported gains rely on ground-truth structured state maintained throughout the trajectory. A Holobiont must establish how validated state can be approximated without privileged access.
4. **Hypernetwork repair is not regeneration.** HyperRepair uses models with shared pretrained-backbone lineage and does not establish recovery after all target-unique information is removed.
5. **Improvement does not imply reversibility.** EvoUndo's preprint reports many capability-improving mutations that fail recovery verification. Forward performance and safe rollback are separate objectives.

## Open questions
- Can an event-sourced state substrate preserve correct state under concurrent writes, stale agents, partitions and compromised workers?
- What is the minimum trusted computing base for task-state validation?
- Can a distributed scheduler remain live when Heart or the shared workspace is unavailable?
- How should work leases, duplicate execution and exactly-once external effects interact?
- Does selective context allocation retain minority evidence and causal lineage?
- Can Agensh-like self-organization retain its gains under heterogeneous models and adversarial workers?
- What counterfactual state distribution is sufficient to test meta-organ recoverability?
- Can a hypernetwork reconstruct useful capability when teacher, backbone, adapters, target checkpoint and private training data are all unavailable?
- How much of the observed federation advantage is attributable to extra parallel inference, rather than architecture?

## Required caveats
MAS-OS is peer-reviewed but its 17.42% is tied to evaluated benchmarks/backbone. REALM is a peer-reviewed workshop paper, not a broad production study. Agensh, EvoUndo and HyperRepair are preprints. MAS-BENCH evaluates a deliberately constrained distributed-sorting setting; its result should not be generalized to all tasks.
