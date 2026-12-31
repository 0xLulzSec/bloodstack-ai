# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

- Library shape for registry listing (bloodbank): removed `entry` from the
  library manifest, declared `caps: []` (smallest true set; see manifest),
  moved the example program to the `examples/` workspace member, and pinned
  the toolchain in `workspace.blood`.

## [0.1.0] - 2026-12-31

### Added

- MCP JSON-RPC client core over a caller-supplied transport closure:
  `initialize` with protocol-version negotiation, `ping`,
  paginated `tools/list`, and `tools/call`.
- JSON Schema validation (documented subset, fails closed on
  unsupported keywords) and SHA-256 schema pinning with
  added/removed/changed detection.
- Approval gate for tool calls: deny/require/allow lists,
  require-approval default, approver bound to canonical arguments
  and their digest; denied calls send nothing.
- Provider-agnostic chat message types with neutral JSON
  round-trip and token usage accounting.
- Eval harness with exact/contains/not_contains/starts_with/
  json_equal modes, custom scorers, and basis-point pass rates.
- Strict JSON parser and canonical encoder; scripted `MockServer`
  transport for tests.

Tested with Blood toolchain 0.0.28.
