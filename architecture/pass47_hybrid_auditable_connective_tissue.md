# Architecture Note — Pass 47: Hybrid, Auditable Connective Tissue
**Date:** 2026-12-20

## Design decision
The default inter-organ interface is typed, provenance-bearing evidence. Latent transfer is a conditional fast path, not a universal bus.

## Data plane
- Typed claims, evidence spans/IDs, owner, confidence/calibration, timestamp, task and policy epoch.
- Optional latent payload handle with sender/receiver model hashes, adapter hash, tensor schema, precision, dimensions, TTL, byte ceiling, and causal-evaluation status.
- Receiver-requested payload slices; no indiscriminate full-KV broadcast.
- Cache isolation: foreign KV state is ephemeral and cannot silently become persistent receiver memory.

## Control plane
- Version compatibility, capability contract, authorization, rate/size limits, provenance commitment, revocation, audit log, and fallback selection.
- Transport signatures authenticate bytes and origin; they do not certify semantic truth.
- Quarantine an adapter or channel independently from the organ when channel integrity fails.
- Preserve typed-text fallback and safe abstention when a bridge is stale or unstable.

## Routing
Select channel by task-conditioned expected marginal utility, receiver context, evidence novelty, budget, and risk. If the receiver already has the information, do not pay for latent transfer unless it demonstrates another measurable advantage.

## Security and resilience
Treat hidden payloads as untrusted inputs. Test activation injection, cache poisoning, replay, cross-task leakage, version mismatch, numerical instability, and endpoint compromise. Keep the control plane outside the authority of the latent bridge it supervises.
