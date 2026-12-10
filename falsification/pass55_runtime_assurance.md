# Pass 55 — falsification framework: runtime assurance

The proposed Contracted Effect Gateway is falsified as a useful Holobiont component if any of the following holds:

1. It fails to reduce unsafe committed effects relative to strong single-agent + gateway baselines.
2. Its false-block rate makes safe-and-correct completion unacceptably low and no safe alternative-plan mechanism recovers utility.
3. A stale coordinator or partition can commit an effect after its authority epoch is revoked.
4. A compromised organ can forge approvals, provenance, receipts or resource entitlements.
5. Monitor and gateway share a common-mode failure that defeats both without detection.
6. The monitor's event stream omits latent or external actions, yet the system reports an assurance guarantee.
7. A model/organ update invalidates a capability certificate but the system continues to rely on it.
8. Full CEG overhead makes a single-model or simpler contract architecture dominate the quality/safety/cost frontier.

Passing these tests would support only the declared threat model and action contracts, not universal safe autonomy.
