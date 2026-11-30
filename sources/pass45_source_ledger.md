# Source Ledger — Pass 45: Resource-Aware Orchestration

## Peer-reviewed sources

### ProgRouter: Online Progress-Guided Orchestration for Multi-Agent LLM Workflows under Quality-Cost Tradeoffs
- Authors: Songyuan Li, Ahmed M. Abdelmoniem, Shiqiang Wang.
- Venue/status: Findings of EMNLP 2026, peer-reviewed.
- Official record: https://aclanthology.org/2026.findings-emnlp.156/
- PDF: https://aclanthology.org/2026.findings-emnlp.156.pdf
- arXiv: https://arxiv.org/abs/2608.25992
- Contribution: multi-view workflow progress scoring; structured + semantic progress-gain prediction; adaptive meta-gating; per-task time/energy budgets; virtual cost queue; online step-wise model routing.
- Reported evidence: HumanEval Plus 93.0% at 4,796 J under 4,800 J; MBPP 79.4% at 3,376 J; MATH-500 84.3% at 6,112 J; ASQA citation precision 92.1% at 18,373 J. Full method beats the listed energy-feasible routing baselines on the reported trade-offs.
- Nuance: Qwen 3.5 35B reaches 97.1% HumanEval but exceeds the energy cap at 5,443 J; this is a constrained quality–cost result, not universal quality superiority.
- Measurement: NVIDIA NVML 100 ms sampling; incremental GPU energy includes worker/coordinator LLM inference, model loading, prefill, decode, KV and GPU runtime overhead. CPU orchestration, host memory, storage and network energy are excluded.
- Setup: AG2 0.11.3 + Ollama 0.24.0; NVIDIA RTX PRO 6000 Blackwell; Qwen3-Coder-Next 80B-A3B coordinator; benchmark-specific model zoos; online warm-up and stabilization.
- Limitations: four benchmarks; progress milestones/outcome regimes need task-specific adaptation; transfer to web navigation/tool use remains open; persistent independently trained multimodal organs are not tested.

### LLM-as-Scheduler: Agentic Workflow Dynamic Scheduling
- Authors: Dawei Xiang, Kexin Chu, Wenyan Xu, Wenhui Zhang, Wei Zhang.
- Venue/status: Proceedings of ACL 2026 (Long Papers), peer-reviewed.
- Official record: https://aclanthology.org/2026.acl-long.581/
- PDF: https://aclanthology.org/2026.acl-long.581.pdf
- Contribution: two-stage cascade with lightweight DistilBERT gate and LLM scheduler; per-query early exit, test, refinement and rerouting.
- Reported evidence: compared with AFLOW, accuracy decreases by at most 1.4 pp while output tokens fall about 37–63% and latency about 37–42% across MBPP, HumanEval and GSM8K. Conclusion reports about 50.5% token reduction and over 36% latency reduction.
- Setup: Doubao-seed-1.6 scheduler, Doubao-seed-1.6-lite executor through Volcano Engine APIs; same executor models across workflow comparisons.
- Limitations: limited benchmark/workflow set; gate calibration and transfer to new domains/tooling are open; not a persistent heterogeneous specialist federation.

## Preprints

### Towards Fair Resource Sharing in Agentic LLM Serving
- Authors: Sehyeon Lee et al.
- Status/date: arXiv preprint, 17 November 2026.
- URL: https://arxiv.org/abs/2611.23558
- HTML: https://arxiv.org/html/2611.23558v1
- Contribution: root-task normalized slowdown relative to ideal processor sharing; cross-layer attribution; Duru fairness-aware routing/runtime scheduling, admission exceptions and autoscaling.
- Evidence: three models, Azure/TraceLab/AgentX agentic traces, H100 and MI300X physical systems; 15 model–workload–hardware settings; p99 normalized slowdown reduced by geometric mean 44.4% (13.8–79.5% in 14/15 settings), throughput 91.8–127.4% of baseline; 97.4% SLO attainment in a 48-hour Azure replay.
- Limitations: preprint; mixed physical and DynoSim evaluation; one H100/Qwen/Azure condition is weaker due to long-prefill interference; host-memory KV offload disabled in simulator; fairness reference depends on the declared ideal-share policy.

