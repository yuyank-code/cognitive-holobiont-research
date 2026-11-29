# Living Literature Map — Pass 44: Agent Continuity and Migration

| Research area | Representative source | Evidence status | Holobiont relevance |
|---|---|---|---|
| Runtime-independent identity/state boundary | Runtime-Independent Persistent Agents (arXiv 2026) | Preprint + frozen implementation tests | Separates lineage-bearing state from replaceable model/harness/host |
| Behavioral drift under model swap | Towards Identity-Preserving LLM Agents (arXiv 2026) | Preprint, 5,760 controlled runs | Same persona/memory/rules do not guarantee same actions |
| Cross-model memory portability | Does Your Agent's Memory Survive a Model Upgrade? (arXiv 2026) | Preprint under review, synthetic histories | Fixed schema, raw source, RAG and notes have different migration failure modes |
| Exactly-once effects | LIMBO (Microsoft Research/arXiv 2026) | Preprint, 25,930 sandbox episodes | Tool contract/idempotency matters when model/harness migrates mid-action |
| State-transfer observability | State-Transfer Auditing (arXiv 2026) | Preprint, 240 fault-injection trajectories | Compaction, consolidation, rollback and delegation are audit boundaries |
| Harness-level continual learning | HCL (arXiv 2026) | Preprint, multiple benchmark streams | Memory/router/tool changes can forget capabilities while weights stay fixed |
| Event-sourced heterogeneous handoff | ESAA-Conversational (arXiv 2026) | Preprint + local implementation case | Raw event evidence, explicit curation and deterministic projections |
| Replicated authority and leader failover | Pass 43; Raft/FLP/CAP | Mature distributed-systems theory + bounded MAS preprints | Necessary control semantics, but not behavioral continuity |

## Synthesis

Continuity is multidimensional:
1. lineage/authority continuity;
2. evidence and memory continuity;
3. behavioral/capability continuity;
4. external-effect continuity;
5. service continuity.

A model can be replaced while lineage is preserved; behavior may still drift. A memory store can remain byte-identical while a new reader interprets it differently. A harness can evolve around frozen weights and forget old tasks. An action can commit remotely even when its acknowledgement is lost.

The strongest near-term design is a continuity-bearing substrate with versioned identity/body/memory, raw event retention, derived memory projections, model/harness conformance tests, fenced migration, and destination-side idempotency for side effects.

## Evidence gaps

1. Full model × harness × host × memory-format migration matrix using genuinely heterogeneous specialist organs.
2. Long-horizon action-level behavioral fidelity beyond compliance multiple-choice tasks.
3. Concurrent multi-writer event sourcing and replay across partitions.
4. Model-specific memory adapters versus fixed-schema/raw-source representations.
5. Embedding-index migrations under realistic vector-store scale and retrieval workloads.
6. End-to-end exactly-once effects across real provider APIs with ambiguous commit semantics.
7. Privacy-preserving retention of raw history for recovery and revocation.
8. Behavioral continuity of a federation when multiple organs are replaced in sequence.
9. Combined migration tests after model, harness, memory, and control-plane changes.
10. Whether continuity guarantees can be maintained without making the event store or effect gateway a new single point of failure.
