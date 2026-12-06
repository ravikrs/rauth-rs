# rauth-rs

An OAuth 2.0 / OpenID Connect provider in Rust, built by a software factory.

## Product

The provider itself: architecture now, later setup, configuration and conformance results.

- [ADR-001 — Architecture](product/adr-001-architecture.md): contexts, deployables, scaling model,
  tenancy, crate layout, persistence, administration.

## Factory

How rauth-rs is built: agents write specs, tests and code; the author approves and merges.

- [ADR-002 — The factory loop](factory/adr-002-factory-loop.md): spec gate, agent roles, frozen
  acceptance tests, merge gate, conformance oracle.

## Reference

- `reference/README.md` (repository root): the reference survey (Rust and Go).
