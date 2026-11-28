# Falsification Framework — Pass 43: Distributed Control

## Claims under test

### Claim A: a replaceable Speaker preserves operational continuity
**Falsified if:** coordinator replacement loses committed state, permits stale writes, duplicates external effects, or silently accepts an uncommitted branch.

### Claim B: parliamentary LLM consensus is sufficient for authoritative control
**Falsified if:** LLM-only voting stalls, forks, or commits conflicting membership/policy state under benign delays or a single crash. Existing scalar-consensus evidence already makes this a high-risk hypothesis.

### Claim C: a decentralized federation can safely act during partitions
**Falsified if:** the system accepts conflicting irreversible effects from different partitions. If the system refuses minority writes, this is not a failure; it is the declared safety/availability policy.

### Claim D: web-of-trust membership implies reliable organs
**Falsified if:** an authenticated, alive, but malicious or semantically unreliable organ is admitted and its claims are treated as true without independent validation.

### Claim E: cryptographic trace auditing is sufficient
**Falsified if:** a validly signed false claim or malicious but authorized action passes semantic/effect validation. Cryptographic trace integrity is necessary but not sufficient.

## Decision rules

1. If a simple single coordinator plus durable event log and warm standby matches the replicated control plane under realistic failure injection, prefer the simpler architecture.
2. If a Raft-like control plane adds latency/complexity without reducing conflicting commits, stale writes, or state loss under the target failure model, do not include it in the minimum design.
3. If the application needs writes from both sides of a partition, weaken consistency explicitly or constrain those writes to commutative/non-authoritative state; do not claim linearizable global state.
4. If LLM-only election performs poorly on protocol safety, remove it from the authority path; LLMs can still propose candidates and reason about evidence.
5. If a “continuity” metric is fully explained by restoring a snapshot or log, narrow the claim to operational recovery rather than persistent identity or consciousness.
6. If signed provenance does not reduce semantic poisoning without an independent validator, do not treat signatures as truth labels.

## Strongest falsifier of the distinctive claim

If a conventional replicated database/log, task queue, capability router, and ordinary specialist agents achieve the same safety, recovery, task utility, and cost as the Holobiont, then the distinctive claim that the organism-inspired federation creates a qualitatively new form of continuity is not supported. The project may still be a useful synthesis, but novelty must be narrowed to the measured contribution.
