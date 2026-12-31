# bloodstack-ai

The AI layer in **pure Blood Lang**: an MCP (Model Context Protocol)
JSON-RPC client core, JSON Schema validation and schema pinning, an
approval gate for tool calls, provider-agnostic chat message types,
and an eval harness. No dependencies, no network or process I/O of
its own — the caller supplies transport and provider calls, so every
piece is testable against a mock.

## Install

```bash
blood pkg add github:0xLulzSec/bloodstack-ai@v0.1.0 --name bloodstack_ai
```

Or vendor the package and add it as a path dependency in
`package.blood`.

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
under `require_approval`. Unknown modes deny.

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
provider's wire format. `Usage { input_tokens, output_tokens }`
adds up token accounting across calls.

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
digests, and wire messages. `json_equal` compares structurally with
numbers by value. `sha256_hex` is the digest helper.

## Mock transport

`MockServer.new(routes)` takes `(needle, response)` pairs; the
first needle found in the request wins, every request is recorded
in `mock.requests`, and `mock.fail_with` makes every send fail.
That is how this package's own tests assert that a denied call sent
nothing.

## Limits

- No built-in transport, provider client, or streaming: you supply
  the send/receive closure and any model calls. Server-initiated
  requests and notifications must be handled inside your transport;
  the client expects exactly the matching response back.
- MCP surface is `initialize`, `ping`, `tools/list`, `tools/call`.
  Resources, prompts, sampling, and elicitation are not implemented.
- Schema validation is the documented subset above and fails closed
  outside it; resolve `$ref`s before handing schemas to this
  package.
- Tool result text extraction covers `text` content parts; other
  part types are preserved verbatim in `content_json` / `raw_json`.

## Tests

```bash
blood test   # 27 tests, all against MockServer
cd examples && blood run    # demo: mock server, pinned tool, approved call, eval
```

Tested with Blood toolchain 0.0.28. MIT licensed; see `LICENSE`.
