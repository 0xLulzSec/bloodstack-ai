# bloodstack-ai

The AI layer in **pure Blood Lang**: an MCP (Model Context Protocol)
JSON-RPC client core (tools, resources, prompts), JSON Schema
validation and schema pinning, an approval gate for tool calls,
provider-agnostic chat message types, an OpenAI-compatible provider
client with SSE streaming, and an eval harness. No dependencies, no
network or process I/O of its own — the caller supplies the transport
closure, so every piece is testable against a local mock.

## Install

No release tag exists yet for this package (local development version 0.1.1), so there is no pinned `blood pkg add github:…@vX.Y.Z` install to copy today. Clone the repository next to your project and vendor it as a path dependency in `package.blood`:

```blood
Dep { name: "bloodstack_ai", source: .Path { path: "../bloodstack-ai" }, caps: [] }
```

Path dependencies must be workspace members: put a `workspace.blood`
at the common ancestor of your project and the clone, declaring both
(a bare `../bloodstack-ai` path dependency without it is refused by the
toolchain):

```blood
Workspace {
    members: ["app", "bloodstack-ai"]
    toolchain: "0.0.29"
}
```

That is, `app/` (your project; replace `app` with its directory name)
sits next to `bloodstack-ai/` under that ancestor, and the `Dep` above goes in
`app/package.blood`. If your layout differs, adjust the member names
and the `Dep` path together so both still resolve to workspace members.

## MCP client

Transport is a closure: send one JSON-RPC message as text, return
the one response message as text (`""` for notifications). Wire it
to newline-delimited stdio, an HTTP POST body, or `MockServer` in
tests. The transport must return the response matching the request,
skipping any server notifications in between.

```blood
namespace app

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    // In real use, `send` writes to the MCP server and reads its reply.
    let mock = bloodstack_ai.MockServer.new([
        ("\"method\":\"notifications/initialized\"", ""),
        ("\"method\":\"initialize\"",
         "{\"jsonrpc\":\"2.0\",\"id\":1,\"result\":{\"protocolVersion\":\"2025-06-18\",\"capabilities\":{},\"serverInfo\":{\"name\":\"srv\",\"version\":\"1\"}}}"),
        ("\"method\":\"tools/list\"",
         "{\"jsonrpc\":\"2.0\",\"id\":2,\"result\":{\"tools\":[{\"name\":\"add\",\"description\":\"Add\",\"inputSchema\":{\"type\":\"object\",\"properties\":{\"a\":{\"type\":\"integer\"},\"b\":{\"type\":\"integer\"}},\"required\":[\"a\",\"b\"],\"additionalProperties\":false}}]}}"),
        ("\"method\":\"tools/call\"",
         "{\"jsonrpc\":\"2.0\",\"id\":3,\"result\":{\"content\":[{\"type\":\"text\",\"text\":\"42\"}],\"isError\":false}}"),
    ])
    let client = bloodstack_ai.Client.new(bloodstack_ai.ClientConfig {})
    match client.initialize({ req => mock.handle(req) }) {
        .Ok(info) => std.sys.Stdio.write_out("connected: ${info.name}\n")?,
        .Err(m) => std.sys.Stdio.write_out("error: ${m}\n")?,
    }
    let _ = client.list_tools({ req => mock.handle(req) })
    let result = client.call_tool(
        { req => mock.handle(req) },
        bloodstack_ai.policy_require_approval(),
        "add",
        "{\"a\":40,\"b\":2}",
        { _req => true },   // your human-approval prompt goes here
    )
    match result {
        .Ok(r) => std.sys.Stdio.write_out("result: ${r.text}\n")?,
        .Err(m) => std.sys.Stdio.write_out("error: ${m}\n")?,
    }
}
```

Operations:

- `Client.initialize(transport)` — negotiates the protocol version
  (accepts `2025-06-18`, `2025-03-26`, `2024-11-05`; anything else
  is refused), records `ServerInfo` (name, version, capabilities as
  canonical JSON, instructions), then sends
  `notifications/initialized`.
