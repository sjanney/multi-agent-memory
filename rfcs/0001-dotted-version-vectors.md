# RFC: Use dotted version vectors for causal context

## Summary

Meridian should use **dotted version vectors (DVVs)** as the draft causal-context model for protocol transports instead of leaving causal context as an opaque placeholder or standardizing on plain vector clocks.

## Motivation

Epic `#2` needs a causal-context contract that is precise enough for clients and servers to exchange causal frontiers without inventing incompatible local encodings.

Plain vector clocks are good at describing a frontier, but they do not naturally carry the identity of a specific event that advanced that frontier. Meridian needs that extra precision because:

- causal reads must fail with `NOT_READY` rather than silently serving incomplete dependency views
- future retry-safe writes and preconditions need a portable way to talk about the event just observed or just written
- OpenAPI and proto should expose a structured contract instead of opaque blobs

## Proposal

Represent `CausalContext` as:

- `summary`: a map from stable `actor_id` to the highest counter observed for that actor
- `dot` (optional): a single event `{ actor_id, counter }` when the transport needs to identify the specific event being returned

Transport expectations:

- requests may omit `dot` and carry only the causal frontier in `summary`
- responses may include `dot` to indicate the event that advanced the frontier
- counters are monotonically increasing unsigned integers scoped to the actor

Meridian should use this structured contract consistently in:

- `docs/protocol.md`
- `docs/consistency-model.md`
- `spec/meridian.openapi.yaml`
- `spec/meridian.proto`

## Alternatives considered

### Plain vector clocks

Pros:

- simpler to explain
- widely recognized

Cons:

- describe only a frontier, not a concrete event
- force extra protocol rules later when a response needs to identify the write that advanced the context
- make preconditions and retry semantics harder to express cleanly

### Opaque transport blobs

Pros:

- easiest short-term schema shape

Cons:

- pushes important interoperability decisions onto every implementation
- makes examples, validation, and cross-language tooling weaker
- hides the causal model right when the spec needs to make it explicit

## Backwards compatibility

This is a draft-spec refinement, not a released compatibility break. It replaces placeholders before Meridian publishes a stable v0.1 transport contract.

## Security and privacy considerations

DVVs expose actor identifiers and counters, so deployments should treat actor naming as part of their trust and privacy model. The structure does not expose payload data, but it does reveal causal relationships between writes.

## Open questions

- Whether `dot` should remain optional in all responses or become required for write responses in a later protocol revision
- Whether actor identifiers need extra normalization constraints beyond “stable within the evaluated namespace”
