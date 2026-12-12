# Contradictions and Open Problems — Pass 49

## New tensions

1. **More agents vs better iteration.** BenchAgent finds only one of six MAS workflows beats its single-agent reference on pooled accuracy; ICML component ablations find iterative feedback often matters more than architectural complexity.
2. **Collaboration vs proposal regression.** MASTraceBench observes that interaction often improves weaker proposals but can degrade strong initial proposals. The Holobiont must preserve high-quality specialist contributions instead of forcing consensus.
3. **Causal contribution metrics vs causal truth.** AgentWorld CCE and proposal/action graphs are useful diagnostics, but inferred dependencies are not automatically valid causal edges.
4. **Topology effects vs model effects.** AgentCollabBench's accessible listing reports substantial topology-associated variance, but the listing itself warns its summary is model-written. Primary-source verification is still needed.
5. **Token parity vs total resource parity.** BenchAgent aligns interfaces and token accounting more carefully than many earlier comparisons, but recorded token usage is not equivalent to FLOPs, memory, latency, energy or information parity.

## Open questions

- Does federation gain persist when the single model receives the union of all evidence, but not privileged hidden state?
- Can independent specialist competence be separated from different prompts, temperatures or sampling seeds?
- What is the right causal estimand when an organ changes other organs' subsequent actions (interference/SUTVA violation)?
- How should budget be allocated across coalitions so that leave-one-out comparisons do not unfairly change remaining agents' compute?
- Can action-dependency annotations be validated with environment interventions rather than LLM judges?
- What task-family count is needed for generalization beyond a benchmark's specific generator?
- Does long-horizon memory improve the federation relative to an equally persistent single-agent memory?
- Does resilience remain advantageous after charging for spare organs, state replication, verifiers and recovery?
- Does the Meta-Organ select federation only when its predicted gain is calibrated on unseen task families?

## Methodological warning

A naive leave-one-agent-out comparison changes both information and compute. A naive union-of-evidence single-model comparison may exceed context capacity or hide the cost of encoding evidence. A naive Shapley value depends on the coalition utility and budget allocation. The preregistration must state these explicitly and report multiple defensible estimands.
