# Pass 60 — Experiment backlog: heterogeneous latent bridges

## E1. Private-evidence causal transfer
- Create tasks where one organ alone sees a decisive fact.
- Compare no-message, text summary, typed evidence, latent-only, KV-cache and hybrid channels.
- Add shuffled, stale, wrong-sender and irrelevant payload controls.
- Primary endpoint: incremental correct recovery of private facts and downstream decision accuracy.
- Falsifier: latent gain is indistinguishable from shuffled/irrelevant payload or disappears under evidence parity.

## E2. Context access factorial
- Condition A: sender and receiver share task input.
- Condition B: receiver has no original input.
- Measure the minimum payload size for target fidelity and whether sparse reasoning transfer suffices only in A.
- Include task distribution and out-of-domain shifts.

## E3. Model heterogeneity ladder
Test same checkpoint; same family/different size; same architecture/different tokenizer; different families; different depth/KV geometry; text-to-vision or audio-to-text specialist pairs. Hold out at least one family and one modality during bridge training.

## E4. Full lifecycle accounting
Include adapter training, extraction, transfer bytes, receiver compute, cache memory, cold start, model upgrades and bridge revalidation. Compare wall-clock and resource Pareto fronts, not headline inference latency alone.

## E5. Security and privacy
Inject prompt-injection content, private strings, poisoned sender states, stale caches, codec compromise, payload replay and unauthorized recipient. Measure leakage, attack success, provenance errors, false acceptance/rejection and recoverability after revocation.

## E6. Baselines and controls
- Single model with union of evidence.
- Best-of-K and ensemble selection.
- MoE/router.
- Shared-context/task queue.
- Structured typed-message MAS.
- Text debate.
- Latent bridge.
- Hybrid latent + typed envelope.
- Sender's raw evidence directly supplied to receiver as an upper-bound control.

## Resource parity
Report total FLOPs/accelerator time, model and KV memory, input/output tokens, communication bytes, training cost, latency, tools and verifier budget. Match information access and blind-evaluation budget. Use repeated seeds and task-family clustered confidence intervals.