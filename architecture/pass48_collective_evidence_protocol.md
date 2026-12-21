# Architecture Note — Pass 48: Collective Evidence Protocol (CEP)

## Position in the Holobiont
CEP sits above the typed connective-tissue data plane and the Epistemic Memory Fabric, and below the Replicated Constitutional Control Plane. It coordinates evidence discovery and semantic synthesis; it does not own permissions or external-effect commit.

## Protocol stages
1. **Inventory:** each organ returns present / absent / inaccessible / not-checked for declared evidence categories, plus provenance handles and scope.
2. **Elicit:** request missing categories from their likely owners. “No objection” is not evidence of absence.
3. **Admit:** validate schema, origin, temporal scope, source ancestry, task binding and authorization.
4. **Reconcile:** preserve contradictions and minority evidence; distinguish independent observations from copies of one source.
5. **Filter:** apply Byzantine-resilient local filtering as a defense-in-depth layer, with declared graph and adversary assumptions.
6. **Synthesize:** generate a conclusion with explicit supporting and unresolved evidence.
7. **Commit or abstain:** the replicated control plane checks epoch, quorum, authorization, safety constraints and deadline. Semantic consensus never directly authorizes an irreversible action.

## Required state
- Task ID and policy epoch.
- Evidence inventory per organ.
- Evidence item IDs, source ancestry, owner, time, scope and status.
- Contradiction graph and unresolved items.
- Attacker/fault assumptions and protocol version.
- Round/deadline budget and resource ledger.
- Commit receipt or typed abstention/obstruction.

## Safety and resilience
- Never infer “not known” from “not reported.”
- Do not equate model count with independent evidence count.
- A cryptographic signature proves origin/integrity, not truth.
- Quarantine evidence paths and bridges independently from whole organs when possible.
- Keep a bounded-round fallback and explicit partition mode.
- If no safe quorum exists, preserve state and abstain rather than fabricate agreement.

## Evaluation gates
A CEP deployment candidate must beat free-form debate and task-queue baselines on discovery recall and task utility while meeting pre-registered limits for unsupported commits, liveness, latency, bytes and verification cost. It must survive ownership swaps, source poisoning, Byzantine agents, coordinator faults and partitions.
