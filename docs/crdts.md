# CRDTs and conflict resolution

Meridian uses **Conflict-free Replicated Data Types (CRDTs)** to resolve concurrent updates deterministically.

This document describes the CRDT catalog Meridian expects to support and the metadata required to merge safely.

## Principles

- **Merge must be deterministic** and associative/commutative/idempotent as required by the chosen CRDT.
- **Metadata is part of the value**: timestamps, dots, tombstones, and actor IDs are first-class.
- **Schema drives CRDT choice**: each record declares its CRDT type.

## CRDT catalog (draft)

### Registers

- **LWW-Register** (Last-Writer-Wins)
  - **Use**: simple fields where overwrite is acceptable.
  - **Merge**: pick the value with the greatest \((timestamp, actor_id)\) tuple.
  - **Risk**: can drop concurrent updates.

- **MV-Register** (Multi-value)
  - **Use**: preserve concurrent writes for later reconciliation.
  - **Merge**: union of concurrent versions; collapse when a later write causally dominates.

### Sets

- **G-Set** (grow-only)
  - **Use**: append-only membership.

- **OR-Set** (Observed-Remove)
  - **Use**: add/remove with concurrency safety.
  - **Merge**: union add-tokens; removes cancel specific observed tokens.

### Maps

- **OR-Map**
  - **Use**: structured objects where fields are CRDTs themselves.
  - **Merge**: per-field merge using nested CRDT rules.

### Logs / lists (design target)

- **RGA / LSEQ**-style sequence CRDTs
  - **Use**: ordered sequences (chat-like memory, event streams).
  - **Note**: complex; may be post-v0.1.

## Required metadata (draft)

To merge safely, updates should carry:

- `actor_id`: stable identifier for the writer
- `logical_time`: Lamport clock or dot component
- `wall_time` (optional): for LWW only; never the sole ordering source without tie-breakers
- `causal_context`: used to detect dominance vs concurrency

## Tombstones and compaction

Some CRDTs require tombstones (e.g. OR-Set). The spec will define:

- when tombstones can be compacted (based on causal stability / “seen by all”)
- how TTL interacts with CRDT semantics