- `Client.list_tools(transport)` — `tools/list` with cursor
  pagination (`max_pages` / `max_tools` caps in `ClientConfig`).
  Duplicate names, missing or non-object `inputSchema`, and repeated
  cursors are refused. Each `Tool` keeps its `input_schema`,
  optional `output_schema`, description, and annotations.
- `Client.call_tool(transport, policy, name, arguments_json, approver)`
  — see the gate order below. Returns `ToolResult { is_error, text,
  content_json, structured_json, raw_json }`. A tool-level error
  (`isError: true`) is a normal result for the model to see, not a
  client failure; JSON-RPC errors, id mismatches, and malformed
  responses are `Err` with the code and message.
- `Client.ping(transport)`, plus pure envelope helpers
  `build_request`, `build_notification`, `parse_response` for custom
  transports.
- `Client.list_resources(transport)`,
  `Client.list_resource_templates(transport)`, and
  `Client.read_resource(transport, uri)` — capability-gated (the
  server must have advertised `resources`), cursor-paginated with
  duplicate/cycle refusal, hostile URIs (private https, script/data
  schemes, cleartext http, credential-bearing authorities) refused,
  contents exactly one of text/blob with canonical base64, content
  URI must match the request, text wrapped as `UntrustedText`, and
  every read audited. `notify_resources_list_changed()` blocks
  reads until a re-list.
- `Client.list_prompts(transport)` and
  `Client.get_prompt(transport, name, arguments_json)` —
  capability-gated, the prompt must have been listed first,
  required arguments enforced and unknown/non-string arguments
  refused before the transport is touched, prompt messages keep
  only `user`/`assistant` roles (a server prompt is never a system
  instruction), content shapes checked strictly, text wrapped as
  `UntrustedText`, and every get audited.

`call_tool` fails closed, in this order, and touches the transport
only at the end: client initialized → tool known from `tools/list`
(unless `allow_unlisted_tools` is set) → arguments parse as a JSON
object → arguments validate against the advertised input schema →
approval policy → approver closure when required. A denied,
unapproved, unknown, or schema-invalid call sends nothing.

## Approval gate

`ApprovalPolicy { mode, allow, deny, require }` with constructors
`policy_require_approval()` (default posture),
`policy_allow_list(names)`, `policy_deny_all()`, and
`policy_allow_all()` (no human in the loop; use only for tools you
would run unattended). Precedence: `deny` list wins over
everything, then `deny_all`, then `require` (always ask, even under
`allow_all`), then the mode; `allow` exempts tools from asking
under `require_approval`. Unknown modes deny. Name lists are capped
at 10000 valid tool names and scoped rules at 256 with capped
pointer/prefix/host/digest fields (`validate_policy` refuses,
`decide` denies oversized policies even without validation).

When approval is required, your approver closure receives an
`ApprovalRequest { tool_name, description, arguments_json,
arguments_digest, schema_digest }` — canonical arguments plus their
SHA-256, so a yes is bound to these exact arguments and this exact
schema, not to the tool in general. Return `false` to refuse;
nothing is sent.

## Schema validation and pinning

`validate(value, schema)` / `validate_json(value_json, schema_json)`
return a `Validation { ok, errors }` collecting every problem with
`$`-paths. Supported assertions: `type` (one name or an array,
`integer` checked by value), `enum`, `const`, `properties`,
`required`, `additionalProperties` (boolean or schema), `items`,
`minItems`/`maxItems`, `minLength`/`maxLength` (characters),
`minimum`/`maximum`/`exclusiveMinimum`/`exclusiveMaximum` (numeric
form), `minProperties`/`maxProperties`, `allOf`/`anyOf`/`oneOf`/
`not`, and boolean schemas. Annotation keywords (`title`,
`description`, `default`, `examples`, …) are ignored. Anything else
— `$ref`, `pattern`, `format`, `contains`, `if`/`then`, … — is an
error, never silently ignored.

Pinning turns silent tool redefinition into a loud failure:

```blood
let pins = client.pin_current_tools()?   // after a trusted list_tools
// persist pins; on later connects:
let client = bloodstack_ai.Client.with_pins(config, pins)
client.list_tools(transport)  // Err on added/removed/changed schemas
```

