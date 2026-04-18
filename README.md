# multi-agent-memory

[![CI](https://github.com/sjanney/multi-agent-memory/actions/workflows/ci.yml/badge.svg)](https://github.com/sjanney/multi-agent-memory/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

`multi-agent-memory` is the home of **Meridian**, an open-source consistency layer for multi-agent shared memory.

Meridian defines a protocol and reference design that makes concurrent reads and writes safer, more auditable, and easier to reason about across many agents.

It provides:

- **Consistency levels**: eventual, causal, strong (specified semantics)
- **CRDT-based conflict resolution** for concurrent writes
- **Governance**: cryptographic audit trails + quarantine workflows for security-sensitive memory

## Project status

This repository is currently **pre-implementation**.

- **Spec**: drafting toward `v0.1`
- **Reference implementation**: not started; Go is the planned first implementation language
- **Current focus**: architecture, protocol semantics, governance model, and schema scaffolding

## Why Meridian

Multi-agent systems fail when agents act on inconsistent views of shared state: writes race, reads go stale, conflicts resolve ad-hoc, and “bad memory” persists across sessions.

Meridian provides a principled, testable contract for memory operations, plus governance primitives needed for enterprise sign-off.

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