### GoodServe: Globally-coordinated Routing of Agentic LLM Inferences for High Goodput
- Authors: Boxiao Du et al.
- Status/date: arXiv preprint, v2 dated 2 November 2026.
- URL: https://arxiv.org/abs/2605.16867
- HTML: https://arxiv.org/html/2605.16867v2
- Contribution: global deadline-goodput routing; task-gated output-length predictor; black-box instance queue/speed estimator; just-enough placement on weakest feasible GPU; reject infeasible deadline requests; token-ID migration for endangered requests.
- Evidence: four-GPU physical testbed (V100, A40, A800, H800), Llama 3.1 8B and Qwen2.5 14B, BIRD/SWE-bench/LiveCodeBench mix; up to 31.0% goodput gain in one 8B/SLO setting; 14B gains 5.2–26.6% across SLO scales; token-ID migration 7.1–15.3× lower latency than KV transfer.
- Nuance: 512-instance/10,000-RPS router-overhead result uses simulated backends; 31% is not a universal average; prefix-cache hits are emulated; deadlines are generated from isolated median runtime and relaxation factors.
- Limitations: binary goodput omits partial task value and semantic quality beyond benchmark correctness; physical testbed is four GPUs and two model sizes.

### Latency-Aware Orchestration for Multi-Agent LLM Workflows on Heterogeneous GPUs
- Authors: Jinghao Wang et al.
- Status/date: arXiv preprint, 3 September 2026.
- URL: https://arxiv.org/abs/2609.03335
- Contribution: predicts activation latency, peak memory and model-load cost; constructs semantics-preserving fusion/model-lifecycle options; schedules physical execution graph according to live heterogeneous GPU state.
- Evidence: three workflow scenarios; up to 36.8% lower makespan, 25.9% lower overall p95 completion latency under burst arrivals, and up to 24.63 GPU-seconds saved per completed session.
- Limitations: preprint; bounded workload scenarios; maxima rather than universal gains.

### An Approximate Queueing Model of LLM Inference Serving for SLO-Driven Autoscaling
- Authors: Vishakha Ramani, Asser N. Tantawi.
- Status/date: arXiv preprint, 17 September 2026.
- URL: https://arxiv.org/abs/2609.20957
- Contribution: compact state-dependent queueing model for continuous batching, prefill, decode and KV-cache costs; SLO-driven replica autoscaling.
- Evidence: 224 operating points for Llama 3.1 8B and Qwen2.5 14B on H100; average ITL prediction errors about 5–8%, TTFT 14–16%; 7/127 latency-target misses versus 27/128 for a decode-throughput analyzer.
- Limitations: Poisson arrivals and mean input/output lengths; light-to-moderate loads; authors note bursty arrivals can make queueing estimates optimistic near saturation.

## Abstract-level cross-check only

### Kairos: SLO-Aware Scheduling and a Benchmark for Multi-Tenant LLM Inference Serving under Bursty, Heterogeneous Load
- Venue/status: IEEE ICERA 2026 conference publication; full text not accessible in this pass.
- DOI: https://doi.org/10.1109/ICERA72709.2026.11666706
- Search/abstract record: https://ieeexplore.ieee.org/abstract/document/11666706
- Abstract reports Serve-Bench with 1,344 configurations and over 780,000 simulated requests; Kairos combines chunked prefill, deadline ordering, per-tenant fair queueing and memory admission; reported SLO goodput 77.5% at saturation knee versus 59.8% strongest baseline.
- Evidence grade: abstract-level only; do not treat the numerical result as independently audited in this pass.

## Classification summary

- Peer-reviewed: ProgRouter (Findings EMNLP 2026); LLM-as-Scheduler (ACL 2026).
- Preprints: Duru, GoodServe, Latency-Aware Orchestration, Approximate Queueing Model.
- Abstract-level: Kairos.
- No vendor marketing claims are used as evidence for Holobiont capability.