# Consistency model

Meridian supports three consistency levels for shared memory operations: **eventual**, **causal**, and **strong**.

This document defines the semantics Meridian intends to guarantee, independent of transport and storage implementation.

## Definitions

- **Replica**: a server or shard responsible for storing a subset of namespaces/keys.
- **Record**: a key/value entry with CRDT type and metadata.
- **Visibility**: whether a read can observe a given write.
- **Convergence**: all replicas eventually compute the same record state given the same set of updates.
- **Causal dependency**: a write \(w_2\) depends on \(w_1\) if the actor observed \(w_1\) before producing \(w_2\).

## Eventual consistency

### Eventual guarantees

- **Convergence**: for CRDT-compatible types, replicas converge once communication is restored.
- **No global ordering**: reads may observe writes in different orders.
- **Stale reads allowed**: a read may not see the latest write.

### Eventual intended use

- high-throughput, low-latency memory
- data that is naturally mergeable (sets, counters, registers)

## Causal consistency

### Causal guarantees

- **Causal visibility**: if a client observes \(w_1\) and then performs \(w_2\), any client that observes \(w_2\) must also be able to observe \(w_1\).
- **No “effects without causes”**: reads respect causal dependencies.
- **Concurrent writes merge**: concurrency is expected; CRDT merge resolves it deterministically.

### Mechanism (spec-level)

- Clients carry a **causal context** encoded as a dotted version vector.
- The causal frontier lives in the DVV `summary`; responses may also surface a specific event via `dot`.
- Servers ensure reads are served from a state that is at least as new as the provided context or return `NOT_READY`.

### Causal intended use

- multi-step agent workflows where ordering matters
- situations where stale reads are acceptable but causal anomalies are not

## Strong consistency (linearizability)

### Guarantees

- **Linearizable read/write** for keys (or key-groups) that opt into strong consistency.
- Each operation appears to take effect atomically at some point between invocation and completion.

### Notes

- Strong consistency requires coordination (e.g. consensus) and is a **spec target**.
- The initial release focuses on defining semantics and observability, not prescribing a single consensus mechanism.

### Intended use

- security-sensitive keys
- configuration and governance decisions
- “source of truth” records where anomalies are unacceptable

## Examples (informal)

### Preventing causal anomaly

If agent A reads “tooling_version=2”, then writes “deploy_ready=true”, a causal read of `deploy_ready` must not be able to return `true` while still returning “tooling_version=1”.

### Causal read that is ready

If a client presents a DVV frontier that the serving replica has already incorporated, the read may proceed and return an `observed_causal_context` that is at least as new as the request frontier.

### Causal read that is not ready

If a client presents a DVV frontier whose dependencies are not yet visible at the serving replica, the server must return `NOT_READY` rather than serving a stale-but-incomplete result.
