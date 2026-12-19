# Mathematics — Pass 64: Shared Dependencies and Bridge Risk

Let organs i,j have error indicators E_i,E_j and dependency lineage vector d_i over {weights, training data, prompts, retrieval, anchors, bridge code, calibration, evaluator, policy, signing root, infrastructure}.

Task-conditional co-failure:
\[
J_{ij}(z)=\Pr(E_i=1,E_j=1\mid do(z),D).
\]

Conditional failure lift:
\[
L_{ij}(z)=\Pr(E_j=1\mid E_i=1,do(z),D)-\Pr(E_j=1\mid do(z),D).
\]

A lineage overlap score is useful for triage but is not itself a probability:
\[
O_{ij}=\frac{\sum_k w_k\,\mathbf{1}[d_{ik}\cap d_{jk}\ne\emptyset]}{\sum_k w_k}.
\]
Weights w_k should reflect empirically measured blast radius, not subjective importance alone.

For bridge B, define net task utility:
\[
U_B=\Delta Q_B-\lambda_c C_{compute}-\lambda_b C_{bandwidth}-\lambda_l C_{latency}-\lambda_v C_{verification}-\lambda_s C_{security}.
\]

For alternate-path recovery:
\[
R_B=Q(\hat c\mid I_{survive},B_{independent})-Q(c_{fallback}\mid I_{survive}),
\]
where both candidates receive identical surviving information and resource budgets. A positive R_B is evidence only for the tested task distribution and fault model.

Caution: pairwise lineage overlap cannot capture higher-order common causes. Include hyperedges for shared anchor corpus, evaluator, policy, cloud account, model registry and supply-chain artifact.