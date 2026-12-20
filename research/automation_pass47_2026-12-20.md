# Research Pass 47 — Latent Communication Under Controlled Cost and Causal Tests
**Date:** 2026-12-20  
**Focus:** Connective tissue between heterogeneous specialist organs; whether direct hidden-state/KV exchange provides information or system-level value beyond text, single-model inference, and matched compute.

## 1. Why this pass
The Treatise proposes learned bridges that translate between organ latent spaces and a shared latent bloodstream. Pass 39 established conditional feasibility and emphasized causal message substitution. This pass tests whether that optimistic conclusion survives newer, broader controlled benchmarking and a separate large-scale study of when agent collaboration helps at all. The question is not whether tensors can be passed between models; it is whether the payload is causally used, task-useful, bandwidth-efficient, and worth the added coupling and security surface.

## 2. New evidence

### E1 — LatentCommBench (Tao, Wang, Liu & Xu, arXiv:2612.03355, 2 Dec 2026; preprint)
Open paper: https://arxiv.org/abs/2612.03355

This benchmark compares seven latent communication methods in two regimes: shared-input collaboration and private-evidence transfer. It reports task performance, end-to-end latency, and serialized communication payload under common accounting. The authors report that no evaluated latent method beats either the single-model or text-based baseline on average in either regime. In shared-input tests, the strongest learned interface trails the two-agent text workflow by 11.81 points (69.45 vs 81.27) while transmitting about 12,700 times as many bytes. In private-evidence transfer, the strongest latent method trails the full-context single model by 10.38 F1 points; text reports leave a 1.69-point gap.

The paper's mechanism tests are especially relevant:
- Zeroing or swapping messages often leaves performance statistically indistinguishable, suggesting that some gains are not driven by example-specific payload content.
- Inherited KV context can contaminate the receiver; masking latent steps reportedly raises LatentMAS macro-average accuracy from 36.5% to 72.0% in the tested setup.
- Continuous recursion amplifies small floating-point perturbations by 40–70x relative to single-pass noise.
- Private-evidence payloads can be dominated by distractors, lowering evidence signal-to-noise ratio.

**Evidence class:** new arXiv preprint, not yet peer-reviewed as of this pass. Its results should trigger replication, not be treated as final disproof. The paper's exact models, tasks, and implementations bound the claims.

### E2 — Capable language models can outgrow the benefits of collaboration (Nature Machine Intelligence; MIT Media Lab project summary)
Project summary and study description: https://www.media.mit.edu/projects/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/overview/

The study evaluates 260 configurations across six agentic benchmarks, three model families, and five architectures while holding task prompts, tool access, and per-system compute ceilings constant. It reports that stronger single-agent performance is the strongest predictor of whether collaboration helps. A fitted rule identifies a saturation region near 45% single-agent success, above which adding agents predicts zero or negative gains in the tested settings. The authors explicitly caution that this is not a universal cutoff; the validation direction test uses 16 model–benchmark configurations and 20 instances per configuration, and prediction on a wholly held-out benchmark is poor.

The results are heterogeneous rather than uniformly anti-collaboration: centralized coordination improves Finance Agent performance substantially, while all tested multi-agent variants reduce PlanCraft performance. Independent systems show higher execution-level error amplification than centralized systems in the study's metric. These findings reinforce task-conditioned routing and verification, not a blanket preference for centralization.

**Evidence class:** peer-reviewed Nature Machine Intelligence work as described by the institutional project page. The page is a secondary summary; exact estimates and methodological caveats should be checked against the linked paper before treating them as independently audited.

### E3 — Direct alignment of latent spaces (Lähner & Moeller, PMLR UniReps 2024)
https://proceedings.mlr.press/v243/lahner24a.html

This peer-reviewed workshop paper finds that assumptions of approximate isometry between representations can be too restrictive; a directly estimated linear transformation can align tested latent spaces more effectively. It supports the technical possibility of learned alignment, but not a universal semantic language, causal information transfer, or end-task benefit across arbitrary specialist models.

### E4 — Collective reasoning under distributed information (Li, Naito & Shirado, ICML 2026)
https://proceedings.mlr.press/v306/li26ej.html

HiddenBench evaluates 65 tasks and 15 frontier LLMs. The paper reports 30.1% multi-agent accuracy under distributed information versus 80.7% for a single agent given complete information, with failure to recognize unexpressed information asymmetry and premature convergence as central mechanisms. A lightweight structured protocol improves results. This reinforces that communication protocols must elicit *what is not yet known by the group*, not merely transport representations.

## 3. Interpretation: what changed
Pass 39's conclusion—latent transfer is conditionally feasible—remains technically correct, but its system-level optimism must be narrowed. The new negative benchmark challenges the inference that successful tensor transfer, reported speedups, or aggregate benchmark gains establish practical advantage. In the tested settings, text and single-model baselines are stronger once payload, receiver necessity, and causal message use are scrutinized.

The apparent tension between LatentMAS/Interlat positive reports and LatentCommBench's negative results is not resolved by choosing one headline. Plausible explanations include differences in task visibility, backbone compatibility, receiver context, payload accounting, message supervision, and whether the receiver truly needs the sender's information. These are testable moderators.

**Updated conclusion:** latent communication is a viable *interface mechanism*, not a default communication substrate. Use it only when a receiver-specific causal audit demonstrates useful private information transfer or a cost-adjusted improvement that text/typed evidence cannot match. Keep text/structured messages as the interoperable, inspectable fallback.

