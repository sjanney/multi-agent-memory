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

- **Causal context**: a dotted version vector (DVV) describing what the client has observed.
- **Strong token**: an opaque token issued by the server to support linearizability semantics.

### Causal context transport contract (draft)

Meridian uses a **dotted version vector** for causal context because it preserves a compact causal frontier while still allowing a transport to name a specific event when needed.

Draft shape:

- `summary`: map of `actor_id -> max counter observed`
- `dot` (optional): the specific event being surfaced, as `{ actor_id, counter }`

Transport rules:

- Clients may send only `summary` when they are carrying a causal frontier from earlier reads.
- Servers may include `dot` in `observed_causal_context` or `new_causal_context` when returning the event that advanced the frontier.
- Actor IDs are deployment-defined but must be stable within the namespace where causal ordering is evaluated.
- Counters are monotonically increasing unsigned integers scoped to the actor.

Meridian chooses DVVs over plain vector clocks in this draft because:

- they preserve enough information to talk about a specific event, not just a frontier
- they avoid over-claiming visibility when clients need retry-safe causal reads and writes
- they fit naturally with future precondition and idempotency work without forcing opaque transport blobs

## Operations (conceptual)

These are semantic operations; transports may map them to endpoints or RPCs.

### Get

Retrieve a record by namespace/key.

Inputs:

- `namespace`, `key`
- `consistency`
- `causal_context` (optional; required for causal reads in deployments that enforce dependency visibility)

Outputs:

- `record` (or `not_found`)
- `observed_causal_context` (for causal)
- `audit_receipt` (optional; governance dependent)

If a causal read cannot be served without violating dependency visibility, the server should return `NOT_READY` instead of serving a stale-but-incomplete view.

### Put

Write or update a record.

Inputs:

- `namespace`, `key`
- `crdt`
- `value`
- `preconditions` (optional: compare-and-set / expected context)
- `consistency`
- `causal_context` (required for causal writes)

Outputs:

- `applied_record` (post-merge)
- `new_causal_context`
- `policy_decision` (allow/deny/quarantine + reason codes)

### Query

Search records within a namespace by prefix, tags, or structured filters.

Inputs:

- `namespace`
- `filter` (prefix/tags)
- `consistency`
- `causal_context` (optional)

Outputs:

- `records[]`
- `observed_causal_context`

### Watch (design target)

Stream changes for a namespace/prefix.

Notes:

- Watch semantics depend on consistency level (e.g. causal watch emits in causal order).
- Not required for v0.1.

## Error model (draft)

All transports should provide stable error codes, e.g.:

- `INVALID_ARGUMENT`
- `NOT_FOUND`
- `NOT_READY` (retryable; causal dependencies not yet visible at the serving replica)
- `CONFLICT` (failed preconditions)
- `POLICY_DENIED`
- `QUARANTINED`
- `UNAVAILABLE`

## Examples (draft)

### Causal read succeeds

Client request:

```json
{
  "namespace": "acme/prod",
  "key": "deploy_ready",
  "consistency": "causal",
  "causal_context": {
    "summary": {
      "planner": 7,
      "deployer": 2
    }
  }
}
```

Server response:

```json
{
  "found": true,
  "record": {
    "namespace": "acme/prod",
    "key": "deploy_ready",
    "crdt": "lww-register",
    "value": true
  },
  "observed_causal_context": {
    "summary": {
      "planner": 7,
      "deployer": 3
    },
    "dot": {
      "actor_id": "deployer",
      "counter": 3
    }
  }
}
```

### Causal read returns `NOT_READY`

Client request:

```json
{
  "namespace": "acme/prod",
  "key": "deploy_ready",
  "consistency": "causal",
  "causal_context": {
    "summary": {
      "planner": 9
    }
  }
}
```

Server response:

```json
{
  "error": {
    "code": "NOT_READY",
    "message": "Requested causal dependencies are not yet visible at this replica."
  }
}
```

### Causal write returns a new frontier

```json
{
  "applied": true,
  "record": {
    "namespace": "acme/prod",
    "key": "deploy_ready",
    "crdt": "lww-register",
    "value": true
  },
  "new_causal_context": {
    "summary": {
      "planner": 9,
      "deployer": 4
    },
    "dot": {
      "actor_id": "deployer",
      "counter": 4
    }
  },
  "policy_decision": {
    "decision": "allow"
  }
}
```

## Versioning

- Protocol versions are semver: `vMAJOR.MINOR`.
- Breaking changes bump MAJOR.
- OpenAPI/proto schemas must embed the protocol version they represent.
