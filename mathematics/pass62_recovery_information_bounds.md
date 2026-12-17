# Mathematics — Pass 62: Recovery Information Bounds

Let:
- Z = target capability-relevant state before organ failure;
- S = all information accessible to recovery after failure;
- P = public task priors and generic pretrained knowledge;
- A = recovery algorithm with compute budget C and interaction budget E;
- D* = sealed target evaluation distribution.

Define functional recovery:
F(A,S;D*) = E_(x,y)~D*[m(g_A(S),x,y)].
Always report this beside exact parameter distance; parameter equality is neither necessary nor sufficient for functional recovery.

## Information accounting
The idealized uncertainty remaining about target behavior after observing recovery evidence is H(Z|S,P). If the task requires instance-specific details absent from S and P, no recovery procedure can infer them reliably merely by increasing model complexity. For a finite target variable Z with |Z| states, Fano-style bounds relate probability of reconstruction error to conditional entropy H(Z|S,P) and log(|Z|-1). This is only an abstraction: neural capabilities are distributed, task-dependent and not naturally a single finite label.

Estimate I(Z;S|P) where feasible, but do not treat a learned probe's failure as proof that mutual information is zero. Use intervention-based leakage tests, artifact census and blind behavior evaluation.

## Recovery attribution
Partition accessible information:
S = S_backup ∪ S_external ∪ S_peer ∪ S_generator ∪ S_trace ∪ S_environment.
These sets can overlap and must be versioned; do not double-count shared lineage. Use factorial ablations to estimate marginal contributions and interactions.

For capability score Q, define peer contribution:
Δ_peer = Q(S_all) - Q(S_all \ S_peer).
Also compare against compute-matched best-peer, prior-only, fresh-retrain and explicit-memory baselines. A positive Δ_peer alone is not enough: require that the gain survives removal of target-specific traces and is not explained by an unrecognized backup.

## Security/common-mode term
Let G be a shared generator/bridge/memory root. If G is both required for regeneration and a common dependency of multiple donors, its compromise may create correlated failure. Track joint failure P(F_i ∩ F_j), conditional failure P(F_j|F_i), and recovery success conditional on G compromised. Independence must be measured, not assumed.

## Cost-adjusted recovery utility
U_recovery = ΔQ - λ_C C - λ_L L - λ_B B - λ_R R,
where C=compute, L=latency, B=communication bandwidth, R=security/reliability risk, and λ terms are preregistered shadow prices. Compare to warm standby and retraining baselines. This is an evaluation objective, not a universal scalar law.
