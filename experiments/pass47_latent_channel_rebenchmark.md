# Experiment Backlog — Pass 47: Latent Channel Rebenchmark
**Priority:** highest next experiment for connective tissue.

## Objective
Resolve the positive LatentMAS/Interlat versus negative LatentCommBench discrepancy and test the Holobiont's distinctive heterogeneous-bridge claim.

## Design
- **Senders/receivers:** at least three model families; include two language models and one cross-modal sender/receiver path (vision-to-language or audio-to-language) if compatible checkpoints are available.
- **Tasks:** shared-input reasoning, private-evidence QA with distractors, and one sequential tool-use workflow.
- **Channels:** typed text report; compact structured evidence schema; raw hidden-state/KV relay; learned pair-specific bridge; selective hybrid channel.
- **Controls:** true payload, wrong-example/deranged payload, zero payload, random payload, sender-independent payload, receiver self-generation, and full-information oracle.
- **Budgets:** equal total FLOPs/accelerator time where measurable; equal wall-clock ceiling; equal information access; explicit bytes, peak memory, tool calls, and verifier calls.
- **Interventions:** receiver cannot answer without sender-private fact; randomly swap sender ownership; ablate bridge layers; corrupt adapter version; perturb precision; mask inherited KV entries.
- **Outcomes:** accuracy/F1, calibration, factual attribution, payload causal-use rate, bytes, latency, memory, numerical sensitivity, privacy leakage, failure correlation, and recovery after bridge quarantine.

## Analysis
Pre-register primary endpoint: true-minus-deranged receiver utility. Secondary endpoint: cost-adjusted performance frontier against typed text. Bootstrap across tasks and seeds; report confidence intervals and corrected multiple comparisons. Keep benchmark-level results separate from pooled averages. Do not use a latent model's own hidden-state similarity as evidence of semantic success.

## Falsification
The bridge claim is falsified for a declared model-pair/task class if true payloads do not outperform deranged/zero/self-generated controls, or if any gain disappears under matched byte/latency/compute accounting. The Holobiont-wide advantage is not supported unless the hybrid federation beats the strongest single and structured task-queue baselines on held-out tasks.
