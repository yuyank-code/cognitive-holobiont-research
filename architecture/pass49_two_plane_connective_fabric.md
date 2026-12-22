# Architecture Note — Pass 49: two-plane connective fabric

## Decision
Use a typed, inspectable control plane and an optional latent data plane. Do not assume all organs share a common latent language.

### Control plane (mandatory)
Carries task IDs, sender/receiver identity, model and adapter versions, claim IDs, evidence provenance, uncertainty, authority, deadlines, byte/compute budgets, abstention and commit intent. Messages are schema-validated, logged and auditable.

### Data plane (optional)
Carries compressed hidden-state payloads only for validated sender–receiver–task combinations. Every payload is version-bound, authenticated, size-limited and associated with typed claims/provenance. A receiver can reject it and fall back to typed evidence.

### Admission gate
A latent bridge is admitted only after:
1. receiver-necessity/private-evidence test;
2. true-versus-deranged payload test;
3. receiver-self-generation substitution test;
4. held-out task-level utility test;
5. full resource parity and cost accounting;
6. privacy/adversarial payload tests;
7. checkpoint/quantization drift test.

### Failure behavior
If adapter version is unknown, payload integrity fails, receiver confidence/calibration shifts, or the task is outside validated scope, reject latent payload and continue through typed messages. The control plane must remain available even if the latent channel is disabled.

### Relation to prior architecture
This refines the Pass 39/47 auditable hybrid connective tissue and does not overturn their causal-audit findings. It incorporates the final peer-reviewed ACL/EMNLP 2026 publications and adds an explicit prohibition against interpreting successful stitching as semantic proof.
