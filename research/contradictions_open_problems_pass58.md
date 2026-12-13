# Contradictions and Open Problems — Pass 58

## Contradictions / negative evidence
1. Output-level unlearning scores can indicate forgetting while minimal fine-tuning or linear probing recovers prior behavior in evaluated settings (Xu et al., ICML 2026; Gao et al., AISTATS 2026).
2. Distillation can transfer an unlearned model's visible behavior while leaving latent capabilities in the student (Lee et al., NeurIPS 2025).
3. Task-conditioned hypernetwork generation is not equivalent to reconstructing a missing independently trained specialist.
4. Neural parameter recovery is possible in selected identifiable model classes, so the blanket claim that weights can never be recovered from behavior is too strong; the result is not a general transformer recovery guarantee.

## Unresolved
- Minimum sufficient statistics for capability recovery under finite compute and query budgets.
- How to define a capability distribution that includes rare, compositional and adversarial cases.
- How to distinguish peer contribution from shared priors, hidden data copies and model-family knowledge.
- Whether recovery survives compromise of the shared hypernetwork, task embedding, codec or evaluator.
- Whether summaries and temporal compaction destroy information required for later regeneration.
- Whether a recovered capability retains calibration, refusal boundaries and safe action behavior.
- Whether peer-assisted recovery beats a single learner with exactly the same permitted evidence.

## Guardrail
An unrecoverable state is a valid result. The system must be allowed to report “insufficient surviving information” rather than hallucinate a restored organ.