A `SchemaPin` is the SHA-256 of the schema's canonical JSON (keys
sorted, minimal escapes, no whitespace; number lexemes preserved,
so `1` and `1.0` pin differently). `verify_pins(pins, current)`
reports `added` / `removed` / `changed` names, and a pin whose
stored text no longer hashes to its digest is refused as corrupt.
When pins are enforced and a list mismatches, the whole list is
refused and previously accepted tools are left untouched.

## Chat message types

Provider-agnostic turns you translate to/from your provider:
`Role` (`System`/`User`/`Assistant`/`Tool`), `ContentPart`
(`Text`, `Image { url, detail }`, `ToolCall { id, name,
arguments_json }`, `ToolResult { tool_call_id, content, is_error }`),
and `Message { role, name, parts }`. Constructors:
`system_message`, `user_message`, `assistant_message`,
`assistant_tool_call` (arguments canonicalized),
`tool_result_message`. `Message.text()` joins text parts,
`Message.tool_calls()` extracts calls, `Message.validate()` catches
misplaced parts (tool results outside tool turns, blank ids,
non-object arguments) before a provider rejects them opaquely.
`messages_to_json` / `messages_from_json` round-trip this package's
own neutral JSON shape (role + typed parts); it is not any
provider's wire format. Conversations are capped at 1000 messages,
256 parts per message, 256 KiB per text part, 256-byte tool-call
ids, 8 KiB https image URLs (data URIs keep their 5 MiB cap), and
8 MiB per message/conversation; oversized input fails validation,
import, and serialization closed. `Usage { input_tokens, output_tokens }`
adds up token accounting across calls.

## Provider client and streaming

`ProviderClient` speaks the OpenAI-compatible chat-completions wire
format over a caller-supplied transport closure. The closure receives
one canonical JSON envelope (`{"body":...,"method":"POST","url":...}`)
and returns the response body; it owns the socket, TLS, deadline, and
the `Authorization` header — API keys never enter this package, so
they cannot leak into envelopes, audit records, or mock recordings.
`ProviderConfig.base_url` must be https on a public host without
userinfo/query/fragment, or http loopback with the explicit
`allow_http_loopback` opt-in for a local mock/dev server.

```blood
let provider = bloodstack_ai.ProviderClient.new(
    bloodstack_ai.ProviderConfig {
        base_url: "https://api.example.com/v1",
        model: "test-model-1",
    })?
let mock = bloodstack_ai.MockProvider.new(response_json, sse_body)
let reply = provider.chat(
    { envelope => mock.handle(envelope) },
    bloodstack_ai.ChatRequest {
        messages: [bloodstack_ai.user_message("hello")],
    })?
let streamed = provider.chat_stream(
    { envelope => mock.handle(envelope) },
    bloodstack_ai.ChatRequest {
        messages: [bloodstack_ai.user_message("hello")],
    },
    { event => true })?   // return false to cancel
```

`chat` parses the response fail-closed: provider error objects,
unknown finish reasons, duplicate/malformed tool calls, non-object
tool arguments, and oversized bodies are errors; assistant text
carries provenance `provider-untrusted` and any tool calls in it
still need the MCP approval gate. `chat_stream` aggregates an SSE
body (text deltas, split tool-call argument deltas, finish reason,
usage) and refuses truncated streams: no `[DONE]`, data after
`[DONE]`, unknown SSE fields, provider error chunks, and conflicting
tool-call identities are all errors, never partial successes. A
transport that receives bytes incrementally should feed them to the
public `SseParser.feed` as they arrive (any split point works; a
failed parser stays poisoned) and call `SseParser.finish` at EOF.

## Eval harness

```blood
let report = bloodstack_ai.run_eval(
    [
        bloodstack_ai.eval_case("greets", "hello", "hello"),
        bloodstack_ai.eval_case_mode("shape", "sum", "{\"sum\":42}", "json_equal"),
    ],
    { input => my_model_call(input) },   // (str) -> Result<str, str>
)?
std.sys.Stdio.write_out("${report.summary()}\n")?
if !report.meets(9000) { /* gate CI at 90% */ }
```

