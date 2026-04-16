# Protocol (draft)

Meridian defines an API and semantics for **shared memory operations** across many agents with explicit consistency guarantees.

This document is the normative protocol description (draft). The schemas in `spec/` are derived from this document.

## Design principles

- **Explicit consistency**: clients choose eventual/causal/strong per operation.
- **Deterministic resolution**: concurrent writes resolve via CRDT merge rules.
- **Portable**: transport-independent semantics; HTTP/JSON is the initial reference.
- **Auditable**: every decision is attributable and verifiable via an append-only audit log.

## Core concepts

### Namespace

Namespaces scope data, policies, and governance.

Recommended format:

- `org/project/env` (shared scope)
- `org/project/env/agent/<agent_id>` (agent-private scope)

### Record

Each memory entry is a record:

- `namespace`: string
- `key`: string
- `crdt`: CRDT type identifier (see `docs/crdts.md`)
- `value`: typed payload (JSON-compatible for HTTP/JSON)
- `metadata`: tags, sensitivity classification, TTL/expiry, provenance

### Consistency

Each operation declares a `consistency` level:

- `eventual`
- `causal`
- `strong`

See `docs/consistency-model.md`.

### Contexts

Operations may carry context:

- **Causal context**: a vector clock / dotted version vector describing what the client has observed.
- **Strong token**: an opaque token issued by the server to support linearizability semantics.

## Operations (conceptual)

These are semantic operations; transports may map them to endpoints or RPCs.

### Get

Retrieve a record by namespace/key.

Inputs:

- `namespace`, `key`
- `consistency`
- `context` (optional; required for causal reads in some deployments)

Outputs:

- `record` (or `not_found`)
- `observed_context` (for causal)
- `audit_receipt` (optional; governance dependent)

### Put

Write or update a record.

Inputs:

- `namespace`, `key`
- `crdt`
- `value`
- `preconditions` (optional: compare-and-set / expected context)
- `consistency`
- `context` (required for causal writes)

Outputs:

- `applied_record` (post-merge)
- `new_context`
- `policy_decision` (allow/deny/quarantine + reason codes)

### Query

Search records within a namespace by prefix, tags, or structured filters.

Inputs:

- `namespace`
- `filter` (prefix/tags)
- `consistency`
- `context` (optional)

Outputs:

- `records[]`
- `observed_context`

### Watch (design target)

Stream changes for a namespace/prefix.

Notes:

- Watch semantics depend on consistency level (e.g. causal watch emits in causal order).
- Not required for v0.1.

## Error model (draft)

All transports should provide stable error codes, e.g.:

- `INVALID_ARGUMENT`
- `NOT_FOUND`
- `CONFLICT` (failed preconditions)
- `POLICY_DENIED`
- `QUARANTINED`
- `UNAVAILABLE`

## Versioning

- Protocol versions are semver: `vMAJOR.MINOR`.
- Breaking changes bump MAJOR.
- OpenAPI/proto schemas must embed the protocol version they represent.

