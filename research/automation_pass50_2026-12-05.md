# Cognitive Holobiont Research — Pass 50
## Connective tissue revisited: heterogeneous latent communication, compression, and information-flow security
**Date:** 2026-12-05

### Question and Treatise connection
This pass investigates the Treatise's learned bridges and continuous bloodstream: can independently trained, architecturally heterogeneous organs exchange task-relevant internal state without translating everything into natural language, and can they do so without leaking private memory or losing provenance?

### New evidence and status
1. **Interlat (ACL 2026, peer-reviewed):** transmits temporally aligned last-layer hidden states and trains receivers to interpret/use them; a learned latent reasoning process compresses trajectories. The paper reports heterogeneous-model experiments and up to 24x communication-latency reduction; its detailed experiment is a two-agent sender–receiver setting that excludes tools, retrieval and multi-round debate. It is a feasibility result, not a general persistent federation demonstration. https://aclanthology.org/2026.acl-long.1248/
2. **LatCom (EMNLP 2026, peer-reviewed):** learns fixed-size receiver-readable slots jointly across senders, explicitly removing redundancy and retaining task-relevant complementary information. On its Qwen-4B experiments it reports 2.46x average inference speed over LatentMAS, 70.3% fewer tokens and +0.46 average accuracy. This is primarily a bounded model/configuration result; do not extrapolate to arbitrary cross-family specialist organs. https://aclanthology.org/2026.emnlp-main.1068/
3. **CondenseFlow (Findings ACL 2026, peer-reviewed):** semantic probes condense KV caches to fixed-size representations. Across seven benchmarks and six models it reports >99% KV memory reduction, ~20% lower latency versus dense transfer, negligible accuracy degradation and +1.7 points over text methods on average. These are reported benchmark outcomes; deployment costs, task distributions and adversarial robustness need independent reproduction. https://aclanthology.org/2026.findings-acl.669/
4. **ICLC — Opacity Is Not Privacy (EMNLP 2026, peer-reviewed):** latent payloads leak private prompts, memory and task-irrelevant data through individual messages and multi-round propagation. A receiver-conditioned bottleneck, adversarial regularization and topology gates reduce reported average leakage from 0.747 to 0.398 while preserving utility in tested settings. This is a direct warning against treating latent opacity as confidentiality. https://aclanthology.org/2026.emnlp-main.2186/
5. **Dense heterogeneous KV alignment (arXiv:2606.13594, preprint):** trains cross-model cache transforms using reconstruction followed by generation. Across Qwen3 4B/8B/14B directions it reports competitive or better text communication in context-aware tasks at 2–3x lower compute and transfer when the receiver has no input. The model family is still relatively narrow; external replication and diverse architectures/modalities remain open. https://arxiv.org/abs/2606.13594
6. **Cross-architecture steering transfer (arXiv:2608.05164, preprint):** finds conditional geometric/functional feature transfer across five models and 20 directed pairs, with weaker transfer at small scale and instability in one model. Steering a concept is not the same as transmitting episode-specific evidence or preserving causal semantics. https://arxiv.org/abs/2608.05164
7. **Functional Alignment Can Mislead (ICML 2025, peer-reviewed):** successful model stitching can occur even when source representations contain very different information, including unrelated modalities and clustered noise. Alignment/stitchability is therefore not sufficient evidence of informational equivalence. https://proceedings.mlr.press/v267/smith25a.html
8. **Communication Alignment survey (Findings EMNLP 2026, peer-reviewed survey):** frames communication quality in terms of semantic fidelity and convention consistency, supporting measurement beyond downstream reward alone. https://aclanthology.org/2026.findings-emnlp.332/

### Evidence classification
- **Treatise hypothesis:** connective tissue may allow richer direct transfer between organ representations than text-only messages.
- **External evidence:** latent exchange is feasible in bounded sender–receiver tasks; learned alignment/compression can improve efficiency; privacy leakage and representation mismatch are material.
- **Inference:** the right design is not an always-on universal latent language. Use pair-/task-specific adapters and a hybrid protocol: latent payload for measured receiver utility, typed metadata and commitments for control, provenance and audit.
- **Unresolved:** whether latent channels improve a persistent heterogeneous federation after controlling for information content, extra compute, receiver-side self-generation, task-family leakage, and all privacy/security costs.

### Revised design rule
A latent channel is admissible only if it passes four independent gates:
1. **Receiver utility:** true payload beats length/compute-matched sham, deranged and receiver-self-generated alternatives.
2. **Semantic fidelity:** receiver outputs preserve task-relevant claims and uncertainty under intervention, not merely high representation similarity.
3. **Information-flow policy:** payload and transcript leakage remain below a declared privacy budget across repeated rounds and colluding recipients.
4. **Operational advantage:** total compute, memory, bandwidth, latency, adapter training and verification costs improve the quality–cost frontier.

### Decisive experiment
Use at least three model families and deliberately heterogeneous sender/receiver pairs. Randomize private evidence ownership; compare text, typed structured messages, raw hidden states, KV transfer, learned compressed latents, hybrid messages, sham/deranged payloads, and no communication. Include receiver-self-generation and union-of-evidence controls. Intervene by replacing one source fact with a counterfactual while holding message format fixed. Measure receiver task utility, evidence attribution, uncertainty preservation, privacy extraction, cross-round leakage, memory footprint, end-to-end latency and total compute. Repeat with malicious payloads and revoked memories.

### Conclusion
Latent communication has moved from speculative idea to bounded, peer-reviewed feasibility. It has not established a universal shared latent language or Holobiont-specific synergy. The connective tissue should remain selective, pair-validated, provenance-bound, privacy-constrained and fail-closed to typed/text fallback.