Modes: `exact`, `contains`, `not_contains`, `starts_with`,
`json_equal` (numbers by value). Unknown modes fail the case; a
runner error fails that case without aborting the suite; duplicate
or empty case names are refused before anything runs.
`run_eval_scored(cases, runner, scorer)` takes your own
`(EvalCase, str) -> bool` scorer for rubric or judge checks.
`EvalReport` carries `total`/`passed`/`failed`, `pass_rate_bps`
(basis points, exact without floats), per-case results,
`failures()`, and `summary()`.

## JSON core

`json_parse` is strict: duplicate keys, trailing content, lone
surrogates, control characters, and non-JSON numbers are refused,
with size (1 MiB) and depth (64) caps. `json_canonical` encodes
with sorted keys and minimal escapes — the form used for pins,
digests, and wire messages; it is iterative, so even a constructed
value nested tens of thousands deep encodes without overflowing
the stack. `json_equal` compares structurally with numbers by
value; like schema lint/validation it fails closed past
`MAX_JSON_TRAVERSE_DEPTH` (256) of constructed nesting instead of
recursing without bound. `sha256_hex` is the digest helper.

## Mock transport

`MockServer.new(routes)` takes `(needle, response)` pairs; the
first needle found in the request wins, every request is recorded
in `mock.requests`, and `mock.fail_with` makes every send fail.
That is how this package's own tests assert that a denied call sent
nothing. Routes (1000), needles (1024 bytes, never empty),
responses/requests (1 MiB), and the recorded log (10000) are
capped; oversized input is refused, not recorded or scanned.


## Security model (AI/MCP boundary)

- **Descriptor pins v2** (`pin_current_descriptors` /
  `Client.with_descriptor_pins`): the pin hashes the *entire*
  advertised descriptor — name, description, `inputSchema`,
  `outputSchema`, annotations, future fields — bound to a server
  fingerprint over endpoint + the whole `initialize` result
  (identity, capabilities, instructions). A description-only
  rug-pull, annotation flip, or instruction change is a mismatch;
  the old tool list is left untouched and nothing is called.
  First pinning requires passing the fingerprint the human verified
  out-of-band. Optional HMAC-SHA256 pin MACs
  (`pin_descriptor_mac`, `pin_schema_mac`, `pin_server_mac`,
  `intact_with_key`) refuse pins rewritten consistently by someone
  without the trust-store key.
- **Scoped pre-approval**: `policy_scoped_allow([scoped_allow_path(
  "read_file", "/path", "/data/"), scoped_allow_host(...)])`
  constrains arguments by JSON pointer, path prefix (traversal
  refused), host (https, default port, no userinfo -- anything
  else downgrades to fresh approval), byte cap, and optional
  descriptor-digest binding;
  policies also carry `expires_at_ms` and `max_calls` (enforced via
  `call_tool_at` with a clock + nonce; nonce replay is refused).
  Remembered `(policy, tool)` usage entries are capped
  (`max_policy_usage_entries`, default 10000; 0 refuses every new
  `max_calls` pre-approval): when full, a new pre-approval
  downgrades to fresh human approval instead of evicting an entry
  (eviction would reset its budget) or growing without bound;
  existing entries keep counting.
  Destructive, open-world, or *unannotated* tools always need fresh
  human approval, even under `allow_all` — server hints can only
  raise, never lower, the approval bar. Unlisted tools cannot be
  silently pre-approved; that needs explicit
  `break_glass_unlisted` (audited).
- **Approval digest** is domain-separated over server fingerprint,
  tool, descriptor, schema, canonical arguments, nonce, and expiry;
  every allow/deny/approve/completion decision is appended to
  `client.audit_log()` (a full audit log refuses further calls,
  unaudited pinning, and unaudited outcome-unknown
  acknowledgement; each record's fields are size-capped, and
  malformed post-send results are audited as outcome-unknown).
  `tools/list` pagination cursors are capped at 8192 bytes.
  Approval descriptions are control/bidi-escaped.
