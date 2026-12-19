# Architecture Note — Federation Admission and Causal Evaluation

## Purpose
The Cognitive Holobiont should be a federation when the task warrants it, not a permanently active swarm. The admission mechanism determines whether multiple organs are justified by complementary information, parallelism, modality specialization, independent verification or fault isolation.

## Components
1. **Task classifier:** estimates sequential depth, decomposability, partial observability, evidence ownership, principal structure and failure sensitivity.
2. **Federation admission controller:** compares expected marginal verified utility to full coordination and risk costs.
3. **Evidence/role registry:** records what each organ uniquely knows or can do, with provenance and permissions.
4. **Causal contribution ledger:** logs action dependencies, evidence transfers, interventions and organ ablations.
5. **Independent verifier:** validates task outcomes and safety without relying solely on the federation's own consensus.
6. **Fallback selector:** chooses single model, MoE, best-of-K, centralized workflow, static MAS or abstention.

## Operating principle
Default to the simplest sufficient architecture. Activate federation only when there is a testable reason: private evidence distribution, true parallel subproblems, modality-specific processing, independent fault detection or recovery value. A task's complexity alone is not enough.

## Controls
- Shared resource budgets are root-task entitlements; child spawning cannot multiply budget.
- Simultaneous external actions use deterministic arbitration, leases or transactions.
- Agents acting for different principals require explicit consent/priority policy.
- Communication is selective and typed; latent payloads require receiver-necessity tests.
- Every claimed organ contribution is subject to ablation/ownership-swap evaluation.
- Admission decisions are logged and periodically recalibrated on held-out task families.

## Relationship to existing architecture
This note integrates RAOP (Pass 45), Epistemic Memory Fabric (Pass 46), Evolution Governance Envelope (Pass 47), RCCP (Pass 43), and the causal communication audit (Pass 39). It does not replace those mechanisms.
