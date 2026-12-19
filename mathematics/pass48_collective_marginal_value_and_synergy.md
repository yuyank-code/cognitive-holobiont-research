# Mathematical Formalization — Pass 48

## 1. Utility and total cost
Let architecture a execute task x. Define verified utility U(a,x), subject to a resource vector:
\[
\mathbf C(a,x)=(F,T,L,M,B,I,V)
\]
where F=compute, T=tokens, L=latency, M=peak memory/KV, B=communication bytes, I=information/tool access, V=verification budget. A parity claim must state which components are constrained and report the others.

## 2. Federation admission
Let S be a candidate organ set. Admit S only if expected marginal verified utility exceeds its full marginal cost and risk:
\[
\mathbb E[U(S,x)-U(S_0,x)] >
\lambda^\top\Delta\mathbf C + \mu\Delta R
\]
where S0 is the strongest simpler baseline, R is measured operational/security risk, and λ, μ are preregistered trade-off weights. If these weights are not defensible, report a Pareto frontier rather than one scalar.

## 3. Coalition contribution
\[
\Delta_i(S,x)=U(S,x)-U(S\setminus\{i\},x)
\]
This is conditional on coalition S, evidence ownership, routing, budget and verifier. It is not an intrinsic score for organ i. Randomized coalition/ownership permutations are needed to separate organ identity from evidence content.

## 4. Interaction / synergy
For two organs i,j relative to baseline b:
\[
\Gamma_{ij}=U(\{i,j\})-U(\{i\})-U(\{j\})+U(b)
\]
Positive Γ alone is insufficient: it may arise from extra compute or information. Recompute under matched total budgets and compare to best-of-K, a single model with union evidence, and independent parallel work.

## 5. Causal information transfer
Let m_i be organ i's message, z_i its private evidence, and Y the externally verified outcome. Test:
- intact m_i;
- same-format message from a different example;
- ablated message;
- message with private evidence masked;
- receiver self-generation with matched compute.
A useful channel should improve Y specifically when the receiver lacks z_i, and the benefit should disappear when the example-specific information is removed.

## 6. Action contribution
Represent execution as a directed acyclic or temporal dependency graph G=(A,E), where nodes are actions and edges encode verified prerequisite/state effects. Define diagnostic contribution:
\[
CCE=\frac{\sum_{a\in A}w_a\mathbf 1[a\text{ lies on a verified successful causal path}]}{\sum_{a\in A}w_a}
\]
This is only valid if edges are grounded in environment state transitions or independently adjudicated. LLM-inferred edges must carry uncertainty and should not be treated as ground truth.

## 7. Long-horizon resilience utility
Report task utility and survival separately:
\[
U_{joint}=U_{task}-\alpha C-\beta H-\gamma D
\]
where C=resource cost, H=harmful/unauthorized effects, D=irrecoverable state loss. Also report service availability, recovery time, capability retention and fault coverage independently; scalar aggregation must not conceal safety violations.
