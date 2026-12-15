# Pass 54 — contradictions and open problems

## Contradictions / negative results
1. More peer messages do not guarantee reliability; they can spread unsupported claims.
2. Sender confidence is manipulable. Receiver-side scoring helps but moves trust to the receiver's evaluator.
3. The receiver can be overconfident and discard a correct specialist's evidence.
4. Robust graph conditions require connectivity and communication cost; stronger robustness can require denser graphs.
5. Worker-level protection does not protect a faulty aggregator, verifier, policy root or action gateway.
6. A protocol that is efficient for cognitive exchange may be inappropriate for durable commits or external side effects.
7. Agreement can increase while correctness decreases; agreement and truth are separate outcomes.

## Open questions
- Does SAC generalize to long-horizon tool-using organs and multi-modal/latent messages?
- How do graph guarantees change when the adversary can create new nodes, Sybil identities, collude or compromise shared infrastructure?
- Can receiver-side evaluators be diversified without simply multiplying correlated blind spots?
- How can a valid minority specialist claim be preserved while malicious claims are filtered?
- What is the right action when all local evaluators disagree or abstain?
- Can topology adapt without invalidating its assumed F-local fault bound?
- How should the system handle a Byzantine organ that becomes honest after repair, or an honest organ temporarily behaving unreliably?
- What evidence and audit trail are required before quarantine, key rotation and reintegration?
- Can protocol routing remain safe under a compromised protocol selector?
- How do message infection and memory persistence interact across model migration?

## Required corrections
Do not claim SAC makes a Holobiont Byzantine-proof. Its theorem and experiments apply to a declared model, graph condition and threat model. Do not conflate protocol consensus with semantic agreement. Do not treat a signed message as a true message.
