# Architecture

## Scope (this repo)

Meridian defines a **consistency contract** for multi-agent shared memory plus a **governance layer** suitable for security-sensitive decisions.

This repository currently publishes the architecture and protocol spec. The Go reference implementation will follow after the spec stabilizes.

## System overview

At a high level, Meridian is a set of interoperable components:

- **Meridian Protocol**: API and semantics for reading/writing shared memory with selectable consistency.
- **Consistency Engine**: enforces ordering/visibility rules (eventual/causal/strong).
- **CRDT Merge Engine**: resolves concurrent writes deterministically.
- **Governance Engine**: policy enforcement, quarantine workflow, and audit logging.
- **Storage Backend**: pluggable persistence (KV store, SQL, object storage, etc.). Not specified initially.

### Data model (conceptual)

Meridian is record-oriented and namespace scoped:

- **Namespace**: hierarchical scope (e.g. `org/project/env/agent`), used for isolation and policy
- **Key**: identifier within a namespace
- **Value**: a typed payload, typically JSON-compatible for the HTTP/JSON variant
- **CRDT type**: merge strategy (e.g. LWW register, OR-Set, MV-Register)
- **Metadata**: tags, sensitivity, TTL/expiry, provenance
- **Version context**: causal context (drafted as a dotted version vector) and/or a strong-consistency token

The protocol specifies semantics for visibility and merge, not a single storage schema.

## Consistency levels (behavioral contract)

- **Eventual**
  - Writes may be applied in different orders across replicas.
  - Conflicts are resolved via CRDT merge.
  - Reads may be stale, but replicas converge.

- **Causal**
  - Reads never observe an effect without also observing its causal predecessors.
  - Clients carry DVV-based causal context; servers use it to ensure safe visibility or return `NOT_READY`.
  - Concurrent writes still merge via CRDTs.

- **Strong**
  - Linearizable reads/writes for keys or key-groups opted into strong consistency.
  - Requires consensus (or an equivalent coordination mechanism) under the hood.
  - Strong is a spec target; implementation details are intentionally deferred.

## Governance layer

Governance is treated as a first-class part of memory consistency:

- **Audit trail**: append-only event log with hash chaining (tamper-evident history)
- **Quarantine**: a state machine for records flagged by policy, humans, or detectors
- **Policy enforcement points**:
  - on write (allow/deny, redact, require attestation)
  - on read (masking, require approvals)
  - on merge (block or quarantine specific merges)

## Threat model (initial)

Meridian aims to reduce:

- stale read hazards (agent decisions based on outdated memory)
- write races (non-deterministic overwrites producing silent corruption)
- persistence of bad memory (malicious/incorrect entries that propagate indefinitely)
- audit gaps (inability to reconstruct who wrote what, when, and under which policy)

Out of scope for v0.1 spec:

- end-to-end encryption of all values
- confidential computing
- perfect identity attribution (depends on deployment)

## Component diagram

```mermaid
flowchart LR
  Client[Agents_or_Clients] -->|Read_Write_Watch| Protocol[Meridian_Protocol]
  Protocol --> Consistency[Consistency_Engine]
  Consistency --> CRDT[CRDT_Merge]
  Consistency --> Governance[Governance_Engine]
  Governance --> Audit[Audit_Log]
  CRDT --> Storage[Storage_Backend]
  Consistency --> Storage
```
