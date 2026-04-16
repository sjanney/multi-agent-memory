# Roadmap

This roadmap describes the planned milestones for Meridian.

## Milestones

### M0 — Repo bootstrap (current)

- publish architecture + protocol docs
- add spec skeletons (OpenAPI, optional proto)
- establish governance and contribution process
- set up CI for documentation/spec hygiene

### M1 — Protocol spec v0.1

- finalize protocol semantics and error model
- define canonical hashing/serialization rules for audit log events
- finalize causal context representation (vector clock vs dotted version vector)
- publish compliance-oriented governance guidance

### M2 — Reference CRDT library (design + tests)

- define CRDT catalog and metadata requirements precisely
- write conformance test vectors for merges (language-agnostic)
- publish Go package API design (no server yet, or minimal)

### M3 — Governance/audit MVP (design + tests)

- define quarantine state machine and policy enforcement points
- publish audit log verification rules and examples
- define policy reason codes and policy attachment points in protocol

