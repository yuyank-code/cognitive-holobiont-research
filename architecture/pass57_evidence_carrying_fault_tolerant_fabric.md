# Evidence-Carrying Fault-Tolerant Fabric (ECF)

## Purpose
ECF is a proposed refinement of the Cognitive Holobiont's connective tissue and immune system. It aims to prevent silent message faults and reduce propagation of Byzantine claims while preserving independent evidence paths.

## Message contract
Each message carries:
- authenticated sender and organ version;
- task ID, authority epoch, sequence and expiry;
- schema version and content digest;
- declared completeness and required-field contract;
- claim/evidence identifiers and source ancestry;
- causal parent IDs and transformation history.

## Receiver pipeline
1. Validate identity, epoch, freshness, schema and required fields.
2. Reject or quarantine incomplete, replayed or stale messages.
3. Resolve evidence references to retained source observations.
4. Build provenance ancestry and identify shared upstream dependencies.
5. Evaluate semantic support locally; retain dissent and uncertainty.
6. Seek independent observation or reroute only when a genuinely unaffected source/path exists.
7. If evidence cannot be recovered, mark unavailable and enter a declared degraded mode.

## Separation of duties
- Organs may propose claims and challenge peers.
- ECF tracks transport admissibility, completeness and evidence lineage.
- Amygdala-like policy services assess security posture.
- The Replicated Constitutional Control Plane commits membership, authority and policy state.
- The Contracted Effect Gateway authorizes external side effects.
- No LLM vote or ECF status alone can authorize irreversible actions.

## Failure behavior
- Unknown identity/epoch: reject protected input.
- Partial or stale message: quarantine; request retransmission from source or independent source.
- Semantic contradiction: preserve both claims and require evidence comparison.
- Shared-source compromise: do not count alternate routes as independent.
- No trustworthy path: abstain or degrade, never fabricate continuity.

## Open implementation questions
Define privacy-preserving evidence inventories; lineage semantics for latent payloads; verifier independence; key rotation after compromise; and bounded costs for source revalidation.
