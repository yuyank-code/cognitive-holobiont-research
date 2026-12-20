# Falsification Framework — Pass 47
**Date:** 2026-12-20

## Claim under test
Heterogeneous specialist organs can exchange latent representations that provide useful, sender-specific information and improve the collective system beyond explicit messages and matched single-model baselines.

## Necessary observations
1. A true sender payload improves receiver performance over a payload from another example.
2. The receiver's behavior changes in the direction predicted by the content of the payload, not merely because an activation tensor was inserted.
3. The improvement survives held-out tasks and model pairs.
4. The improvement remains after counting serialized bytes, latency, compute, memory, verifier use, and privacy/security costs.
5. Failure of the bridge can be isolated without corrupting persistent receiver state or unrelated organs.

## Falsifiers
- No true-versus-deranged difference under receiver-necessary private evidence.
- Receiver ignores sample-specific payload content.
- Structured text/evidence matches or exceeds the latent channel on the cost frontier.
- Results depend on one model family, one prompt, one precision mode, or one task benchmark.
- Cache contamination or adapter compromise produces unbounded downstream influence.
- Apparent gains vanish when receiver self-generation and best-of-K are compute matched.

## Scope
Failure of a specific channel falsifies that channel for its declared scope, not every possible latent communication design. Conversely, success on a narrow benchmark does not establish a universal shared latent language.
