# Pass 67 — Shared-state integrity and mechanism-level diagnosis
**Date:** 2027-01-01

## Scope
Investigate the Hippocampus, connective tissue, Amygdala and Heart: can the federation preserve a trustworthy collective state, and can it prove that its own coordination mechanisms operated correctly? This extends Pass 66; it is not a generic MAS survey.

## New evidence
1. **OffQuery: Right Answers, Wrong States** (Wan et al., arXiv:2610.01244, 1 Oct 2026; preprint). Separates evidence verification (T1), shared-state reconstruction (T2), and current task resolution (T3). Across 21 model-setting combinations, the paper reports 64.7% task resolution, 14.3% evidence verification and 43.1% state reconstruction. Residual corrupted state can remain hidden when the current query does not touch it, then affect later tasks. ReGround improves all three reported measures in the tested settings. This is preliminary preprint evidence, not a general guarantee.
2. **Where Do Multi-Agent Systems Fail? Evidence-Grounded Diagnosis of Collective Mechanisms** (Han, arXiv:2609.38761, 30 Sep 2026; preprint). Proposes diagnostic contracts that define both a mechanism violation and the authoritative records needed to establish it. Verdicts are supported / ruled out / unknown. Removing records may turn a verdict into unknown but must not reverse it. A correct final answer can coexist with a broken admission or provenance mechanism; diagnostic transfer degraded on an independently developed workflow.
3. **OpenMAS-GCom** (Yang et al., arXiv:2609.21527, 18 Sep 2026; preprint). Intervenes on communication edges, specialist/critic removal, incorrect intermediate messages and worker availability while holding task/model/prompt/budget settings fixed. Across its reported evaluation, specialist removal causes greater mean loss than critic removal (3.58 vs 0.58 percentage points on five datasets); configurations with similar original accuracy can respond differently to message corruption and worker failure. This supports intervention-based organizational diagnosis, not a universal ranking.
4. **AgentAsk: Multi-Agent Systems Need to Ask** (Lin et al., ACL 2026; peer-reviewed). Its edge-level taxonomy covers Data Gap, Signal Corruption, Referential Drift and Capability Gap. A clarification module improves accuracy by up to 4.69% on five benchmarks while keeping reported latency and extra costs below 10% of baseline MAS. This supports selective clarification at risky handoffs, not blanket extra debate.

## Revised conclusions
- A correct current answer is insufficient evidence that the collective state is safe for future tasks.
- State verification, state reconstruction and task resolution must be separately measured.
- Every important mechanism needs an explicit diagnostic contract and authoritative execution records. Missing telemetry must yield unknown, not a confident clean bill of health.
- Edge clarification is a plausible low-cost control, but should be triggered by typed risk signals and measured against its latency/compute cost.
- These results strengthen the case for a governed memory fabric; they do not establish Holobiont-specific superiority or regeneration.

## Architecture update
Add a **Collective State Integrity and Mechanism Audit** capability:
- immutable source-event log and versioned derived claims;
- atomic facts with provenance, time, scope, source-dependency and confidence;
- conflict-preserving state reconstruction; no silent overwrite by majority vote;
- explicit unknown / inaccessible / not-checked / absent states;
- query-independent audits of retained state, not only facts touched by the current task;
- diagnostic contracts for admission, retrieval, transformation, merge, authorization and commit;
- operation-bound receipts and replayable traces;
- supported / ruled-out / unknown diagnosis;
- selective clarification at handoffs when referents, source identity, capability or evidence scope are ambiguous;
- quarantine and descendant invalidation for tainted derived state.

## Claim separation
**Treatise hypothesis:** distributed Hippocampus and immune organs preserve useful knowledge and detect corruption across the federation.
**External evidence:** OffQuery and mechanism-diagnosis work expose hidden state corruption and the limits of outcome-only evaluation; AgentAsk offers bounded clarification gains.
**Inference:** persistent state should be treated as a first-class safety-critical artifact with its own tests and audit trail.
**Unresolved:** whether this improves long-horizon performance under real heterogeneous organ replacement, adversarial memory poisoning and matched-cost baselines.

## Decisive experiment
Create multi-stage tasks where an early collaboration writes a shared state, the immediate query avoids one corrupted fact, and a later task depends on it. Randomize provenance duplication, stale evidence, omission, referential drift and partial logs. Compare ordinary MAS, substrate-only, ReGround-style reconstruction, diagnostic contracts, AgentAsk clarification and the proposed Holobiont state-integrity layer. Measure T1/T2/T3 separately, later-task regret, false quarantine, unknown rate, recovery time, bytes, latency and verifier cost. Include correct-answer/broken-mechanism cases.

## Falsification
The state-integrity claim is weakened if query-independent audits do not detect or repair hidden corruption, or if the added layer does not reduce downstream errors under matched budgets. The diagnostic claim is weakened if contracts cannot reliably distinguish supported, ruled-out and unknown across independent frameworks. The distinctive Holobiont claim remains unsupported unless heterogeneous organs add reproducible benefit beyond the same substrate and controls.

## Sources
- OffQuery: https://arxiv.org/abs/2610.01244
- Mechanism diagnosis: https://arxiv.org/abs/2609.38761
- OpenMAS-GCom: https://arxiv.org/abs/2609.21527
- AgentAsk: https://aclanthology.org/2026.acl-long.1294/

No implementation or Holobiont-wide superiority is claimed.
