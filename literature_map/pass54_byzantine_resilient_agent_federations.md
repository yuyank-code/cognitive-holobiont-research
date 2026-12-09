# Living literature map — Pass 54

## Byzantine-resilient LLM collaboration
- SAC, EMNLP 2026: receiver-side evaluation, MSR-inspired filtering, (F+1)-robust graph conditions. Strongest directly relevant peer-reviewed evidence; narrow single-turn objective-answer setting.
- CP-WBFT, AAAI 2026: confidence-probe weighted BFT. SAC identifies self-reported confidence and topology dependence as weaknesses; compare rather than assume either universally dominates.
- Classical MSR/r-robustness: formal graph resilience concepts adapted to semantic agents. Guarantees depend on the assumed local fault model and valid scoring behavior.

## Protocol and failure evaluation
- ProtocolBench, ICML 2026: protocol choice changes task success, latency, byte overhead and fail-storm recovery.
- MAS-FIRE, 2026 preprint: 15 fault types, process-level injection.
- Agent Error Simulator, IEEE eScience 2026: format, logic, tool-call fault injection; aggregator logic fault is critical.

## Emerging threat models
- Endogenous/contagious Byzantine faults, ICLR 2027 submission: honest nodes may adopt malicious content through normal protocol operation. Treat as a hypothesis to test, not established result.
- Coordination failure under visibility/revision timing, arXiv:2612.06884: simultaneous updates and information visibility can create overshoot/withdrawal effects in shared-resource settings.

## Gap
No located peer-reviewed study here establishes Byzantine-resilient, long-horizon, heterogeneous, tool-using, multimodal organ federation with secure external effects and robust memory revocation.
