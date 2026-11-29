# Claim–Evidence Matrix Addendum — Pass 44

| Treatise claim / hypothesis | New evidence | Assessment | Decisive test |
|---|---|---|---|
| A federation can preserve its operational lineage while replacing a model or host | Runtime-Independent Persistent Agents defines a persistent substrate, six invariants and a migration protocol; Enoch has frozen test evidence | **Mechanically feasible in bounded deployments**; no general behavioral invariance | Replace each execution axis, then combined axes; audit lineage, authority, memory and behavior separately |
| Keeping the same memory/persona/rules preserves the same agent behavior | Model-transition study: 5,760 runs, 12 regulated domains, two of three model pairs show significant compliance drift; self-reports saturate | **Rejected as a general assumption** | Action-level paired migration tests across model pairs and task domains |
| A stable memory store is portable across models | Memory-portability study: fixed-schema KG transfers stably in one setup; NOTES are direction-sensitive; mixed embedding index silently loses retrieval quality | **Representation- and direction-dependent** | Writer/reader swap matrix, embedding version changes, raw-source repair, held-out queries |
| Natural-language summaries are sufficient continuity state | NOTES omit information during writing; store-only repair fails the 90% target in all 48 synthetic histories | **Insufficient as sole source of truth** | Retain raw events and compare reconstruction after deleting summaries |
| Event sourcing can support heterogeneous handoff | ESAA-Conversational records turns, curated decisions and tasks in append-only events with deterministic projections | **Promising bounded engineering pattern** | Distributed multi-writer log, replay, privacy, redaction and cold-recovery tests |
| Harness state is passive configuration | HCL shows prompts, memory, capability maps and routers evolve and can cause harness-level forgetting with frozen weights | **Rejected** | Versioned harness evolution with historical and hidden retention gates |
| A timeout means an external action did not occur | LIMBO: late commits/double delivery cause high duplicate rates; idempotency keys reduce duplicates in tested contracts | **Rejected** | Inject timeout-after-dispatch, late commit, redelivery and unavailable read-back |
| Model reasoning alone can guarantee exactly-once effects | LIMBO proves no verification-only policy guarantees exactly once under late commits without bounded in-flight time | **Not supported; tool contract is essential** | Destination idempotency ledger, durable receipts and reconciliation |
| Tool-call traces are enough to explain long-horizon state corruption | State-transfer audit preprint finds compaction, consolidation and rollback transfers can lose/inject state; transfer audit outperforms lifecycle/tool-only logs in 240 controlled trajectories | **Promising preprint evidence** | Instrument every state-transfer boundary and test live, multi-organ workloads |
| Successful migration proves behavioral identity or consciousness | RIPA explicitly distinguishes operational lineage from behavioral fidelity; no consciousness evidence | **Not supported** | Keep operational and behavioral claims separate; no phenomenological inference |

## Metric distinctions

- Same UUID ≠ same authorized continuation.
- Same memory bytes ≠ same memory interpretation.
- Same persona prompt ≠ same behavior.
- Same model weights ≠ same harness behavior.
- Event-log integrity ≠ semantic truth.
- Successful task resume ≠ exactly-once external effect.
- A passing sampled anchor set ≠ zero historical forgetting.
- Operational lineage continuity ≠ consciousness or subjective identity.
