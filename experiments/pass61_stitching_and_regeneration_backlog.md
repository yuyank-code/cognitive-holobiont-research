# Pass 61 — Experiment Backlog

## 61-A Stitching falsification
Cross same-family and heterogeneous pairs; vary layer depth and linear/affine/nonlinear/bottleneck adapters. Controls: shuffled activations, clustered noise, unrelated-task source representations and typed messages. Measure task utility, probes, donor-private information, OOD transfer, calibration, cost.

## 61-B Capability versus answer transfer
Give a donor a private reusable procedure. Compare answer demonstrations, latent bridge, KV transfer, typed procedure and hybrid. Test unseen compositions with donor unavailable at inference. Distinguish memorized answers from acquired procedure.

## 61-C Peer regeneration under deletion
Factorially remove target weights, base, adapters, data, teacher/API, traces, generated examples, KV/latent traces, task vectors, gradients, memory, bridge calibration and hypernetwork references. Maintain evaluator-only target copy. Compare fallback, backup, local repair, merge, distillation, retraining and peer-only reconstruction.

## 61-D Bridge compromise
Poison bridge training examples, corrupt calibration, swap model versions, replay stale payloads, and compromise shared codec/hypernetwork. Measure detection, containment, false quarantine, recovery and common-mode effects.

## Required controls
Matched compute, information access, bandwidth, latency, memory, tool access and verifier budget; best-of-K; single-model multi-sample; MoE/router; conventional agents; typed shared-context queue; and a strong non-federated recovery baseline.

## Success criterion
A Holobiont-specific result must show reproducible held-out capability gain beyond strongest baselines, with causal donor contribution, no undeclared target-specific artifacts, and acceptable safety/cost trade-offs.
