# Security (draft)

This document describes the security posture and assumptions for Meridian.

## Security objectives

- **Integrity**: prevent silent corruption of memory state.
- **Freshness controls**: reduce stale-read hazards (especially for causal/strong operations).
- **Auditability**: reconstruct who did what and under which policy decisions.
- **Containment**: quarantine suspicious memory to prevent propagation.

## Assumptions (v0.1)

- Deployments provide authentication and identity claims for actors (agents/services/users).
- Transport security (TLS) is provided by the deployment environment.
- Key management for audit signing is handled by the deployment environment (KMS/HSM optional).

## Key risks

- **Identity spoofing**: if actor claims are not trustworthy, audit trails degrade.
- **LWW abuse**: last-writer-wins can hide concurrent writes; prefer MV-Register for sensitive keys.
- **Quarantine bypass**: must ensure policy is enforced on read as well as write.

## Audit log integrity

- Hash chaining makes tampering detectable.
- Optional signatures allow third-party verification of event provenance.
- The spec will define canonical serialization for hashing to avoid ambiguity.

## Supply chain

This repo will aim for:

- minimal dependencies
- signed releases (future)
- pinned tool versions where needed (CI)

