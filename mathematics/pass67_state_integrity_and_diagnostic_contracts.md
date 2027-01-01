# Mathematical formulation — Pass 67
Let the persistent collective state at time t be S_t, composed of atomic claims c_j and dependency edges. Each claim carries source lineage P_j, scope G_j, valid-time interval V_j, status z_j and confidence q_j.

Separate:
- T1 evidence verification: precision/recall of identifying unsupported, stale, duplicated or contradicted claims;
- T2 state reconstruction: weighted fidelity between reconstructed S_hat_t and independently adjudicated reference S*_t, including dependencies and unresolved conflicts;
- T3 task resolution: correctness/utility on the current query;
- T4 temporal integrity: downstream utility across future queries that reuse S_t.

A diagnostic contract for mechanism m is (V_m, R_m), where V_m defines a violation and R_m defines authoritative records. Given observed records O, return:
D_m(O) ∈ {supported, ruled_out, unknown}.
If O' is a strict subset of O, evidence monotonicity requires that a supported/ruled_out verdict may become unknown, but must not flip to its opposite.

A selective clarification policy π(e) acts on communication edge e when expected reduction in downstream loss exceeds clarification cost:
E[ΔL | signals_e] > λ_c C_e + λ_l Latency_e + λ_p PrivacyRisk_e.
Evaluate calibration and false-positive cost; do not assume the model's confidence is calibrated.

Overall state integrity must be reported as a vector (T1,T2,T3,T4), not collapsed into one score. Report uncertainty intervals and cost.
