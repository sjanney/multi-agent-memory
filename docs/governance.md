# Governance (draft)

Meridian includes governance primitives for memory that influences security-sensitive decisions.

Governance is designed to be *deployment-configurable* while preserving a portable audit and quarantine model.

## Goals

- Make memory **tamper-evident** via cryptographic audit trails.
- Provide **policy enforcement points** for reads/writes/merges.
- Prevent propagation of suspicious memory via **quarantine**.
- Support enterprise workflows without coupling the core protocol to a single vendor.

## Audit trail (design)

Meridian defines a logical event log of all meaningful actions:

### MemoryEvent (conceptual schema)

- `event_id`: unique identifier
- `timestamp`: server time (and optional client time)
- `actor`: identity claims (agent, user, service)
- `action`: read/write/query/quarantine/approve/reject
- `namespace`, `key`
- `decision`: allow/deny/quarantine
- `reason_codes[]`: stable policy reasons
- `prev_hash`: hash of previous event in the log (per log stream)
- `hash`: hash of this event (covers all fields)
- `signatures[]` (optional): issuer signatures for attestations

### Hash chaining

- Events are chained via `prev_hash` → `hash` to create a tamper-evident sequence.
- Deployments may choose log granularity:
  - global log
  - per-namespace log
  - per-key log

## Quarantine

Quarantine is a state machine controlling record visibility and mutation:

### States (draft)

- `active`: normal operation
- `quarantined`: hidden or restricted; requires review/attestation
- `approved`: explicitly released back to active
- `rejected`: blocked; may remain for audit/replay
- `expired`: TTL-driven removal (subject to audit retention)

### Triggers

- policy rule (e.g. “high-risk namespace requires attestation”)
- anomaly detector / heuristic
- manual action

### Read behavior (draft)

When a record is quarantined:

- eventual reads may omit it entirely (or return masked metadata)
- causal reads may require a client to supply an “allow_quarantined” override token
- strong reads should return an explicit `QUARANTINED` error unless the reader is authorized

## Policy enforcement points

Policies can apply to:

- **Write**: allow/deny/quarantine/redact/require attestation
- **Read**: allow/mask/require approvals
- **Merge**: deny or quarantine merges that combine incompatible sensitivity classes

Policy inputs typically include:

- namespace/key
- metadata (tags/sensitivity)
- actor claims
- operation type and requested consistency level

