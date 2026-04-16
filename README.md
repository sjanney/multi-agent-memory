# Meridian: multi-agent shared memory consistency

Meridian is an open-source **consistency layer for multi-agent shared memory**.

It defines a protocol (think: “HTTP for agent memory”) that makes concurrent reads/writes safe and auditable across many agents by providing:

- **Consistency levels**: eventual, causal, strong (specified semantics)
- **CRDT-based conflict resolution** for concurrent writes
- **Governance**: cryptographic audit trails + quarantine workflows for security-sensitive memory

This repository is currently **pre-implementation**: we are publishing the architecture, protocol spec, and governance model first, then building a reference implementation in Go.

## Why Meridian

Multi-agent systems fail when agents act on inconsistent views of shared state: writes race, reads go stale, conflicts resolve ad-hoc, and “bad memory” persists across sessions.

Meridian provides a principled, testable contract for memory operations, plus governance primitives needed for enterprise sign-off.

## Project status

- **Spec**: drafting (v0.1 target)
- **Reference implementation**: not started (Go planned)
- **Security/governance**: design in progress

## Documentation

- [`docs/architecture.md`](docs/architecture.md)
- [`docs/protocol.md`](docs/protocol.md)
- [`docs/consistency-model.md`](docs/consistency-model.md)
- [`docs/crdts.md`](docs/crdts.md)
- [`docs/governance.md`](docs/governance.md)
- [`docs/security.md`](docs/security.md)
- [`docs/roadmap.md`](docs/roadmap.md)

## Repository layout (today)

- `docs/`: architecture and spec documents
- `spec/`: OpenAPI/protobuf schema skeletons
- `rfcs/`: design proposals (RFCs)
- `cmd/`, `internal/`: reserved for the upcoming Go reference implementation

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). For security issues, see [`SECURITY.md`](SECURITY.md).

## License

Apache-2.0. See [`LICENSE`](LICENSE).

