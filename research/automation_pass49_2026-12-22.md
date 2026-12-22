# Research Pass 49 — Latent interoperability: interface success is not semantic transfer
**Date:** 2026-12-22

## Scope
This pass investigates the Treatise's connective tissue: whether heterogeneous organs can exchange hidden-state payloads through learned interfaces, whether those payloads carry task-relevant information unavailable to the receiver, and whether latent channels beat structured text under matched budgets. It also checks whether the communication fabric should be all-latent, all-symbolic, or hybrid. This matters because latent bridges are a distinctive Holobiont proposal, but a bridge that merely makes tensors consumable is not proof that useful private knowledge crossed the boundary.

## New evidence and status
1. **Interlat (Du et al., ACL 2026, peer-reviewed).** The final ACL paper reports latent inter-agent communication using continuous hidden states, including heterogeneous-model settings, and a compressed variant with up to 24× inference acceleration while retaining competitive performance. This is positive feasibility evidence for the existence of useful latent channels. The authors characterize it as a feasibility study; the result does not establish a general cross-model semantic language or universal superiority over typed messages.
2. **LatCom (Zhang et al., EMNLP 2026, peer-reviewed).** LatCom compresses multiple senders into a fixed number of receiver-readable, task-relevant slots. Its two-stage design separately trains sender-to-receiver readability and multi-sender fusion. Reported results on Qwen-4B benchmarks: 2.46× average inference speed versus LatentMAS, 70.3% fewer tokens, and +0.46 average accuracy. This directly highlights cross-agent redundancy and receiver context growth as first-class constraints. The reported accuracy gain is modest; speed/token savings are more prominent.
3. **HyLaT (Mou et al., EMNLP 2026, peer-reviewed; SAC Highlight Award).** HyLaT combines latent payloads for elaborate cognitive signals with concise natural-language critical signals. Its motivation is the trade-off between text interpretability/verbosity and latent efficiency/opacity. This supports a hybrid protocol as a serious alternative to an all-latent bloodstream.
4. **Functional Alignment Can Mislead (Smith et al., ICML 2025, peer-reviewed).** Model stitching can succeed even when source and target representations encode very different information, including cases involving different modalities/tasks and clustered random noise. Therefore, successful stitching or downstream task performance alone cannot establish semantic equivalence, faithful information transfer, or shared internal concepts.
5. **Capable language models can outgrow the benefits of collaboration (Nature Machine Intelligence, 2026; MIT project summary).** A controlled study across 260 agent configurations, six agentic benchmarks and five architectures holds prompts, tool access and per-system compute ceilings constant. The summary reports that stronger single-agent baselines can eliminate or reverse collaboration gains; a fitted ~45% success threshold is explicitly benchmark-specific, not universal. This is a warning against assuming a better communication channel creates a reason to collaborate.

## Interpretation: separate four claims
- **Transport compatibility:** the receiver can ingest a payload without crashing or gross numerical corruption.
- **Representational alignment:** a mapping produces activations that support some downstream operation.
- **Information transfer:** the payload contains sender-specific information that causally changes the receiver's state or output.
- **Collective utility:** that transferred information improves task performance over the best non-latent alternative after compute, latency, memory, bandwidth and verifier costs.

These are not interchangeable. Model stitching establishes at most a form of functional compatibility. A latent payload can improve a receiver by acting as a cache, extra context, or generic perturbation without conveying the sender's private evidence. Conversely, a latent channel may carry real information yet be too costly, opaque or brittle to justify deployment.

## Treatise claim versus evidence
**Treatise hypothesis:** connective tissue can map heterogeneous organs' hidden states into a shared cognitive medium and enable richer-than-text collaboration.

**External evidence:** Interlat demonstrates bounded latent communication; LatCom demonstrates task-oriented cross-agent compression; HyLaT demonstrates a peer-reviewed hybrid latent/text protocol; model-stitching critiques show why functional alignment is not semantic proof; the 2026 Nature Machine Intelligence study shows collaboration gains depend on baseline capability and coordination cost.

**Inference:** the strongest near-term interpretation is not a universal common latent space. It is a collection of versioned, task-specific sender–receiver interfaces, each validated for causal information transfer and incremental utility. Critical control signals should remain typed and inspectable. Latent payloads are optional data-plane supplements.

**Unresolved:** whether a stable interface can generalize across model families, modalities, tasks, checkpoints and upgrades without leaking, corrupting or erasing specialist-specific information.

## Updated claim–evidence matrix
| Claim | Status | Reason / boundary |
|---|---|---|
| Heterogeneous models can exchange useful latent payloads | Bounded support | Interlat ACL 2026; test domain and model-family generalization |
| Latent interfaces can be compressed without major utility loss | Bounded support | LatCom EMNLP 2026; strongest reported gains are efficiency, modest average accuracy |
| Latent-only communication is the best default | Unsupported | HyLaT supports hybrid design; interpretability and critical-signal needs remain |
| A successful stitch proves shared semantics | Rejected | Smith et al. ICML 2025 demonstrates misleading functional stitching |
| Latent communication creates collaboration value | Open | Must beat self-generation, best-of-K, typed evidence and task-queue baselines |
| More capable agents always benefit from extra agents | Contradicted as a general rule | 2026 controlled collaboration study reports capability-dependent gains and losses |

## Architecture decision
Adopt a **two-plane connective fabric**:
- **Control plane:** typed messages for task identity, claims, provenance, uncertainty, permissions, deadlines, resource budgets, abstention, and commit intent. This plane remains inspectable and versioned.
- **Data plane:** optional latent payloads with explicit sender/receiver/model/layer/adapter/version/task identifiers, byte limits, integrity checks, and a typed fallback.

A latent interface is enabled only for a declared pair and task family after it passes: (1) receiver-necessity test; (2) true-versus-deranged payload test; (3) self-generated-payload substitution test; (4) task-level gain test; (5) cost parity; (6) perturbation and adversarial robustness; and (7) model-upgrade revalidation. A successful interface must be revocable without disabling the control plane.

## Contradictions and negative results
- A stitch can work while representations differ substantially; compatibility is not semantic identity.
- Latent compression may primarily save context and inference cost rather than create new collective reasoning.
- Hybrid communication is not a retreat from the Holobiont idea; it is a way to retain critical observability while selectively using high-bandwidth hidden-state channels.
- A strong single agent can make collaboration overhead dominate.
- Reported speedups are workload- and implementation-specific; they are not expected end-to-end Holobiont speedups.

## Open questions
1. Does a latent interface transfer sender-private evidence rather than generic cache/context effects?
2. Can true-versus-deranged payload effects replicate across unrelated model families and modalities?
3. What is the minimum adapter training data, and how does the interface fail under domain shift?
4. Do latent payloads expose sensitive internal features or enable cross-organ prompt/activation injection?
5. Can a verifier audit payload provenance and task relevance without needing to decode the entire latent?
6. How quickly do interfaces become invalid after sender/receiver checkpoint, tokenizer, layer, or quantization changes?
7. Can task-conditioned routing identify when collaboration is worth its cost before invoking multiple organs?

## Next decisive work
Run the preregistered Pass 49 audit in experiments/pass49_latent_interoperability_backlog.md before building a persistent latent bloodstream. Keep the prior Pass 47 causal-audit conclusions intact; this pass adds peer-reviewed final versions and tightens the interface/semantics distinction rather than reversing the earlier result.
