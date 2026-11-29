# Contradictions, Negative Results, and Open Problems — Pass 44

## New contradictions and corrections

1. **Stable identity file versus behavioral identity.** A model can load the same persona, memory and rules yet choose different actions under pressure. Self-reported compliance is not a migration test.
2. **Same store versus portable memory.** The receiving model may interpret summaries differently; embedding versions can silently mismatch even when dimensions are equal.
3. **Summary versus recoverable evidence.** A compressed note cannot restore a fact omitted by its writer. Raw history is costly and sensitive, but deleting it removes a repair source.
4. **Symmetric migration score versus directional failure.** Writer→reader and reader→writer transitions can differ. Averages can hide large directional changes; the memory-portability paper's pre-registered symmetric contrast did not cross its five-point threshold even though individual directions shifted substantially.
5. **Event sourcing versus truth.** Append-only events preserve what was recorded, not whether the recorded claim was correct. Durable decisions still need source evidence and revision/revocation semantics.
6. **Model replacement versus exactly-once actions.** A new runtime can replay a pending task after a timeout even if the old runtime's external write already committed.
7. **Retry/verification versus late commits.** Read-back is insufficient when the request remains in flight or the destination cannot provide a bounded commit time. Destination-side idempotency is required for robust exactly-once semantics.
8. **Harness evolution versus frozen weights.** Prompts, memory, skills, tools and routing can cause forgetting without changing the foundation model.
9. **Operational lineage versus behavioral fidelity.** A migration may satisfy all state/authority invariants while the new model fails to enact the prior policy or capability profile.
10. **Behavioral imitation versus authority.** A copied process may reproduce identity descriptions but must not inherit exclusive continuation authority without a governed transfer.

## Limitations of new evidence

### Runtime-Independent Persistent Agents (arXiv:2609.00546)
- Preprint; reference implementation evidence is tied to a frozen commit.
- The frozen implementation reports 833 core tests and 92 provider/library tests, but test counts do not establish broad behavioral equivalence.
- Individual-axis substitutions are reported; the paper does not establish exhaustive combined model/harness/host migration.
- Frozen snapshot has only a contract-level alternate runtime; the authors do not claim equal task performance or behavioral identity fidelity.
- Authority fencing assumes participants and relevant providers honor the shared authority mechanism; detached copies with independently usable credentials remain outside the guarantee.
- Operational continuity is explicitly administrative/causal, not phenomenal.

### Towards Identity-Preserving LLM Agents (arXiv:2611.10628)
- Preprint; one compliance benchmark, 96 items, three open-weight models.
- Uses one external LLM judge (GPT-OSS-120B); judge bias remains possible.
- No multiplicity correction across all pairwise comparisons.
- Multiple-choice compliance does not cover full free-form tool/action trajectories.
- Results do not establish prevalence across all model families, modalities, or tasks.

### Does Your Agent's Memory Survive a Model Upgrade? (arXiv:2609.05339)
- Under review; 48 synthetic histories and one cross-family pair of sub-10B models.
- Fixed-schema KG portability is conditional on the schema's representational coverage.
- NOTES/KG comparisons differ in storage and read path, not representation alone.
- Raw-history repair success was 34/48 for one tested direction; not universal.
- The planned symmetric NOTES writer-swap contrast did not exceed its five-point threshold; directional results should not be converted into a general claim that all notes fail.
- Synthetic histories improve exact attribution but do not fully represent real user histories.

### LIMBO (arXiv:2609.29095)
- Preprint; six deterministic sandbox services and simulated faults, not arbitrary production APIs.
- Exact-once guarantees depend on destination contracts and their idempotency implementation.
- The three harnesses and nine models do not represent every runtime.
- Read-back success is service-dependent; eventual consistency can make a correct write temporarily invisible.

### State-Transfer Audit (arXiv:2611.23346)
- Preprint; 240 controlled trajectories, not broad production evidence.
- Semantic checks may require LLM calls; live cost/recall are not established.
- Commercial APIs may hide server-side KV state.
- Audit records themselves contain sensitive data and need access/retention controls.

### Harness Continual Learning (arXiv:2608.19013)
- Preprint; benchmark/task-specific.
- Historical anchors are sampled and cannot guarantee zero forgetting.
- HCL's own results show a stability–plasticity trade-off; higher final task score can coincide with more forgetting.
- A frozen model does not imply a frozen behavioral system.

### ESAA-Conversational (arXiv:2606.23752)
- Preprint and single-author implementation report.
- Local Windows/PowerShell v1.1; no cross-platform runtime in the described release.
- Visible text only; hidden model state and tool calls are not captured.
- Snapshots, cold replay, hash-chain forensic audit and advanced redaction are future work.
- Local lockfile does not establish distributed multi-writer safety.

## Open questions

1. What minimum state must migrate for a specialist to retain its task capability, beyond identity and memory metadata?
2. Can a behavioral conformance suite predict migration regressions on unseen tasks?
3. How should a federation handle a replacement model that is more capable overall but violates a previously reliable narrow policy?
4. Which memory representation offers the best trade-off among source fidelity, model portability, retrieval cost, privacy and extensibility?
5. How should schema evolution handle facts that the old schema could not represent?
6. How can raw source histories be retained for repair while honoring privacy, deletion and retention requirements?
7. Can model-specific memory adapters improve portability without creating another common-mode dependency?
8. How should the Holobiont migrate embedding indexes without mixed-space retrieval?
9. What is the correct reconciliation protocol when an old organ's action is in flight during migration?
10. Which external tools offer true idempotency, bounded in-flight time, durable receipts, or reconciliation APIs?
11. Can event-sourced memory and the replicated constitutional log be integrated without conflating evidence events and authoritative state commits?
12. What level of behavioral drift is acceptable for a model replacement, and who authorizes the change?
13. Can multiple organs share one continuity substrate while retaining distinct identities, private memories, and separate authority?
14. How should a multi-embodiment organ be represented when concurrent instances are intentionally allowed rather than fenced to one active process?

## Revised conclusion

Pass 43's replicated control plane preserves authoritative state transitions, but it does not by itself preserve how replacement organs interpret or enact that state. Pass 44 adds migration manifests, event lineage, memory-format compatibility, behavioral conformance, and destination-side effect contracts. The strongest near-term design is a continuity-bearing substrate with explicitly replaceable execution bindings and a separate behavioral requalification gate.