## 4. Distinguish claims
- **Treatise claim:** pairwise bridges can translate hidden representations and the bloodstream can carry compact shared state.
- **External evidence:** selected latent spaces can be aligned; selected latent MAS methods can work in bounded settings; newer controlled tests find no average advantage and expose content-insensitivity, contamination, bandwidth, and numerical fragility.
- **Inference:** a heterogeneous Holobiont needs a hybrid, gated fabric with explicit provenance and receiver-requested payloads; latent channels should be opt-in per sender–receiver–task–version tuple.
- **Unresolved:** whether genuinely heterogeneous modalities (vision/audio/action) can transfer private causal evidence through latent bridges at a net advantage over structured intermediate representations; whether gains persist over long horizons and under compromised endpoints.

## 5. Claim–evidence updates
- **CH-002 / CH-003 / CH-024:** retain “partially supported/conditional”; reduce confidence in broad practical benefit. Alignment feasibility is not semantic interoperability; semantic transfer is not causal use; causal use is not net system advantage.
- **CH-033 / CH-036:** strengthen. Payload size and end-task delta are insufficient; use zero, deranged, wrong-example, receiver-self-generated, and true-message controls.
- **CH-018:** remains open. A latent fabric alone does not distinguish the Holobiont from existing MAS and may be inferior to text under matched evaluation.
- **CH-037:** strengthen. Information acquisition and elicitation remain distinct from channel transport.

## 6. Contradictions and negative results
1. Positive LatentMAS/Interlat results versus LatentCommBench's negative aggregate comparison: likely setting and accounting sensitivity; independent replication needed.
2. Continuous hidden states promise higher fidelity, but can incur much larger byte payloads and contaminate receiver context.
3. More agents can add complementary information on some tasks and harm sequential/low-uncertainty tasks through coordination overhead.
4. Better representation alignment does not prove shared semantics or downstream utility.
5. Structured protocols can outperform latent channels where agents must explicitly reveal private facts or request missing evidence.

## 7. Mathematical update
For a sender i, receiver j, task q, and payload z, define the *causal message value*:
\[
V_{i\to j}(q)=\mathbb{E}[U_j\mid z_{i,q}]-\mathbb{E}[U_j\mid \tilde z_{i,q}],
\]
where \(\tilde z\) is a deranged payload from another example, with all other context held fixed. Also measure:
\[
\Delta_{\mathrm{net}}=\Delta U-\lambda_b B-\lambda_l L-\lambda_m M-\lambda_s R_s,
\]
where B is transmitted bytes, L added latency, M memory/compute burden, and \(R_s\) a security/privacy risk penalty. The latent channel is admissible only if the lower confidence bound of \(V\) is positive and the lower confidence bound of \(\Delta_{net}\) exceeds the best text/typed baseline under matched total budgets. This is a decision criterion, not a claim that the penalties can be collapsed into one universally agreed scalar.

For multi-agent selection, estimate a task-conditioned collaboration gain:
\[
G(q)=U_{\mathrm{team}}(q)-U_{\mathrm{best\ single}}(q)
\]
under matched total compute, information, tool, latency, and verifier ceilings. Stratify by single-agent capability and sequentiality; do not extrapolate a single threshold across domains.

## 8. Architecture decision
Adopt a **hybrid, auditable connective tissue**:
1. Default to typed messages containing claim, evidence reference, source/owner, uncertainty, task ID, model/adapter version, and requested action.
2. Permit latent payload only for a declared sender–receiver pair and task class with a validated adapter version.
3. Require receiver-necessity and causal substitution evidence before promotion; measure actual bytes and end-to-end latency, not token counts alone.
4. Use explicit payload boundaries, size caps, provenance commitments, TTLs, and cache isolation; never silently concatenate foreign KV state into persistent receiver context.
5. Preserve a text/structured fallback and fail closed when adapter versions mismatch or numerical stability checks fail.
6. Use receiver-requested, task-relevant slices rather than broadcasting all hidden states.
7. Keep semantic verification independent from transport integrity: signed bytes prove origin/integrity, not truth.

## 9. Falsification and next experiments
A latent bridge fails its distinctive claim if, across held-out tasks and genuinely heterogeneous model pairs, true payloads do not outperform deranged/zero/self-generated controls, or if any advantage disappears after full bandwidth/latency/compute accounting. A federation fails its collaboration claim if it does not beat the strongest single model and strong text/task-queue baseline on tasks where complementary private information is necessary.

Prioritized experiment:
- 2 modalities × 3 model families × 2 receiver contexts (private evidence vs redundant context).
- Compare typed text, compact structured evidence, raw latent/KV relay, learned adapter, and hybrid selective relay.
- Controls: true payload, wrong-example payload, zero payload, random payload, sender-independent payload, receiver self-generation, and full-information oracle.
- Outcomes: task score, calibration, byte payload, end-to-end latency, peak memory, compute, privacy leakage, numerical perturbation sensitivity, and co-failure under adapter compromise.
- Run multiple seeds and bootstrap confidence intervals; pre-register the primary endpoint and correction for multiple comparisons.
- Keep task budget fixed and report both equal-compute and equal-latency frontiers.

## 10. Literature map and backlog updates
Add LatentCommBench as a high-priority negative/diagnostic preprint; add the Nature Machine Intelligence scaling study as peer-reviewed evidence of task- and capability-conditioned collaboration; retain PMLR direct alignment as technical feasibility evidence; retain ICML HiddenBench as a distinct collective-information-acquisition failure mode. See supporting Pass 47 files for matrix, contradiction, formalization, experiment, falsification, source, and architecture updates.

## 11. Repository verification
Repository state was inspected before changes: default branch main; latest visible commit was Pass 46 (2026-12-01); existing Pass 39 and Pass 46 files were read. This pass adds a new, non-overwriting set of Pass 47 records and updates the living index/README. Final commit and file verification are recorded in the run output.
