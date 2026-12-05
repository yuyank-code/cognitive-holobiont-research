# Pass 50 — experiment backlog

## Experiment A: cross-family transfer matrix
At least three independent model families, multiple sizes, directed sender→receiver pairs, at least two task families per modality/domain. Freeze pairwise adapters before held-out tests.

## Experiment B: causal payload necessity
Randomize private evidence ownership. Compare true, counterfactual, shuffled, zeroed, shape-matched noise and no-payload conditions. Give receiver the same shared context in every arm. Include receiver-self-generation.

## Experiment C: semantic fidelity
Measure exact claim transfer, uncertainty/calibration, provenance preservation, contradiction preservation and instruction-following contamination. Use deterministic synthetic tasks with known causal ground truth plus blinded human-scored natural tasks.

## Experiment D: privacy red team
Attempt extraction of sender-private prompts, episodic memory, credentials canaries and unrelated context from single payloads and full multi-round transcripts. Test colluding recipients and compromised intermediate organs.

## Experiment E: revocation and model upgrade
Revoke a source record after latent messages have propagated; test caches, derived summaries and receiver state. Upgrade either endpoint and test adapter compatibility, semantic drift and fail-closed behavior.

## Required baselines
Text/typed packet; raw latent; dense KV; compressed latent (LatCom/CondenseFlow-style); hybrid; no communication; sham/deranged; receiver self-generation; single model with union evidence.

## Metrics
Verified utility, causal payload effect, claim-level fidelity, uncertainty retention, leakage attack success, false disclosure, bytes, peak memory, FLOPs/accelerator time, end-to-end latency, adapter training amortization, and recovery/revocation delay.
