# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

- Audit hardening BLOODSTACK-AI-01..06 (2026-12-31): canonical
  binary IPv6 SSRF parsing shared by image-URL, scoped-host, and
  `resource_link` checks (mapped/NAT64/6to4/CGNAT/hex/octal and
  any `localhost` label, `.local`/`.internal` refuse; ports and
  URL controls checked everywhere); constructed invalid JSON
  numbers can no longer inject canonical/wire text
  (`json_canonical_checked`, empty wire on refusal, empty pin
  digest); scoped path prefix `/`, unicode separators, and bad
  JSON-pointer escapes refuse, array pointers resolve; schema
  step budget charges quadratic scans and conversation/eval
  aggregates are capped; schema/descriptor pin digests bind the
  pin name (legacy schema pins must be re-pinned), MAC/digest
  comparison is constant-time, delimited untrusted fields are
  injective and literal `\\x0a` no longer forges a newline;
  JSON-RPC ids compare exactly as u64, request-id exhaustion and
  approval expiry saturate/refuse instead of trapping, policy
  fingerprints are length-prefixed (v2), and data-URI base64
  padding is canonical. CI actions are SHA-pinned on
  ubuntu-24.04 with Blood 0.0.28 checksum verification.

- Audit/cap fix (API4 residual): audit record fields are
  size-capped (event 64, tool/digest 128, detail 1024 bytes,
  truncated with a marker) so `max_audit_records` bounds the
  log's total size; malformed post-send `tools/call` results
  are audited as `call_outcome_unknown`; a full audit log
  refuses unaudited pinning and unaudited outcome-unknown
  acknowledgement, and `call_tool_timed` reserves the deadline
  record up front; `tools/list` `nextCursor` is capped at
  8192 bytes. Scoped-path decoding is strict in round 1 and
  tolerant in later rounds, so a legal literal-`%` filename
  (`/data/100%25.txt`) passes while traversal hidden beside a
  malformed later escape still refuses.
- Audit fix (2026-12-31 report): MCP scoped-path traversal now
  refuses a malformed percent escape in the first decode round
  (later rounds decode valid escapes around malformed ones, so
  `/data/%252e%252e/secret%25x` still resolves to `..`) and
  raw/decoded NUL/control
  bytes; `require_scoped` covers every argument leaf, so a
  nested sibling beside the scoped pointer downgrades to human
  approval; SSRF host classification covers CGNAT
  100.64.0.0/10, benchmarking/documentation/reserved IPv4,
  non-global IPv6 (`fd00:ec2::254`, mapped/NAT64/link-local),
  and non-canonical IP spellings (`127.1`, `2130706433`,
  octal/hex), and `resource_link` requires a public https host
  without userinfo; `outcome_unknown` is set for every
  post-send failure except a well-formed RPC error (parse
  failures included, an RPC message containing "exceeds"
  excluded); `call_tool_timed` charges only transport time
  against `transport_deadline_ms`, never human approval wait.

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
- `policy_usage` table capped (`ClientConfig.max_policy_usage_entries`,
  default 10000; 0 refuses every new `max_calls` pre-approval): a
  full table downgrades a new pre-approval to fresh human approval,
  never evicts (eviction would reset a budget) and never grows
  without bound under distinct policies; existing entries keep
  counting.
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
