# Research Pass 60 — Heterogeneous latent communication: transfer, alignment and auditability
**Date:** 2026-12-15  
**Vision slice:** Connective tissue between heterogeneous specialist organs.

## Research question
Can a sender organ transfer task-relevant internal information to a different receiver model more faithfully and efficiently than text, without assuming a universal shared latent language? This matters because the Treatise's connective tissue proposes bridges between specialist latent spaces, while the federation may contain different model families, tokenizers, modalities, depths and training histories.

## New evidence

### 1. Interlat — ACL 2026, peer-reviewed long paper
Du et al., *Enabling Agents to Communicate Entirely in Latent Space*, ACL 2026, pp. 27106–27129. https://aclanthology.org/2026.acl-long.1248/  
Interlat passes continuous last-hidden-state representations between agents and adds learned compression. The Anthology describes experiments across heterogeneous models, with gains over fine-tuned CoT and single-agent baselines; its compressed variant reports up to 24× inference acceleration while retaining competitive performance. The authors explicitly frame it as a feasibility study. This establishes that entirely latent agent communication is experimentally feasible in selected settings—not that arbitrary organs share an interoperable latent language or that hidden messages are safe/auditable.

### 2. LS-Merge — ICLR 2026, peer-reviewed
Soro et al., *LS-Merge: Merging Language Models in Latent Space*. https://proceedings.iclr.cc/paper_files/paper/2026/hash/ef0f1d04d0c43fd3e8f9fb9e56111d50-Abstract-Conference.html  
A VAE maps model weights into a smooth latent representation so models with different architectures/sizes can be interpolated before decoding. The paper reports improved robustness over direct weight averaging in studied heterogeneous settings. It also identifies two constraints: billions of parameters make encoding expensive, and high compression can harm generalization to unseen weights. This is parameter-space fusion, not runtime exchange of task evidence; it supports the general possibility of learned cross-architecture alignment but must not be counted as proof of connective-tissue communication.

### 3. HeteroFusion — EMNLP 2026, peer-reviewed
Chen et al., *Can Heterogeneous Language Models Be Fused?* https://aclanthology.org/2026.emnlp-main.939/  
The paper identifies architectural mismatch, latent-basis misalignment and cross-source conflict as obstacles to direct heterogeneous weight fusion. Its topology-based alignment and conflict-aware denoising use a small replay set to optimize transfer operators, with reported gains over studied fusion/ensemble baselines. This reinforces that compatibility must be learned and conflict handled; it is not evidence that one universal bridge works across every organ.

### 4. Dense heterogeneous KV-cache alignment — arXiv preprint
Chen et al., *See What I See, Know What I Think: Dense Latent Communication Across Heterogeneous Agents*, arXiv:2606.13594 (version 3 dated 2026-12-10). https://arxiv.org/abs/2606.13594  
The preprint studies directed Qwen3 4B/8B/14B pairs, context-aware and context-unaware transfer, and six in-/out-of-domain benchmarks. It reports gains over earlier heterogeneous cache-transfer baselines and competitive or better results than text communication in context-aware settings at roughly 2–3× lower compute. It argues that context-aware transfer can focus on sparse reasoning signals, while context-unaware transfer needs dense contextual preservation. This is useful emerging evidence, but remains a preprint with a limited family/scale matrix.

## Evidence classification
- **Peer-reviewed runtime latent communication:** Interlat (ACL 2026) supports feasibility in selected model/task configurations.
- **Peer-reviewed latent parameter alignment/fusion:** LS-Merge (ICLR 2026) and HeteroFusion (EMNLP 2026) show cross-architecture alignment methods, but do not demonstrate message-level transfer.
- **Preprint runtime cache transfer:** Dense heterogeneous alignment (arXiv:2606.13594) broadens model-pair and context conditions; not yet peer reviewed.
- **Treatise hypothesis:** learned bridges can allow organs to exchange richer-than-text internal representations.
- **Inference:** bridges are plausible as pair-/task-conditioned adapters, not as a universal shared language.
- **Unknown:** whether latent transfer yields causal, example-specific utility across truly heterogeneous modality specialists under equal total information, compute, bandwidth, latency and verifier budgets.

