# Pass 66 — Substrate-centric scaling and collective reasoning
**Date:** 2026-12-31

## Scope
This pass investigates the Heart/Prefrontal-Cortex operating substrate and the Hippocampus/collective-evidence interface. The question is whether persistent shared infrastructure can scale a federation while preserving correct synthesis of distributed private information and surviving worker loss. It does not treat generic MAS results as evidence for the full Cognitive Holobiont.

## New evidence
1. **ScaleMAS: Scaling Multi-Agent Intelligence with Substrate-Centric Coordination** (Qi et al., arXiv:2610.16120, 12 Oct 2026; preprint). Agents publish linked messages to a shared datastore, search with bounded top-k retrieval, and visit messages by address. The paper reports gains over agent-centric and blackboard baselines on four agentic tasks, lower inference compute, scaling to 128 agents and tolerance of mid-run agent loss. This is directly relevant to a replaceable operating substrate, but is preprint evidence and its citation-frequency quality proxy needs adversarial examination.
2. **Silo-Bench** (Zhang et al., arXiv:2603.01045, 1 Mar 2026; preprint). Across 30 algorithmic tasks, three communication-complexity levels, 54 configurations and 1,620 experiments, agents often acquire sufficient distributed information but fail at integration. Coordination topology formation does not guarantee correct synthesis; scaling overhead can erase parallel gains.
3. **HiddenBench** (Li, Naito & Shirado, ICML 2026; peer-reviewed). Reports 30.1% accuracy for multi-agent systems under distributed private information versus 80.7% for a single agent with complete information. The diagnosed failure is latent information asymmetry: agents do not reliably recognize what others know but have not disclosed. Structured elicitation improves performance.
4. **MAS-BENCH / CAMOC** (Yang et al., Findings of ACL 2026; peer-reviewed). Distributed sorting success drops as agent count increases under broadcast, peer-to-peer and shared key-value protocols. CAMOC's early metadata exchange and single-commit verification improve coordination in the tested settings.
5. **ProtocolBench / ProtocolRouter** (Du et al., ICML 2026; peer-reviewed). Protocol choice changes success, latency, message/byte overhead and failure-storm recovery. In a streaming-queue scenario completion time varies by up to 36.5%; a constraint-aware router improves fail-storm recovery by up to 18.1% over the best single-protocol baseline in the reported evaluation.
6. **AgentWebBench** (Zhong, Shen & Xiong, ICML 2026; peer-reviewed). Decentralized coordination generally trails centralized retrieval when agents cannot directly access the corpus, though the gap narrows with scale and can reverse on question answering. This is an important task-dependent counterexample to universal federation superiority.
7. **Agensh** (Zhan et al., Microsoft Research / arXiv, Sep 2026; preprint). A self-organized harness without a central orchestrator reports mean ProgramBench test-pass improvement from 19.31% at one agent to 28.78% at 128, and Pandoc improvement from 33.89% at one to 55.06% at 1,024. Selected software tasks only; not evidence of general collective intelligence.

## Revised conclusions
- A substrate-centric architecture is a serious baseline, not a Holobiont-specific win. Bounded retrieval, persistent linked work records and asynchronous task claiming can reduce per-agent reading burden and tolerate worker departure.
- Better infrastructure does not remove the collective reasoning bottleneck. HiddenBench and Silo-Bench show that discovering, eliciting and integrating private evidence are distinct operations.
- Scaling is conditional. Agensh demonstrates gains on selected decomposable coding tasks; MAS-BENCH and AgentWebBench show coordination can deteriorate or underperform centralized access elsewhere.
- Protocol is a first-class design variable. Measure success, bytes, latency, recovery and safety; do not hard-code one transport for all organs.
- Citation count or message reuse is not truth. ScaleMAS's quality proxy must be compared with provenance, source independence, correctness and adversarial citation inflation.

## Architecture update
Add a **Substrate-Centric Collective Evidence Operating Layer**:
- append-only linked work/evidence records with bounded top-k retrieval;
- explicit ownership, task leases, idempotent completion and single-commit verification;
- evidence inventory: known / unknown / inaccessible / not checked / explicitly absent;
- targeted elicitation before synthesis, preserving minority evidence;
- source lineage and dependency-aware quality scoring, not popularity-only ranking;
- protocol router constrained by task type, security, latency, bandwidth and fault domain;
- independent synthesis and semantic verification;
- worker-loss recovery that distinguishes preserved work from uncompleted work;
- no single irreplaceable scheduler or truth authority.

