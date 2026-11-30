# Contradictions, Negative Results, and Open Problems — Pass 45

## New contradictions and corrections

1. **More active organs versus more useful work.** Additional parallel calls can increase contention, context/KV memory, queueing and model-loading cost. Organ count is not a capacity metric.
2. **Fastest local choice versus global goodput.** A request sent to the fastest GPU may consume capacity needed by a later urgent request. A locally slower placement can improve system-wide deadline completion.
3. **Token fairness versus agent fairness.** Equal token service does not imply equal end-to-end task progress when calls are dependent, contexts differ, tool gaps occur, and child agents share a root task.
4. **Equal-share fairness versus mission priorities.** The Holobiont's safety reviewer, critical-path organ, interactive user task and background research task need not have equal service entitlement. Fairness should prevent starvation within declared classes, not erase priority.
5. **Cache locality versus starvation.** Retaining a long-lived organ's KV cache avoids recomputation but can occupy memory and block other agents. Cache efficiency can create cross-task unfairness.
6. **Progress score versus verified progress.** A scheduler can optimize a proxy that looks like progress without increasing externally verified task success. Progress scoring must be checked against independent outcome oracles.
7. **Deadline rejection versus graceful degradation.** GoodServe rejects requests predicted unable to meet a binary deadline, but a Holobiont task may still have useful safe partial work, read-only analysis, or a lower-cost fallback.
8. **Fairness versus physical interference.** Duru's fairness scheduling cannot remove all prefill/decode interference; one H100/Qwen/Azure setting exhibits weaker fairness due to long prefills.
9. **Admission exceptions versus throughput.** Letting starved agents enter can improve fairness but lower cache hit rates and throughput when the threshold is too aggressive.
10. **Progress routing versus global serving.** ProgRouter decides which model to invoke next for a workflow; Duru and GoodServe address shared serving resources and physical placement. One layer cannot substitute for the other.
11. **Energy versus total cost.** ProgRouter's measured GPU energy excludes CPU orchestration, host memory, storage and network energy. It is more informative than token counts but is not a full lifecycle energy or financial-cost measurement.
12. **Online adaptation versus cold-start behavior.** ProgRouter reports steady-state performance after warm-up and online exploration. A deployed Holobiont must measure cold start, exploration cost, drift, and safe behavior before its router has learned the workload.
13. **Queueing approximation versus burst reality.** A Poisson-arrival model is tractable but can underestimate queueing delay under bursty/correlated arrivals near saturation.
14. **More hardware versus solved fairness.** Duru reports fairness can deteriorate as a fleet grows because cache-affine sessions create persistent load imbalance. Capacity scaling alone is not sufficient.

## Limitations of new evidence

### ProgRouter (Findings EMNLP 2026)
- Four benchmarks; task-specific progress milestones and outcome regimes are required.
- Model zoos are benchmark-specific and mostly within selected model families.
- One RTX PRO 6000 Blackwell workstation, AG2/Ollama, and a Qwen3-Coder-Next coordinator; not a distributed heterogeneous-organ test.
- Main results are after online warm-up/stabilization; cold-start cost and behavior must be evaluated separately.
- GPU energy excludes CPU orchestration, host memory, storage and network.
- ASQA uses citation precision, which is not a complete correctness or safety measure.

### LLM-as-Scheduler (ACL 2026)
- Limited benchmark/workflow configurations; authors explicitly identify domain calibration and transfer as open questions.
- The lightweight gate can be miscalibrated in new domains.
- Same executor models are used to isolate workflow scheduling; this is not a persistent heterogeneous-organ federation.
- Accuracy–cost results depend on the selected AFLOW workflow and threshold tuning.

### Duru (arXiv:2611.23558)
- Preprint, not peer-reviewed at time of this pass.
- Evaluation combines physical hardware tests with DynoSim simulations.
- Fairness is measured relative to a chosen ideal processor-sharing policy; different service-class weights may change the reference.
- One long-prefill workload shows that scheduler-level fairness cannot eliminate physical prefill/decode interference.
- Host-memory KV offload is disabled in the large-scale simulator due to limitations.

### GoodServe (arXiv:2605.16867v2)
- Preprint; physical testbed has four GPUs, two backend model sizes and three benchmark-derived workloads.
- 512-instance/10,000-RPS routing-overhead result uses simulated backends, not 512 physical GPUs.
- Deadline SLOs are emulated from isolated median runtime and relaxation factors.
- Prefix-cache hits are emulated by hashing prompts and skipping prefill.
- Binary goodput may not capture useful partial completion, quality variation, or safety of a multi-organ workflow.

### Latency-Aware Orchestration (arXiv:2609.03335)
- Preprint; three workflow scenarios and heterogeneous GPU pool.
- Up-to figures are maxima, not guaranteed average gains.
- Requires workload prediction and physical-state telemetry; model-loading predictions can drift under changing infrastructure.

### Approximate Queueing Model (arXiv:2609.20957)
- Preprint; two models on H100 and light-to-moderate arrival loads.
- Poisson arrivals and mean request lengths simplify the model; bursty traffic can make predictions optimistic.
- Mean TTFT/ITL accuracy does not by itself guarantee p99 end-to-end task SLOs.

## Open questions

1. Can task-progress routing and global fairness/admission be jointly optimized without a single central LLM bottleneck?
2. What service entitlement should a root task receive, and how should it be divided among spawned organs?
3. How can the scheduler prevent an organ from inflating its entitlement by claiming extra work or spawning children?
4. How should safety-critical organs, such as Amygdala and independent verifiers, receive reserved capacity without starving user tasks?
5. Which resources should be hard constraints versus soft costs: GPU memory, KV cache, tokens, energy, network, tool rate, verifier calls, dollars?
6. Can the Holobiont estimate marginal verified progress for multimodal tasks without requiring expensive external evaluation after every step?
7. How should it handle tasks with no deterministic progress signal, such as open-ended research or creative synthesis?
8. What is the correct partial-completion policy when no available organ can meet the full deadline?
9. Can model-residency and cache-affinity optimization coexist with root-task fairness?
10. How should scheduling account for model cold starts, adapter loading, latent-bridge transfer and memory rehydration?
11. Can Duru-style slowdown be extended to heterogeneous organ service classes and weighted root-task entitlements?
12. How should queueing models handle burst arrivals, correlated task arrivals and long-tailed workflow lengths?
13. What is the overhead and failure mode of a scheduler that itself is replicated across regions?
14. Does resource-aware routing still help when all candidate organs are remote API services with provider-side hidden queues and no GPU telemetry?
15. Does the layered RAOP outperform a strong single model, MoE, static capability router, LAS, ProgRouter, Duru, GoodServe and conventional serving under the same full resource frontier?

## Revised conclusion

The strongest near-term design is a layered Resource-Aware Orchestration Plane with task-progress routing, root-task fairness/admission, physical placement, runtime feedback, and a deterministic resource ledger. Fairness should be a starvation guard under declared entitlements, not equal allocation by default. All resource and progress claims require independent measurement.