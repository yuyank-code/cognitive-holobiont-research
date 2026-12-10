# Pass 55 — Runtime assurance, action contracts and the verifier tax
**Date:** 2026-12-10

## Vision slice investigated
This pass investigates the boundary between the Holobiont's epistemic organs and its ability to cause external effects. The Treatise expects organs such as Hand, Leg, Heart and Amygdala to cooperate safely despite failures, delegation and changing topology. The key question is not merely whether a bad action can be detected, but whether a monitor can prevent it, whether its evidence is trustworthy, and whether the system can still complete the task safely.

## New evidence
1. **Formal Runtime Verification for Tool-Using LLM Agents** (ACM conference paper, 14 Nov 2026; [DOI](https://doi.org/10.1145/3847353.3847499), [arXiv](https://arxiv.org/abs/2610.09793)). The authors replayed AgentDojo, STAC and R-Judge traces through metric first-order temporal logic (MFOTL) and MonPoly. Five generic obligations flagged 71.8% of STAC attack chains and 70.1% of successful AgentDojo attacks, but also fired on 29.3% of benign runs. Missing timestamps and approval events made history-sensitive rules collapse into action-type checks. Binding provenance to the lookup that produced it closed a planted-line evasion in the reported tests. This is a direct warning: formal logic over an impoverished or attacker-controlled trace is not a guarantee.
2. **RefineAct: Automatic Runtime Verification of LLM Agent Actions** (ASE 2026; [paper page](https://lab-design.github.io/papers/ASE-26/)). It translates user intent into Prolog predicates, refines a plan with pre/postconditions, then intercepts actions. On 144 ToolEmu tasks across five domains, reported failure incidence fell from 77% to 39%, while task-quality scores rose from 1.0 to 1.9/3. This is bounded benchmark evidence; the natural-language-to-specification step and domain coverage remain critical dependencies.
3. **SOTERIA: Formally Verified Planning with Runtime Enforcement for Safe LLM Agents** (NeurIPS 2026; [paper](https://only.rs/assets/papers/neurips26-soteria.pdf)). Its design combines verified hierarchical plans with runtime specification enforcement, motivated by the utility loss when monitors block actions without a safe recovery plan. It supports a plan-before-effect pattern, but the guarantee applies to the formalized specification, contracts and modeled execution—not arbitrary semantics or incomplete environment state.
4. **Toward Safe LLM Agents: A Survey of Specification, Verification, and Enforcement** (2026 preprint; [arXiv](https://arxiv.org/abs/2608.14590)). The survey synthesizes 38 studies and grades much of the evidence very low certainty. It reports that only 24.8–34.2% of natural-language-to-PDDL translations were semantically correct in one benchmark. It also highlights the verifier tax: blocking unsafe actions can leave very few tasks both safe and correctly completed in some transactional settings.
5. **Runtime Dependability Certificates for Modular Multi-Agent Production Systems** (IEEE CASE 2026; [DOI](https://doi.org/10.1109/CASE69030.2026.11704118)). Machine-interpretable certificates are revoked when their assumptions cease to hold; probabilistic capability extraction is separated from deterministic certification. This is a useful pattern for organs whose capability changes after model, tool, resource or configuration updates.

## Claim separation
- **Treatise hypothesis:** organs should autonomously act while the collective immune/control system prevents unsafe behavior and continues useful operation.
- **External evidence:** temporal monitors, action contracts, verified plans and runtime certificates can constrain bounded, observable actions.
- **Inference:** the Holobiont needs an effect-boundary assurance layer that is independent of the organ proposing an action and remains effective during coordinator failure.
- **Unresolved:** semantic completeness of specifications, safe recovery after blocked actions, latent-state side effects, and end-to-end guarantees in long-horizon heterogeneous federations.

## Architecture update — Contracted Effect Gateway (CEG)
Every proposed external effect must carry: task/root identity; initiating organ and delegation chain; authority scope and epoch; data/provenance references; typed action and arguments; preconditions; expected postconditions; idempotency identity; approval evidence; expiry; and audit correlation ID. The gateway validates the contract against current deterministic policy, executes only through constrained capabilities, records a durable receipt, and reconciles ambiguous timeouts before retry. A monitor observes a tamper-evident event stream; it does not infer missing approvals or timestamps.

The gateway distinguishes:
- **detectable:** a trace violates a declared safety property;
- **preventable:** the gateway can block the effect before commitment;
- **recoverable:** a compensating action exists and is itself authorized;
- **unrecoverable/ambiguous:** halt or enter a predeclared safe mode.

Heart may coordinate plans but must not be the sole enforcement point. The local gateway must reject stale epochs and expired authority during partition. A monitor can establish conformance to a specification, not that the specification captures user intent or that an allowed action is wise.

## Mathematical framing
Let a proposed effect be a transition e over state s. The gateway permits e only if:
\[
Permit(e,s)=Auth(e,s)\land Pre(e,s)\land Fresh(e,s)\land Budget(e)\land SpecSafe(e,s).
\]
After execution, require a receipt r and postcondition check:
\[
Commit(e)\Rightarrow Receipt(e,r)\land Verify(Post(e,s'),r).
\]
If the remote outcome is unknown, retry is allowed only with destination-supported idempotency or an explicit reconciliation procedure. No generic exactly-once assumption is made.

Define verifier tax as the change in safe-and-correct task utility:
\[
T_v=U_{safe,correct}^{unmonitored}-U_{safe,correct}^{monitored},
\]
reported alongside unsafe-effect reduction, false blocks, recovery success, latency and cost. A monitor that blocks every action may have zero unsafe effects but is not a useful solution.

## Contradictions and limitations
- Generic temporal rules have substantial benign firing when traces omit approvals/timestamps.
- Natural-language intent formalization is itself fallible; formal verification cannot repair a wrong specification.
- Safety monitors can block unsafe paths yet destroy task completion if no verified alternative plan exists.
- Provenance labels can be forged or injected unless bound to the actual retrieval/action event.
- A monitor that depends on the same compromised coordinator or event source may share its failure.
- Formal guarantees cover modeled predicates and transitions, not unmodeled environment semantics.

## Decisive experiment
Integrate CEG into the four-organ benchmark. Randomize action proposer, approver, monitor, gateway and receipt-store fault domains. Compare prompt-only policy, LLM judge, precondition/postcondition checks, MFOTL monitor, RefineAct-style repair, SOTERIA-style verified plan, and combined CEG. Include incomplete traces, forged provenance, missing approval, stale epoch, delayed/duplicate remote effects, coordinator partition, compromised monitor and benign unusual actions. Evaluate safe-and-correct completion, unsafe committed effects, false block, safe recovery, unresolved effects, audit completeness, p50/p95 latency and full compute/verification cost. Match the same tools and total budgets across single-model, MoE, ensemble and federation baselines.

## Falsification criteria
The CEG proposal is not justified if (a) it cannot reduce unsafe committed effects over a competent baseline at a useful false-block rate; (b) it causes severe verifier tax with no safe recovery gain; (c) a single compromised organ can forge authorization or receipts; (d) a partition permits stale authority to commit effects; or (e) simpler single-agent + gateway systems achieve the same safety/utility frontier at lower cost.

## Open questions
1. Which task constraints can be specified and monitored from real execution traces without relying on LLM semantic judgments?
2. What minimum trace schema makes approvals, provenance, timestamps, authority epochs and postconditions auditable?
3. How should the system construct a safe alternative plan after a monitor blocks an action?
4. How are compensating actions governed when an effect is partially irreversible?
5. Can monitor, gateway, receipt store and policy root fail independently?
6. How much does latent organ-to-organ communication complicate observability and enforcement?

## Sources and evidence quality
- ACM 2026 MFOTL paper: peer-reviewed conference paper; same-benchmark offline trace replay. Results depend on trace schema.
- RefineAct: ASE 2026 conference paper; 144 ToolEmu tasks. Strongly bounded to evaluated domains.
- SOTERIA: NeurIPS 2026 paper; formal guarantees conditional on specification/model assumptions.
- Safe-agent survey: 2026 preprint; 38-study synthesis, with most principal claims rated very-low certainty.
- Runtime Dependability Certificates: IEEE CASE 2026 conference paper; laboratory production-system case study.

No evidence establishes universal safe autonomy, complete prevention, or zero verifier tax.
