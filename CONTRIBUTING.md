# Contributing

Thanks for your interest in Meridian.

This repo is in a **pre-implementation** phase. Contributions are focused on **spec clarity**, **test vectors**, **schema alignment**, and **governance design**.

## Ways to contribute

- Improve docs under `docs/`
- Propose changes via RFCs in `rfcs/`
- Add conformance test vectors (future milestone)
- Review issues and propose milestone plans

## Development setup (Go)

Prereqs:

- Go 1.22+ (recommended)

Common commands:

- `go test ./...` (once code exists)
- `golangci-lint run` (CI will enforce once added)

Documentation and schema hygiene checks:

- `npx -y markdownlint-cli2 "**/*.md"`
- `npx -y @redocly/cli@latest lint spec/meridian.openapi.yaml`

## RFC process

1. Copy `rfcs/0000-template.md` to `rfcs/NNNN-short-title.md`.
2. Fill out the proposal, including motivation and alternatives.
3. Open a PR.
4. Maintainers will label the RFC and track it in the project board.

## Pull requests

- Keep changes focused and small.
- Prefer adding examples and tests (or test vectors) for semantics changes.
- Update relevant docs and spec skeletons together.

## Code of Conduct

This project follows `CODE_OF_CONDUCT.md`.
