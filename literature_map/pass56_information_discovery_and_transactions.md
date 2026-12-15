# Living Literature Map — Pass 56

## Collective information discovery
- Hidden Profile / group decision-making literature provides the conceptual basis for distributing unique facts among members.
- HiddenBench (ICML 2026) gives a current LLM-specific diagnostic: agents often fail to ask for facts that are privately held and not yet mentioned.
- New research direction: active elicitation, evidence inventories, proposition coverage, targeted questions, and counterfactual fact-removal tests.

## Protocol selection
- ProtocolBench (ICML 2026) establishes protocol-dependent latency, bytes, success and recovery variation.
- Yang et al. (Findings EMNLP 2026) distinguish predicting baseline failure from predicting which specific collaboration protocol is worth its cost.
- New research direction: held-out task-family routing with regret, cost and calibration metrics.

## External-effect semantics
- LIMBO (September 2026 preprint) demonstrates that lost acknowledgements, late commits and redelivery require destination-side idempotency or transaction semantics; model/harness reasoning alone cannot guarantee exactly-once.
- Pass 55 CEG is refined to include destination operation keys, durable receipts, reconciliation and explicit unknown state.

## Architecture comparison
- Strong alternatives remain: one model with complete evidence, single-model iterative correction, MoE, best-of-K, structured blackboard, planner–executor–reviewer, static MAS and protocol-routed federation.
- No new evidence establishes universal federation advantage, but HiddenBench supplies a high-value failure mode and LIMBO supplies a concrete external-action correctness boundary.
