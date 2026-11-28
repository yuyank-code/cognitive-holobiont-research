# Claim–Evidence Matrix Addendum — Pass 43

| Treatise claim / hypothesis | New evidence | Assessment | What would strengthen or falsify it |
|---|---|---|---|
| A Speaker can be replaced without losing collective continuity | PANDA supports task replanning and warm restart; Raft supplies term/log/membership mechanisms | **Partially supported** for operational failover, not identity or semantic continuity | Kill leader at every commit boundary; verify committed log recovery and stale-leader fencing |
| Consensus among organs can define the system's authoritative state | LLM scalar-consensus preprint finds only 41.6% valid benign consensus; ICML concurrency paper identifies stale reads/lost updates | **Not supported as a protocol mechanism** | Compare LLM-only agreement against deterministic replicated-state control under partitions and crashes |
| Betweenness centrality can elect a safe replacement Speaker | Treatise suggests centrality as a candidate heuristic; no quorum/epoch/commit proof | **Insufficient** | Show no split-brain or stale writes under partitions, membership changes, and centrality manipulation |
| Decentralized registries can support scalable team formation | PANDA preprint uses local registries, GossipSub, team TCP, and task-local topologies | **Promising bounded evidence** | Replicate across model families, real heterogeneous specialists, and multi-domain workloads |
| Decentralized orchestration can recover from crashes | PANDA reports 100% completion in its injected-crash HotPotQA setup | **Supported in bounded crash tests**; completion is not correctness | Test silent semantic faults, partitions, malicious agents, and state corruption |
| A trusted web-of-agents implies reliable organs | PANDA's >99% trusted precision measures peers being alive | **Rejected conflation** | Separate identity, authorization, liveness, capability, truthfulness, and operational reliability |
| Signed delegation traces protect decentralized work | Nov 2026 preprint proves tamper-evident trace properties under crypto assumptions | **Supported for origin/history integrity** | Test key compromise, collusion, missing traces, dishonest but validly signed content |
| Cryptographic trace makes organ outputs trustworthy | The same paper still needs an LLM semantic auditor and assumes a trusted auditor | **Not supported** | Independent semantic validation and endpoint compromise tests |
| The federation can remain available and consistent through arbitrary partitions | FLP and CAP impose model-specific impossibility limits | **Impossible under the stated strongest guarantees** | Specify weaker availability/consistency semantics and test the chosen failure model |
| A shared Narrative Thread preserves authoritative memory | ICML concurrency-control position paper highlights stale reads and lost updates | **Insufficient without versioning/transactions** | Concurrent update and revocation experiments with lineage closure |
| A small replaceable control plane can preserve operational continuity | Raft provides a concrete crash-fault replicated-log baseline | **Strong engineering baseline; not Holobiont-specific evidence** | Compare with a single durable coordinator and BFT variants under matched budgets |
| Consensus identity implies consciousness or a persistent subjective self | No evidence in this pass | **Unresolved philosophical hypothesis** | Operational continuity must not be presented as evidence of consciousness |

## Important metric distinctions

- Task completion ≠ answer correctness.
- Protocol agreement ≠ semantic truth.
- Signature validity ≠ content truthfulness.
- Trusted identity ≠ competence or honesty.
- Leader election ≠ state continuity.
- Local cache availability ≠ current authorization.
- A signed event log ≠ a correct world model.
