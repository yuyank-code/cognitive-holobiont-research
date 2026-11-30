# Cognitive Holobiont Research — Pass 45
## Resource-aware orchestration: progress, goodput, fairness, and admission control

**Date:** 2026-11-30  
**Research question:** How should a federation of heterogeneous specialist organs allocate scarce compute, memory, bandwidth, energy, and verification capacity across concurrent tasks without starving critical work or wasting resources on unproductive collaboration?

## 1. Why this part of the Treatise matters

The Treatise distributes cognition and computation across organs, but distribution alone does not allocate resources well. The Eye, Hand, Cerebellum, Hippocampus, Heart, and Amygdala may have different model sizes, context lengths, execution costs, urgency, and concurrency needs. A naive scheduler can overuse expensive organs, leave scarce accelerators idle, retain KV caches that block other work, or let a task spawn enough subagents to consume a disproportionate share.

Passes 37 and 42 established matched-budget evaluation and graceful degradation; Passes 43–44 established authoritative resource/control state and migration continuity. This pass examines the missing runtime question: **how should the Holobiont decide what to run next, where to run it, when to admit it, and when to stop or degrade it?**

This is not a generic orchestration survey. The target is a resource-control layer for a persistent federation whose organs may be heterogeneous, concurrently active, replaceable, and governed by task/action contracts.

## 2. New evidence

### 2.1 ProgRouter — online progress-guided routing (Findings of EMNLP 2026, peer-reviewed)

Li, Abdelmoniem, and Wang introduce step-wise routing based on the current workflow state rather than a one-time query-level model choice. A dual-path predictor combines structured workflow features with a semantic representation of the current state; a meta-gate combines the two. The routing objective considers predicted progress gain, task time/cost budgets, and a virtual queue that tracks long-term cost-budget deviation.

On HumanEval Plus, ProgRouter reports 93.0% pass rate at 4,796 J under a 4,800 J budget. A fixed Qwen 3.5 35B baseline reaches 97.1% but consumes 5,443 J and exceeds that budget. On MATH-500 it reports 84.3% at 6,112 J under a 7,000 J budget; on ASQA it reports 92.1% citation precision at 18,373 J under a 19,000 J budget. This is evidence for a quality–cost frontier under explicit constraints, not universal quality superiority over a sufficiently large single model.

