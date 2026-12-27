# Contradictions and open problems — Pass 53

## Apparent contradictions resolved
- Positive latent-transfer papers (Interlat, LatCom) and mixed causal-audit results are not mutually exclusive. They study different protocols, tasks, baselines and estimands. The audit shows why a single accuracy delta cannot identify the mechanism.
- Hybrid latent/text protocols can retain critical signals in a readable channel while using latent payloads for dense information; this is a design hypothesis, not a guarantee against prompt injection or compromised translators.
- Better final answers do not imply safe information flow: AgentCollabBench explicitly measures process failures that can be hidden by passing outputs.

## New open questions
1. Does the causal-audit decomposition replicate across model families, modalities, longer tasks and genuinely private evidence?
2. Can latent payloads carry provenance, source identity, uncertainty and temporal validity without a trusted text side channel?
3. Does a learned latent bridge preserve rare/minority constraints or optimize away low-frequency but safety-critical information?
4. Can cross-agent compression preserve complementary evidence while preventing a single compromised sender from dominating a fused slot?
5. How should a receiver handle conflict between a latent payload and typed control-plane assertions?
6. Can topology be selected online without making the topology controller a central attack/failure point?
7. What is the cost of an independent verifier that does not share the sender's model family, codec, training data or policy?
8. Can fault localization be robust when multiple faults co-occur and telemetry itself is delayed, corrupted or poisoned?

## Negative-results log additions
- Causal audit: aggregate communication gains can be dominated by generic message effects; separate-agent content may not outperform receiver self-generation.
- AgentCollabBench: converging DAGs exhibit substantial constraint/tracer loss in tested settings; topology associations are not randomized causal evidence.
- AgentChaosBench: LLM-only runtime diagnosis remains weak in the reported benchmark.
- ICML 2026 costless cooperation: high capability does not guarantee voluntary disclosure or collective optimality.
