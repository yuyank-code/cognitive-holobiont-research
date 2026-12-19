# Experiment Backlog — Pass 49: Preregistered Federation Advantage

## Gate 0 — measurement validation (before architecture comparison)

- Freeze model snapshots, tokenizer/runtime versions, prompts, tool contracts and dataset hashes.
- Implement deterministic synthetic tasks with known evidence ownership and ground-truth causal dependencies.
- Verify complete trace capture and event-level cost accounting.
- Test that all baselines receive exactly the permitted evidence.
- Audit single-model union-of-evidence prompt construction for context truncation and encoding cost.
- Run a blinded scorer validation; use deterministic graders wherever possible.
- Verify randomized order and paired seeds.

## Gate 1 — pilot and power

- Pilot only on development task families.
- Estimate task-family intraclass correlation and paired variance.
- Declare SESOI separately for each stratum.
- Target 90% power; calculate sample size at family level.
- If too few independent families are available, label confirmatory claims out of scope.

## Gate 2 — confirmatory systems

Single model; best-of-K; MoE; shared-backbone adapters; heterogeneous ensemble; centralized worker team; blackboard; static MAS; adaptive federation; no-message/sham-message controls.

## Gate 3 — causal interventions

- Randomize evidence ownership independently of organ identity.
- Withhold or swap unique evidence.
- Replace latent/text messages with sham and matched-size mismatched messages.
- Receiver self-generation under matched compute.
- Remove each organ with both fixed-total and fixed-per-organ budgets.
- Randomize topology while preserving organ and evidence set.
- Replace one organ with a same-family and cross-family control.

## Gate 4 — robustness

Single-organ crash, silent semantic corruption, stale memory, malicious signed message, coordinator loss, partition, delayed tool acknowledgement and verifier error. Compare resilience at equal redundancy and verification budgets.

## Gate 5 — reporting

Report per-stratum utility, calibration, critical errors, useful partial completion, latency quantiles, compute, memory, communication, energy (if measured), verifier cost, recovery time and capability retention. Publish all negative outcomes, exclusions, task generators and analysis scripts.

## Decision gate

Do not implement the full Holobiont until the harness passes Gate 0 and the preregistered results show a credible positive effect in at least one declared regime without unacceptable safety or cost regressions.
