# Pass 52 — contradictions, negative results and open problems

1. **Transfer is not regeneration.** Distillation can transfer behavior represented by a teacher over queried inputs. It does not prove that an absent rare capability can be recreated.
2. **Data-free is not information-free.** A generator, model prior, public corpus or pseudo-input distribution is an information source. Report it.
3. **Successful benchmark recovery can hide tail loss.** Aggregate accuracy may recover while rare, adversarial, calibrated or safety-critical capabilities do not.
4. **Residual unlearning traces are a security problem.** Reconstructability after purported deletion may mean deletion failed, not that regeneration is possible after true erasure.
5. **Common-mode regeneration risk.** Shared hypernetwork, generator, teacher, codec or dataset may recreate the same defect in all replacement organs.
6. **Model heterogeneity remains difficult.** Output/logit transfer, feature alignment and proxy-data approaches have different compatibility and privacy assumptions.
7. **No universal lower bound is established here.** Information-theoretic impossibility must be tied to an explicit observation model and indistinguishable surviving states, not a loose claim that “information is lost.”
8. **No direct autonomous organ-regeneration evidence.** The literature found here is adjacent federated transfer/distillation, not full Holobiont self-repair.

Open questions:
- Which minimum evidence types preserve rare specialist capabilities?
- How much task coverage is required for reliable distillation?
- Can independent organs reconstruct a capability without a shared teacher or common generator?
- How should confidence intervals be reported for rare capability slices?
- Can a replacement's hidden failure correlations be predicted before reintegration?
- Does peer-assisted reconstruction add value beyond a single learner with the same union of data, outputs and compute?
