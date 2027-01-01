# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

- Provider client + MCP resources/prompts (honest-limit lane):
  `ProviderClient` for OpenAI-compatible chat completions over a
  caller transport envelope (keys never enter the package; https
  public host or opted-in http loopback only), strict fail-closed
  response parsing, incremental `SseParser` + `chat_stream`
  aggregation (truncated/hostile streams refuse, never partial
  success), and `MockProvider` for local tests. MCP
  `resources/list`, `resources/templates/list`, `resources/read`,
  `prompts/list`, `prompts/get` with capability gating, pagination
  caps/cycle refusal, hostile-URI and argument validation before
  transport, untrusted wrapping, and audit records. Sampling,
  elicitation, resource subscriptions, and prompt completion remain
  unimplemented. 15 tests added (137 total).

- Main integration (ERR-002): merged main de00a2c (v0.1.1, Blood
  0.0.29) into hardening/qc-pass and restored the main differential
  fixes the branch snapshot had lost (chat/policy/mock caps,
  scoped-host https/default-port/no-userinfo pin, strict embedded
  resource/mime/base64, Set-linear pin/conversation matching),
  while keeping the branch audit fixes BLOODSTACK-AI-01..06
  (canonical IPv6 SSRF parsing, localhost-label refusal,
  json_canonical_checked wire refusal, scoped prefix/pointer/
  unicode-separator rules, schema step-budget charging, pin
  name-binding + constant-time compare, length-prefixed policy
  fingerprint v2, exact u64 JSON-RPC ids, request-id exhaustion).
  Where they conflicted, the stricter main rule won (host
  pre-approval still pins the default https port). CI keeps the
  branch SHA-pinned checkout on ubuntu-24.04 with the main Blood
  0.0.29 installer. 122 tests green on Blood 0.0.29.

## [0.1.1] - 2027-01-01

### Changed

- Workspace toolchain pin moved from Blood 0.0.28 to Blood 0.0.29; package patch version bumped for the 0.0.29 retest. SHA256SUMS regenerated (workflow file excluded; it is landed separately).

## [0.1.0] - 2026-12-31

- SSRF fetcher-contract fix (ai/mcp): `valid_resource_uri` (and
  image URLs through it) now refuses internal/reserved namespaces
  (`.local`, `.internal`, `.home.arpa`, `.onion`, ...) and names
  embedding a private IPv4 address (`127.0.0.1.nip.io`,
  `127-0-0-1.sslip.io`), which previously passed as public https.
  New `valid_resolved_address` / `fetcher_hop_ok` /
  `valid_redirect_hop` (+ `MAX_FETCH_REDIRECT_HOPS`) give fetchers
  the DNS-rebinding/redirect contract: every hop's resolved
  addresses must all be canonical public literals (empty/mixed
  refuses, IP-literal hosts must resolve to themselves), redirects
  are revalidated with no http downgrade or scheme-relative
  target, capped at 5 hops; connect to a validated address,
  never re-resolve. 3 differential tests added (116 total).

- Differential residual fix (MCP/chat, breaking where noted):
  scoped-host pre-approval now pins https + default port + no
  userinfo (http, `:8443`, and credential-bearing URLs downgrade
  to fresh approval); a JSON-RPC response carrying
  `method`/`params` or a batch array never satisfies a pending
  id; embedded `resource` content is strictly shaped (safe URI,
  token mimeType, exactly one of text/blob, text counts against
  the result-text cap) so it cannot bypass the `resource_link`
  public-https rule, image/audio require canonical base64 and
  token mime types (no `image/svg+xml`), and resource-link
  display fields are capped/control-free; tool descriptions and
  server name/version are stored display-escaped and capped
  (titles 1024, identity 256, descriptor/initialize 131072
  bytes); chat image URLs use the strict resource-URI judgement
  (path controls refused), tool-call ids and approval nonces
  refuse controls, untrusted chat imports lose their speaker
  name, and conversation/pin/tool matching is Set/Map-linear
  instead of quadratic (51k tool-call ids previously timed out
  at 30s); schema/pin error text is escaped and size-capped.
  12 named differential regression tests added (113 total).

- API4 cap fix (chat/policy/mock): conversations capped at 1000
  messages / 256 parts / 256 KiB text / 256-byte tool-call ids /
  8 KiB https image URLs / 8 MiB per message and conversation,
  refused before the quadratic tool-call-id scan; policy name
  lists capped at 10000 valid names, scoped rules at 256 with
  capped fields, fingerprint sorting and scoped-pointer coverage
  no longer quadratic (sort + binary search), oversized policies
  deny in `decide` even without `validate_policy`; `MockServer`
  routes/needles/responses/requests/recorded log capped, empty
  needles refused. Three negative regression tests added
  (94 total).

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