The paper measures incremental GPU energy with NVML, including coordinator and worker LLM inference, model loading, prefill, decoding, KV activity, and GPU runtime overhead. CPU orchestration, host memory, storage, and network energy are outside its measurement boundary. Evaluation uses one RTX PRO 6000 Blackwell workstation, AG2/Ollama, a Qwen3-Coder-Next coordinator, four benchmarks, and an online warm-up/stabilization phase. Its model zoos are benchmark-specific and do not demonstrate persistent, independently trained multimodal organs. The progress scorer also needs task-specific milestone/outcome definitions.  
Source: [Findings of EMNLP 2026](https://aclanthology.org/2026.findings-emnlp.156/) · [PDF](https://aclanthology.org/2026.findings-emnlp.156.pdf) · [arXiv version](https://arxiv.org/abs/2608.25992).

### 2.2 LLM-as-Scheduler (ACL 2026, peer-reviewed)

Xiang et al. place a lightweight scriptable gate before an LLM scheduler. The gate can allow early exit, request testing, continue refinement, or reroute a workflow. Against AFLOW, the reported accuracy reduction is at most 1.4 percentage points, while output-token use falls by roughly 37–63% and latency by 37–42% across MBPP, HumanEval, and GSM8K. The paper's conclusion summarizes about 50.5% token reduction and over 36% latency reduction.

The same executor models are used across compared workflow variants, which helps isolate workflow scheduling. However, the scheduler/gate is trained and tuned on a limited set of benchmarks; the authors explicitly identify cross-domain calibration and transfer as open problems. The paper uses DistilBERT as the gate and a Doubao model as scheduler/executor through an API, so its results do not establish a universal scheduler or a fully heterogeneous organ federation.  
Source: [ACL 2026 paper](https://aclanthology.org/2026.acl-long.581/) · [PDF](https://aclanthology.org/2026.acl-long.581.pdf).

### 2.3 GoodServe — global goodput routing over heterogeneous GPUs (arXiv preprint, v2 dated 2026-11-02)

Du et al. argue that per-request greedy routing can waste powerful GPUs on work that would meet its deadline on a weaker instance. GoodServe predicts output length and current instance performance, routes a request to the weakest instance predicted to meet its end-to-end deadline, rejects work with no feasible instance, and periodically migrates endangered requests. Its four-GPU testbed uses V100, A40, A800, and H800 GPUs with Llama 3.1 8B and Qwen2.5 14B across BIRD, SWE-bench, and LiveCodeBench workloads. It reports up to 31.0% goodput improvement over the best baseline in one setting; for the 14B model, improvements range from 5.2% to 26.6% across tested SLO scales. Token-ID migration is reported as 7.1–15.3× faster than transferring KV cache.

The authors separately simulate routing overhead across up to 512 instances; that is not a 512-GPU physical testbed. The physical evaluation is four GPUs, two model backends, three benchmark-derived workloads, five repetitions, and emulated prefix-cache hits. The work is a preprint. Its “reject if no instance can meet the deadline” rule is appropriate for binary goodput accounting, but a Holobiont may need a safe partial/read-only mode rather than simply dropping an otherwise useful task.  
Source: [arXiv:2605.16867v2](https://arxiv.org/abs/2605.16867) · [HTML paper](https://arxiv.org/html/2605.16867v2).

### 2.4 Duru — fairness across the complete agent-serving path (arXiv preprint, 2026-11-17)

Lee et al. define agent-level fairness using normalized slowdown relative to standalone execution and ideal processor sharing. This matters because an agent is a sequence of dependent model calls, not one request: queuing delay accumulates across calls, context lengths and KV-cache demands differ, and spawned subagents contend at router, runtime, and hardware layers.

Duru coordinates slowdown-aware routing, runtime scheduling, admission exceptions, and autoscaling. Across 15 model–workload–hardware settings, it reports a 44.4% geometric-mean reduction in p99 normalized slowdown, with 13.8–79.5% reductions in 14 settings, while delivering 91.8–127.4% of baseline throughput. A 48-hour Azure trace replay reports 97.4% agent-level SLO attainment. This is not a claim that all agents should receive equal compute: normalized slowdown is an anti-starvation diagnostic relative to a declared sharing policy.

The results are not uniform. On H100 with Qwen under the Azure trace, long-prefill interference limits or reverses fairness gains. Too-aggressive admission exceptions reduce KV-cache hit rates and can lower throughput. The study combines physical H100/MI300X evaluations with DynoSim simulations up to 256 GPUs; its simulation disables host-memory KV offloading. It remains a preprint.  
Source: [arXiv:2611.23558](https://arxiv.org/abs/2611.23558) · [full HTML](https://arxiv.org/html/2611.23558v1).

### 2.5 Latency-aware physical workflow scheduling (arXiv preprint, 2026-09-03)

Wang et al. distinguish the logical workflow from its physical execution graph. Their runtime predicts activation latency, peak memory, and model-loading cost; considers fusion and model-lifecycle alternatives; and jointly chooses placement and execution order on a heterogeneous GPU pool. Across three workflow scenarios it reports up to 36.8% lower makespan and 25.9% lower overall p95 completion latency under burst arrivals, plus up to 24.63 GPU-seconds saved per completed session.

This supports treating model residency, activation, placement, and dependency-aware scheduling as first-class costs. The evidence is a preprint with three workload scenarios, not a general proof for all organ populations.  
Source: [arXiv:2609.03335](https://arxiv.org/abs/2609.03335).

### 2.6 Queueing-based SLO control (arXiv preprint, 2026-09-17)

Ramani and Tantawi model continuous-batching inference using a compact queueing approximation that separates prefill compute, decode compute, and KV-cache access. On 224 operating points for Llama 3.1 8B and Qwen2.5 14B on H100, average ITL prediction error is about 5–8% and TTFT error 14–16%. An autoscaler misses one of 127 control cycles against latency targets, versus 27 of 128 for a decode-throughput analyzer that provisions fewer replicas.

The model assumes Poisson arrivals and mean input/output lengths; the authors note that bursty arrivals make the approximation optimistic near saturation. It is a useful calibration/control primitive, not a complete multi-organ scheduler.  
Source: [arXiv:2609.20957](https://arxiv.org/abs/2609.20957).

## 3. Synthesis: three coupled control problems

The evidence separates three problems that should not be collapsed into one “router”:

1. **Task-progress routing:** Which organ/model/action is expected to make the most verified progress from the current workflow state, given remaining task budget?
2. **Global admission and fairness:** Should this task/subtask start now, wait, receive a reserved share, or enter a degraded mode? Are some root tasks being starved by others?
3. **Physical placement and runtime scheduling:** Which model instance, accelerator, cache state, and execution order can meet the task's deadline at acceptable cost?

ProgRouter and LAS primarily address task/workflow decisions. Duru addresses cumulative agent-level fairness across router/runtime/hardware. GoodServe and latency-aware orchestration address physical placement, deadlines, and migration. Queueing models estimate whether the current system can sustain the offered load.

For the Holobiont, these should be layered and coordinated, not implemented as one LLM that makes every decision.

## 4. Architecture refinement: Resource-Aware Orchestration Plane (RAOP)

The proposed RAOP has five components:

- **Task Progress Router:** estimates marginal verified progress for candidate organs and actions. It can choose continue, test, verify, repair, escalate, reroute, early-exit, or abstain.
- **Admission and Fairness Controller:** reserves per-task budgets atomically, enforces service classes and deadlines, measures normalized slowdown, and prevents starvation.
- **Physical Placement Scheduler:** accounts for model residency/loading, GPU/accelerator capability, memory/KV pressure, network transfer, cache locality, and dependency critical paths.
- **Runtime Feedback Controller:** revises predictions from observed progress and service times; migrates or pauses work only under explicit state/effect contracts.
- **Deterministic Resource Ledger:** records leases, reservations, spend, and parent/child budget conservation under the Pass 43 control plane. LLMs may recommend; they do not commit resource authority.

A task's spawned organs must share the root task's resource entitlement. Spawning more children must not create more global entitlement. Fairness should be applied to root tasks or principals, with child allocations accounted against the parent's budget. Equal share is not always correct: safety-critical verification, interactive tasks, and background research may have different predeclared service classes.

The RAOP should optimize useful work subject to hard constraints. It must not treat a progress score, model confidence, or a fast answer as proof of correctness or authorization.

## 5. Proposed objective and metrics

For task \(i\), candidate action/organ \(a\), and resource \(r\), estimate:
- marginal verified progress \(\widehat{\Delta q}_{i,a}\);
- completion-time distribution and deadline risk;
- cost vector \(c_{i,a,r}\) (GPU-seconds, CPU, RAM/KV memory, tokens, joules, dollars, network bytes, tool quota, verifier calls).

A candidate objective is to maximize weighted probability of reaching a verified completion threshold before deadline, less resource and delay costs, subject to per-task budgets, capacity constraints, authorization, and safety contracts. Do not collapse all resource dimensions into token count.

For root task \(i\), track slowdown relative to its isolated baseline:
\[
S_i=\frac{T_i^{shared}+T_i^{queue}}{T_i^{alone}}.
\]
A normalized fairness metric can compare service received with the task's declared weighted entitlement. The Duru formulation is a useful baseline; the Holobiont must specify its own service classes and weights before testing fairness.

For long-term resource budgets, virtual queues can accumulate overspend:
\[
Z_{r,t+1}=\max(0,Z_{r,t}+c_{r,t}-\bar c_r).
\]
The resource ledger enforces hard caps; virtual queues guide online optimization but do not replace atomic reservations.

## 6. Important corrections to prior architecture

- Pass 37's “matched resource frontier” must include physical model-load/residency, queueing, KV-cache, network and verification costs, not just tokens and model calls.
- Pass 42's budget conservation should extend to shared GPU/KV leases and tool quotas; child-agent creation must not multiply parent capacity.
- Pass 43's replicated control plane should commit resource reservations and lease epochs where double allocation would violate a hard budget.
- Pass 44's migration protocol should include resource re-estimation and deadline feasibility before promoting a replacement runtime.
- Pass 39's latent communication cost must be charged as bytes, memory, adapter compute, transfer latency and any lost cache locality.
- Pass 41's recovery controller needs a bounded resource budget and priority class so repeated repair attempts cannot starve ordinary work or critical verification.

## 7. Decisive next experiment

Build a simulator/test harness first, not the full Holobiont. Use four to six organs with different model sizes, measured service profiles, context lengths, and failure rates; several concurrent root tasks; and a small heterogeneous accelerator pool or calibrated serving simulator.

Compare:
- round-robin / least-loaded;
- static capability router;
- query-level model router;
- fixed multi-agent workflow;
- LAS-style gate and scheduler;
- ProgRouter-style progress-aware routing;
- GoodServe-style deadline-aware placement;
- Duru-style root-task slowdown fairness;
- a combined RAOP.

Hold task information, candidate organs, verifier budget, resource pool, deadlines, and workload trace constant. Measure verified task utility, SLO goodput, p50/p95/p99 latency, root-task slowdown, starvation, budget violations, model-load and KV costs, energy, bytes, verifier calls, and safe degradation. Include burst arrivals, correlated long contexts, model cold starts, worker loss, and a task that repeatedly fails and requests more compute.

## 8. Current conclusion

The next credible step toward the Cognitive Holobiont is not “more organs”; it is a resource-governed federation that activates organs only when their expected verified marginal contribution justifies their total cost and opportunity cost. Task progress, global fairness, and physical placement are distinct but coupled control loops.

Evidence now supports adaptive workflow routing and resource-aware serving in bounded settings. It does not establish a scheduler for persistent, independently trained, multimodal organs, nor prove that resource-aware federation beats a strong monolithic model or MoE under fully matched end-to-end budgets.

No implementation, universal efficiency gain, universal fairness guarantee, full Holobiont superiority, AGI, consciousness, or self-sustaining resource autonomy is claimed.