# Source Ledger — Pass 47: Meta-Organ and Safe Self-Modification

## Primary preprints

1. Xia et al. (2026-09-21). **RRSI: Regularized Recursive Self-Improvement of Agent Harnesses.** arXiv:2609.24972.  
   https://arxiv.org/abs/2609.24972  
   Contribution: regularized proposal and acceptance for harness evolution; frozen policy; held-out/OOD evaluation. Limitation: finite evolve set, frozen backbone, same model family for proposer/critic/policy, and higher token cost than the unevolved baseline.  
   Code: https://github.com/google-research/rrsi

2. Yu et al. (2026-08-25). **Recursive Experiential–Working Memory Evolution for Long-Horizon Agent Harnesses (Recuris).** arXiv:2608.24876.  
   https://arxiv.org/abs/2608.24876  
   Contribution: verified working state, experience-grounded skill invocation, structured traces, localized memory patches and fixed validation gate. Limitation: base model and outer Meta-Agent/procedure remain fixed; benchmark transfer structure differs; within-task retry comparison is uncertain.  
   Code: https://github.com/Gen-Verse/Recuris

3. Huang et al. (2026-07-30). **MANTA: Multi-Agent Network Topology Adaptation for Self-Evolving Multi-Agent Systems.** arXiv:2607.28527.  
   https://arxiv.org/abs/2607.28527  
   Contribution: task-conditioned topology planning and one bounded repair with deterministic structural validation. Limitation: Gemma 4 31B backbone for all methods, 30 questions per benchmark and three runs; agent budget parity is not token parity; auditor observes process, not answer truth.

4. Das et al. (2026-09-28). **SEABench: Benchmarking Endogenous Misalignment in Self-Evolving Agents.** arXiv:2609.35596.  
   https://arxiv.org/abs/2609.35596  
   Contribution: longitudinal paired stress tests of controller, memory and tool/skill evolution; attributes downstream safety failures to self-evolution in discovered trajectories. Limitation: stress-discovered sequences are not prevalence estimates; reasoning-trace monitoring misses some artifact-level defects.

5. Guo et al. (2026-11-24). **PRECEPT: Security Self-Improvement of Coding Agents via Evolving Principles.** arXiv:2611.33519.  
   https://arxiv.org/abs/2611.33519  
   Contribution: traceable principle evolution, fresh paired evaluation and functional non-inferiority. Limitation: benchmark-defined security, one language in main results, high evolution cost, limited repository-level gains, and one observed cross-CWE overgeneralization.

6. Noor and Jiang (2026-11-24). **Poisoning Self-Evolving Security Policies in LLM Agents.** arXiv:2611.33385.  
   https://arxiv.org/abs/2611.33385  
   Contribution: a successful prompt injection can cause a persistent over-broad security policy and over-refusal; false-positive harm labels can self-poison. Limitation: one defense, injection-susceptible models and specific AgentDojo settings; other direct attacks failed in the tested setup.

7. Chen et al. (2026-08-06). **When Experience Becomes Instruction: Trajectory Poisoning in Self-Evolving Agent Skill Systems.** arXiv:2608.05563.  
   https://arxiv.org/abs/2608.05563  
   Contribution: PoisonedEvolution; bounded contributor evidence can be attributed and promoted into persistent skill artifacts. Limitation: inert canary payloads measure artifact poisoning, not harmful execution.

8. Ma et al. (2026-11-25). **The Detour Is the Danger: Preserving Security During LLM Agent Recovery.** arXiv:2611.33605.  
   https://arxiv.org/abs/2611.33605  
   Contribution: ARGUS preserves workflow security obligations during replanning and recovery. Limitation: bounded MCP/Skill environment and explicit enforcement threat model.

9. Iacob et al. (2026-06-24). **The Red Queen Gödel Machine: Co-Evolving Agents and Their Evaluators.** arXiv:2606.26294.  
   https://arxiv.org/abs/2606.26294  
   Contribution: explores epoch-based utility evolution and co-evolving evaluators. Status: preprint; included as a design frontier, not a proven safe evaluator-governance solution.

## Prior peer-reviewed reference (not new evidence in this pass)

10. Zhang et al. (2026). **Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents.** ICLR 2026.  
    https://arxiv.org/abs/2505.22954  
    Contribution: archive-based code-level agent evolution around frozen models. Used as a prior feasibility reference; it does not establish safe, general, heterogeneous-organ self-modification.

## Evidence discipline

All new papers above are arXiv preprints as of this pass. Their reported results are not peer-reviewed confirmations. Distinguish benchmark stress-test rates from deployment prevalence, artifact poisoning from executed harm, agent-budget parity from token/compute parity, and harness/memory/topology evolution from model-weight or constitutional self-modification.
