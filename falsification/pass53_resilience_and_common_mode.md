# Pass 53 — Falsification Framework: Resilience and Common-Mode Failure
Date: 2026-12-08

## Claims under test
1. Independent specialist organs reduce system-level failure.
2. Heterogeneous organs fail differently enough to provide useful redundancy.
3. The immune layer detects compromise without suppressing legitimate specialist dissent.
4. Replicated control preserves continuity under component failure.
5. The federation degrades gracefully under shared-dependency compromise.

## Controls
Same-model replicas; different prompts/personas of one model; different providers/architectures; different evidence sources/retrieval corpora; different verifier families and deterministic oracles; single model with union of available evidence; warm standby and conventional workflow recovery.

## Falsification criteria
A resilience claim is unsupported if its advantage disappears when aggregator/verifier is fault-injected; shared retrieval or memory is poisoned; replicas inherit the same policy/configuration defect; latent bridge/shared hypernetwork is compromised; copied evidence is counted as independent votes; or total recovery compute/latency is included. Report averages and lower tails. Completing more tasks through unsafe actions is not resilience.