- **Untrusted results**: tool text and server instructions are
  `UntrustedText` with provenance; use `.delimited()` before model
  context. Header fields are single tokens with `%`, `<`, and `>`
  percent-encoded, so no field can forge or re-form a delimiter
  marker against the header's own closing `>>>`. Content items, `isError`, and `structuredContent`
  (validated against `outputSchema`) are parsed strictly
  fail-closed, with text/item caps: embedded `resource` cannot
  bypass the `resource_link` public-https rule, mime types are
  single tokens (no `image/svg+xml`), base64 is canonical, and
  display fields are capped and control/bidi-free. A response
  carrying `method`/`params` (server-request hybrid) or a batch
  array never satisfies a pending id. A transport failure or deadline
  overrun on `tools/call` is *outcome unknown*: retries block until
  `acknowledge_outcome_unknown()`. Each call carries an
  idempotency key in `_meta`. `notify_tools_list_changed()` blocks
  calls until a re-list re-verifies pins; cursor cycles are refused.
- **Schema lint**: the whole schema (every branch) is linted at
  `tools/list` and before validation — unsupported keywords,
  malformed `properties`/`items`/combinators, empty/permissive
  schemas (opt in via `allow_permissive_schema`), and non-finite
  bounds fail closed. Validation has a step budget and error cap;
  numbers compare as exact decimals (`9007199254740993` ≠ `...992`
  for `const`/`enum`/bounds) and `1e999` is refused at parse time.
- **Chat import**: `messages_from_json` is untrusted by default —
  imported system/tool/tool-call turns are downgraded to delimited
  user data. `messages_from_json_trusted` preserves roles and
  validates whole-conversation integrity (system only at start,
  unique call ids, no orphan/duplicate results). Image URLs must be
  https on a public host (same strict URI judgement as
  `resource_link`, path controls included) or a capped
  `data:image/...;base64` URI; untrusted imports lose their
  speaker `name`, and tool-call ids carry no controls;
  serialization fails hard on corrupt tool-call arguments.

## Limits

- No built-in network transport: you supply the send/receive
  closure (MCP JSON-RPC text, or the provider envelope above) and
  own sockets, TLS, auth headers, and retries. The transport must
  bound its own allocation, deadline, and cancellation (a
  synchronous closure cannot be preempted from inside); the client
  enforces `max_response_bytes` before parsing and
  `transport_deadline_ms` after the round-trip via `call_tool_timed`.
  Server-initiated requests and notifications must be handled inside
  your transport (call `notify_tools_list_changed()` for
  `tools/list_changed`); the client expects exactly the matching
  response back.
- MCP surface is `initialize`, `ping`, `tools/list`, `tools/call`,
  `resources/list`, `resources/templates/list`, `resources/read`,
  `prompts/list`, and `prompts/get`. Sampling and elicitation are
  not implemented: they are server-initiated requests, which stay
  with the caller transport. Resource subscriptions and prompt
  completion are likewise not implemented.
- Schema validation is the documented subset above and fails closed
  outside it; resolve `$ref`s before handing schemas to this
  package.
- No fetcher: a `resource_link`/image URI is judged as a string
  (public https, no internal namespace or embedded private
  address). Whoever fetches it must run every hop through
  `fetcher_hop_ok` / `valid_redirect_hop` with the addresses
  actually resolved, then connect to a validated address
  (original host as SNI/Host) without re-resolving -- that is
  the DNS-rebinding/redirect contract.
- Tool result text extraction covers `text` content parts; known
  non-text parts (`image`, `audio`, `resource_link`, `resource`) are
  shape-checked and preserved in `content_json` / `raw_json`;
  unknown content types fail closed.

## Tests

```bash
blood test --release   # 137 tests: unit, 16 seeded fuzz properties, regressions
blood test --release -k fuzz --seeds 0:512   # wider fuzz seed sweep
cd examples && blood run    # demo: mock server, pinned tool, approved call, eval
```

Tested with Blood toolchain 0.0.29. MIT licensed; see `LICENSE`.
