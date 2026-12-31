# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

### Fixed (fuzz/probe sweep, breaking where noted)

- 16 seeded fuzz properties (`fuzz_tests.blood`) over the json,
  schema, and mcp layers, swept clean over seeds 0-511; the former
  probe suite is inverted into regression tests pinning the fixed
  behaviour.
- `UntrustedText.delimited()` header fields percent-encode `%`,
  `<`, and `>` (breaking: delimited output changes for fields
  containing those characters). A field ending in `>` previously
  re-formed an extra `>>>` against the header's closing marker.
- UTF-8 boundary traps on untrusted Unicode: JSON literal parsing
  (`t😀`), scoped-host scheme detection, and RPC error-message
  truncation now compare/truncate on character boundaries.
  `escape_for_display` emits the actual `\u{...}` codepoint instead
  of a literal `\u{fmt}` placeholder for every forbidden character.
- `json_canonical` and `json_has_duplicate_keys` are iterative
  (50k-deep constructed values no longer SIGSEGV; canonical output
  accumulation is linear instead of quadratic). `json_equal`,
  schema lint, and validation fail closed past
  `MAX_JSON_TRAVERSE_DEPTH` (256) of constructed nesting
  (breaking only for constructed values deeper than any parsed
  document can be).

### Security (AI/MCP boundary, breaking)

- Descriptor pins v2 over the full tool descriptor + server
  fingerprint (description/annotation/outputSchema/instructions
  rug-pulls refused); first pin requires out-of-band fingerprint
  confirmation (`pin_current_tools(fingerprint)`,
  `pin_current_descriptors(fingerprint)`); optional HMAC pin MACs.
- Argument-scoped pre-approval (JSON-pointer path/host/bytes/
  descriptor binding), policy expiry and max-calls, nonce replay
  refusal, domain-separated approval digest, append-only audit log.
  Destructive/open-world/unannotated tools always need fresh
  approval; unlisted tools need explicit break-glass to pre-approve.
- Strict tool-result parsing, `outputSchema` validation of
  `structuredContent`, `UntrustedText` provenance/delimiting,
  outcome-unknown retry blocking, idempotency keys,
  `tools/list_changed` invalidation, cursor-cycle refusal,
  response/text caps, transport-deadline accounting.
- Whole-schema preflight lint (unvisited branches, empty/permissive
  schemas opt-in only), validation step budget + error cap, exact
  decimal number comparison, non-finite numbers refused.
- Chat: untrusted-by-default import (system/tool downgrade),
  trusted-import conversation validation, image URL allow-list,
  fallible serialization (`message_to_json`/`messages_to_json`
  return `Result`), tool-name charset validation.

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
