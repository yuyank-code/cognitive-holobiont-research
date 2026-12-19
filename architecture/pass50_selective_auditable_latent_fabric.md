# Pass 50 — Selective Auditable Latent Fabric

## Design
1. Local reasoning remains private by default.
2. A typed control envelope accompanies every cross-organ transfer: sender/receiver identity, task ID, source lineage, scope, time/version, expiry, adapter version, payload hash, uncertainty type and permitted purpose.
3. Latent payloads are pair-specific and task-specific; no universal latent language is assumed.
4. A learned bottleneck minimizes receiver task loss subject to information-flow/privacy constraints.
5. The Amygdala policy gateway checks scope and recipient authorization before payload release.
6. The receiver records which claims were accepted, rejected or unresolved; a text/typed evidence verifier cannot claim to inspect hidden payload semantics unless an explicit decoder/audit path is available.
7. Revocation invalidates derived caches and receiver state using source lineage and version watermarks.
8. On adapter mismatch, OOD detection, integrity failure or policy denial, fall back to typed/text messages or no transfer.

## Trust boundaries
- Transport authentication proves sender identity/integrity, not truth.
- Latent alignment proves neither semantic equivalence nor privacy.
- A learned privacy bottleneck reduces measured leakage only against tested attackers; it is not a cryptographic confidentiality guarantee.
- The receiver must not execute instructions embedded in latent payloads without passing ordinary authority and action checks.

## Decision
Adopt a selective hybrid fabric for experiments, not an always-on latent bloodstream. Promote any bridge only after causal utility, privacy, semantic fidelity, version compatibility and total-cost tests pass.