This layer should remain a replaceable substrate, not a new central brain. Deterministic storage/lease/commit functions should be independently enforceable; semantic decisions remain fallible.

## Claim separation
**Treatise hypothesis:** a distributed federation can sustain collective cognition through shared bloodstream, memory and decentralized organs.
**External evidence:** substrate-centric shared stores, asynchronous self-organization and protocol routing have bounded experimental support; distributed-information integration and scaling remain fragile.
**Inference:** the next baseline should be a strong substrate-centric architecture with explicit evidence elicitation and verification, before adding heterogeneous organs or latent bridges.
**Unresolved:** whether the Holobiont's heterogeneous specialist diversity adds causal value beyond substrate coordination, best-of-K, MoE, and single-model complete-information baselines under matched resource vectors.

## Mathematical formalization
Let task evidence be partitioned across agents: E = union_i E_i. Let D be the evidence actually disclosed, R the subset retrieved by the synthesizer, and I the subset correctly integrated into the final state. Measure separately:
- discovery recall: |D ∩ E_required| / |E_required|;
- retrieval recall: |R ∩ D_required| / |D_required|;
- integration fidelity: weighted correctness of dependencies and conclusions in I;
- end-to-end evidence fidelity: task utility conditional on all three stages.

A substrate can improve retrieval without improving integration. A collaboration claim requires an end-to-end gain over a complete-information single-agent and best-of-K baseline at matched compute, information, bandwidth, latency and verifier budgets.

For bounded top-k retrieval, per-agent read cost is O(k) in group size if k is fixed, but global evidence coverage need not remain constant. Report missed-evidence rate and query budget as N grows.

## Negative evidence / contradictions
- Silo-Bench: agents may coordinate and exchange information yet fail to synthesize it.
- HiddenBench: group communication does not reliably surface private critical facts.
- MAS-BENCH: more agents can reduce correctness on simple distributed sorting.
- AgentWebBench: decentralized access can underperform centralized retrieval.
- Agensh: selected decomposable coding tasks show the opposite scaling trend.
These are not mutually exclusive: task decomposition, access structure, communication protocol and synthesis requirements differ.

## Experiment backlog
1. Reproduce ScaleMAS against a simple shared task queue, blackboard, orchestrator-worker, best-of-K and single-agent controls.
2. Add HiddenBench-style private evidence and ownership swaps; measure discovery, elicitation, retrieval and integration separately.
3. Inject popularity/citation manipulation, stale evidence, duplicated sources and coordinated false reports.
4. Remove workers mid-task; separate durable completed work from leases, partial work and lost private evidence.
5. Compare protocol routing against fixed protocols under matched byte, token, latency and verifier budgets.
6. Sweep agent count across decomposable, sequential, hidden-profile and globally constrained tasks.
7. Test whether specialist heterogeneity improves over same-model agents when expertise and evidence are independently randomized.

## Falsification criteria
The substrate hypothesis is weakened if bounded retrieval and durable linked work do not improve resilience or efficiency over a conventional queue/blackboard under equal budgets. The collective-intelligence hypothesis is falsified for a tested task family if the federation fails to beat the best single-agent, complete-information and best-of-K baselines after accounting for cost and verifier budget. The distinctive Holobiont claim is unsupported if heterogeneous organs add no reproducible causal contribution beyond the substrate alone.

## Sources
- ScaleMAS: https://arxiv.org/abs/2610.16120
- Silo-Bench: https://arxiv.org/abs/2603.01045
- HiddenBench: https://proceedings.mlr.press/v306/li26ej.html
- MAS-BENCH: https://aclanthology.org/2026.findings-acl.1698/
- ProtocolBench: https://proceedings.mlr.press/v306/du26l.html
- AgentWebBench: https://proceedings.mlr.press/v306/zhong26n.html
- Agensh: https://www.microsoft.com/en-us/research/publication/agensh-scaling-organizational-intelligence-to-1024-agents/

No implementation or Holobiont-wide superiority is claimed.
