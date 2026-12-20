# Contradictions and Open Problems — Pass 47
**Date:** 2026-12-20

## Contradictions requiring reconciliation
1. LatentMAS and Interlat report positive latent collaboration results, while LatentCommBench reports no average advantage over single-model or text baselines. This is a genuine empirical disagreement, not a semantic difference. Differences in tasks, model families, receiver context, cost accounting, payload design, or evaluation controls may explain it.
2. Hidden-state transfer can be technically successful while system utility is negative after bandwidth, latency, memory, and contamination are counted.
3. Stronger models may reduce the marginal value of extra agents, yet complementary private evidence and independent research can still justify teams.
4. A central orchestrator may reduce error amplification in some evaluated workflows but introduces a control-plane dependency; decentralization is not automatically resilient.

## Negative evidence to preserve
- LatentCommBench's true-message/zero/deranged analyses indicate that some reported latent-channel effects may not depend on example-specific content.
- KV-cache inheritance can contaminate context and harm downstream reasoning.
- Continuous latent recursion is numerically fragile in the tested setup.
- Large tensor payloads can overwhelm any token-decoding savings.
- HiddenBench finds poor collective use of distributed private information and premature convergence; more agents or rounds do not automatically fix it.

## Open questions
- Do latent bridges work across different modalities, not merely language-model families?
- What is the minimum task-relevant sufficient statistic that can be transmitted?
- Can receiver-requested latent slices reduce bytes and prevent contamination?
- How should adapters be versioned, revoked, and isolated when one organ is compromised?
- Does latent channel benefit survive held-out task, model, and hardware shifts?
- Can hybrid protocols outperform both text and latent-only under matched compute and latency?
- How do privacy leakage and inversion risk compare between hidden states, KV caches, and structured evidence?
- What is the best capability-conditioned rule for routing to one organ, a team, or a verifier?

## Research guardrail
Do not call latent communication “lossless” merely because tensor values are transmitted without tokenization. Lossless transport is not lossless task information, receiver comprehension, causal use, or useful decision-making.