## Updated conclusion
The prior position “latent communication is only conditionally feasible” remains correct, but must be strengthened: peer-reviewed ACL 2026 work now demonstrates end-to-end latent-only communication across heterogeneous LLMs in selected experiments. The uncertainty is no longer basic feasibility; it is generality, causal utility, robustness, interpretability, privacy, and whether gains survive stronger information-matched baselines.

A bridge must be evaluated as a communication channel, not merely by downstream accuracy. Separate:
1. **Payload fidelity:** can the receiver reconstruct the relevant sender information?
2. **Causal utility:** does the transferred payload change the receiver's answer in the correct direction on the current example?
3. **Efficiency:** does it reduce end-to-end cost after adapter training, cache extraction, serialization, transfer and receiver processing?
4. **Generalization:** does it work on held-out model pairs, tasks, domains and private evidence?
5. **Auditability/security:** can a monitor identify origin, scope, version, leakage and integrity violations without decoding the entire payload?

## Architecture refinement
Adopt a **typed control plane + optional latent data plane**:
- The control envelope remains explicit and machine-checkable: sender/receiver IDs, model and adapter versions, task ID, purpose, evidence lineage, timestamp/expiry, sequence, payload dimensions, compression, declared sensitivity, integrity digest and fallback policy.
- Latent payloads are pair-specific, versioned and capability-scoped. The receiver must demonstrate necessity and utility; do not broadcast every hidden state to every organ.
- Keep a compact human-/machine-readable evidence commitment beside the latent payload: claims, provenance, uncertainty, and a digest/handle to the raw evidence.
- Use independent reconstruction/consistency checks and retain a structured-message fallback. A successful checksum proves transport integrity, not semantic truth.
- Treat latent adapters/codecs as attack surfaces and common-mode dependencies. Quarantine a bridge independently of its endpoints.

## Decisive experiment
Build a factorial benchmark with different model families, tokenizer, depth and context access. Give senders private evidence that is decisive only for a subset of examples. Compare:
A. no communication; B. natural-language summary; C. typed evidence object; D. Interlat-style hidden-state bridge; E. KV-cache bridge; F. hybrid typed envelope + latent payload; G. receiver gets the sender's raw evidence directly; H. single model gets the union of all evidence.

Run both context-aware and context-unaware conditions. Include random payload, shuffled-example payload, wrong-sender payload, stale-version payload, compressed payload, and adversarially optimized payload controls. Measure private-fact recall, answer delta under intervention, counterfactual sensitivity, calibration, task accuracy, bytes, FLOPs, wall-clock latency, adapter-training cost, privacy leakage and attack success. Repeat across held-out model families and modalities; use matched evidence and verifier budgets.

## Falsification
The distinctive latent-connective-tissue claim is weakened in a declared regime if:
- gains disappear when the receiver receives the same underlying evidence as text/typed objects;
- the latent payload does not outperform shuffled or irrelevant payload controls;
- apparent gains are generic steering effects rather than example-specific information transfer;
- bridge training cost and runtime overhead erase inference savings;
- performance collapses on held-out model families, tasks or domain shifts;
- a typed/hybrid channel matches utility with lower cost and materially better auditability;
- bridge compromise or leakage creates a larger common-mode risk than the channel's measured benefit.

## Open questions
- What is the smallest sufficient latent payload for each task and receiver state?
- Which alignment assumptions survive different tokenizers, modalities, architectures and context lengths?
- Can bridge adapters be trained without exposing private training traces to a shared codec?
- How should latent-channel uncertainty be calibrated when the payload is not naturally human-readable?
- Can latent messages be selectively revoked after a recipient has consumed them?
- Do pair-specific bridges scale quadratically with organ count, and can a hub bridge become a new central failure domain?

## Bottom line
The Treatise's latent connective tissue is no longer purely speculative: bounded heterogeneous latent communication has peer-reviewed feasibility evidence. The Holobiont-specific claim remains unproven. The recommended research stance is not “replace text with latents,” but “route only measured useful information through the least opaque channel that meets the task's requirements.”