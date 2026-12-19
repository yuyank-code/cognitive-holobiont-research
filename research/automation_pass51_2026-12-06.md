# Cognitive Holobiont Research — Pass 51
## Communication security beyond the visible message: latent payloads, topology inference, and compositional privacy
**Date:** 2026-12-06

### Question and Treatise connection
This pass investigates the Treatise's connective tissue and shared bloodstream, but shifts from whether latent messages can transfer information (Pass 50) to whether the communication substrate exposes more than intended. The Holobiont's organs may be independently specialized and locally private; the very edges that let them cooperate can become extraction, inference, poisoning, and cumulative-disclosure surfaces.

### New evidence
1. **AgentLeak (2026; IEEE publication record, benchmark paper):** instruments internal and external channels across 1,000 scenarios, five models, four sensitive domains and 4,979 traces. Its reported inter-agent-message leakage is 68.8%, versus 27.2% for final output; its OR-aggregated exposure across output, inter-agent messages and shared memory is 68.9%. This is a coordinator-worker benchmark and the aggregate is a trace-level “any channel” measure, not a universal deployment probability. It nevertheless shows why output-only auditing is inadequate. https://xplorestaging.ieee.org/document/11569042/ and https://arxiv.org/abs/2602.11510
2. **CIA (ACL 2026, peer-reviewed):** Communication Inference Attack reconstructs communication topology from black-box queries, reporting average AUC 0.87 and peak 0.99 on its evaluated optimized topologies. This means topology itself can be sensitive metadata; hiding payloads does not hide which organs depend on which others. The attack setting and topology families are bounded, so these values should not be generalized to every federation. https://aclanthology.org/2026.acl-long.815/
3. **Out of Sight, Not Out of Mind (accepted EMNLP 2026; arXiv preprint):** latent interventions can reactivate attack-associated effects during apparently clean executions. Effects are especially pronounced in inter-agent KV-cache handoffs versus local hidden states; controls argue the effect is not just arbitrary noise or invalid generation. This is evidence that latent payloads require integrity and semantic-safety controls, not merely text filtering. https://arxiv.org/abs/2605.28214
4. **AgentCIScope (Microsoft Research / October 2026 preprint):** evaluates 12 agents on 936 multi-step tasks with context-specific disclosure constraints. Reported single-run leakage spans 32.5–94.4%; repeating each task five times increases leakage by another 4–19 percentage points. Leakage depends strongly on attribute, source, destination and governing policy. It is a benchmark result, not a population estimate, but it demonstrates cumulative exposure across repeated workflows. https://www.microsoft.com/en-us/research/publication/agentciscope-grounded-contextual-integrity-evaluation-for-llm-agents/
5. **ICLC (EMNLP 2026, peer-reviewed; Pass 50 source revisited for a distinct implication):** its message- and transcript-level privacy framing supports dynamic information-flow controls. The reported leakage reduction 0.747 to 0.398 is a benchmark metric, not a differential-privacy guarantee and not proof of zero reconstruction risk. https://aclanthology.org/2026.emnlp-main.2186/

### Evidence classification
- **Treatise hypothesis:** organs can exchange compact shared state and latent representations while retaining useful local specialization.
- **External evidence:** internal channels leak; communication topology can be inferred; latent payloads can carry persistent attack effects; repeated interactions can accumulate disclosure.
- **Inference:** every communication edge is a security boundary. Privacy must be budgeted over identities, payloads, topology, memory, caches, transcripts and time.
- **Unresolved:** whether the same leakage patterns and defenses hold for independently trained heterogeneous organs, learned bridges, multimodal states and a persistent memory substrate.

### Architecture update: Communication Security Envelope (CSE)
A latent/text message is not simply “sent”. It passes a policy-controlled envelope:
1. **Principal and purpose:** sender, receiver, task, user/principal, declared purpose.
2. **Information label:** sensitivity, source lineage, temporal scope, permitted recipients and retention.
3. **Minimum-sufficient payload:** explicit declassification decision; send only the task-relevant projection.
4. **Channel integrity:** authenticated endpoint, schema/adapter version, sequence number, replay protection and payload integrity.
5. **Topology exposure:** treat edge existence, routing metadata, timing, fan-out and failure patterns as potentially sensitive.
6. **Cumulative budget:** account for disclosure across messages, rounds, derived summaries, receiver caches and cross-task joins.
7. **Receiver controls:** prevent unauthorized prompt/memory reads, enforce use constraints, and log onward propagation.
8. **Revocation semantics:** stop future access and invalidate controlled derivatives where possible; do not claim that already-observed information can be recalled.
9. **Fail-closed behavior:** on uncertain scope, integrity, adapter compatibility or privacy budget, fall back to a typed minimal message or abstain.

Cryptographic authentication proves origin/integrity, not truth, harmlessness or confidentiality. Encryption in transit does not protect against an authorized but curious receiver. A learned bottleneck is not automatically a formal privacy guarantee.

### Decisive experiment
Use four heterogeneous organs, private canary facts and policy-labelled evidence. Randomize topology and evidence ownership. Compare text, raw latent, bottlenecked latent, encrypted structured messages and no-transfer. Include single-message and multi-round attacks, black-box topology inference, latent payload interventions, cache persistence, memory summarization and model upgrades. Test both honest-but-curious and compromised receivers.

Primary measures: sensitive-attribute extraction, membership/inference advantage, topology reconstruction AUC, latent attack success, unauthorized onward disclosure, utility on the authorized task, false denial, revocation propagation, bytes, latency and compute. Report per-channel and end-to-end “any exposure” metrics separately; do not compare an OR-aggregate to a per-channel rate as if they were the same estimand.

### Revised conclusion
Pass 50's selective latent fabric remains feasible in bounded settings, but it now needs an explicit security envelope. The connective tissue is not a neutral wire: it is a privileged information-flow system. The next experiment should integrate causal receiver-utility tests with privacy, integrity, topology and multi-round attack tests. No evidence establishes private-by-opacity latent communication, universal revocation after disclosure, or secure long-horizon heterogeneous federation.