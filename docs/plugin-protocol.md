# Plugin process protocol (v0.2.0)

Plugins are trusted local child processes. The host owns HTTP, configuration,
pipeline ordering, request-scoped state, terminal responses, and repair. A
plugin sees only its own hook inputs and private state; it does not receive
HTTP headers or credentials and cannot send HTTP responses to the client.

## Transport and framing

The host starts one process per configured plugin and communicates over that
process's standard input and output. Standard output is reserved for protocol
frames; a plugin must send logging to standard error or through `plugin/log`.
Each frame starts with an LSP-style byte length header followed by a UTF-8
JSON-RPC 2.0 object:

```text
Content-Length: <number of UTF-8 bytes>\r\n
\r\n
<JSON object>
```

The length counts encoded bytes, not characters. A receiver reads exactly that
many bytes before looking for the next frame. Frame size is limited by
`plugins.max_frame_bytes`. Malformed headers, invalid UTF-8/JSON, short frames,
and non-object JSON values are protocol failures. Plugins must not print
tracebacks, banners, or other unframed text to standard output.

Every host-initiated method other than `$/cancel` is a JSON-RPC request. A
plugin response must echo that request's `id` and contain either `result` or
`error`; notifications have no response ID.

## Startup and identity

The host sends `plugin/describe` before `plugin/init`. The description reports
the plugin `id`, semantic `version`, `contract`, exported hooks, and
`read_only` status. These values must match the installed manifest; the
contract must also be compatible with the host's `0.2` contract.

After a successful description, the host sends `plugin/init` with the plugin's
config, host-assigned `plugin_id`, opaque `namespace_id`, and
`contract_version`. The plugin replies with `{"ok": true}` to become ready.
The identity and namespace are supplied by the host and are not accepted from
hook results.

## Hook exchange

The host invokes a stage with a JSON-RPC `hook` request. Its `params` contain
the stage and direction, request ID, repair `attempt`, `deadline_ms`, current
`envelope`, the calling plugin's `state`, and—only for client-bound stages—the
read-only `context.server_request`. The exact normative shape is in
[`plugin-hook.schema.json`](plugin-hook.schema.json). No hook input contains
HTTP headers. Server-bound hooks use `hook: "request"`; client-bound hooks
use `hook: "response"`.

The plugin returns a successful JSON-RPC response containing one action:

- `continue` leaves the envelope unchanged;
- `patch` applies an RFC 7386 merge patch to the envelope body;
- `replace` supplies a replacement body;
- `terminate` stops the pipeline and supplies one or more structured
  violations.

Optional state writes accompany the action. They are private to the plugin,
staged by the host, and committed only when the pipeline run completes
without a terminal. A read-only plugin must not write state. The host validates
returned results and transformed envelope structure before advancing.

A policy violation is a successful hook result with `action: "terminate"`,
not a JSON-RPC error. Plugins do not choose HTTP status codes, author repair
prompts, or request repairs. The host handles client-bound violations and
repair according to its configured policy.

## Deadlines, errors, and lifecycle

Hook calls have a host-enforced deadline. If it expires, the host sends a
`$/cancel` notification with the timed-out JSON-RPC request ID and applies the
stage's configured `on_error` policy. `plugins.workers` controls how many
calls may be in flight for a plugin; the default is one. Request IDs allow the
host to match responses to outstanding calls.

JSON-RPC errors are for protocol/plugin faults, not policy outcomes. A
malformed or invalid result, plugin crash, timeout, or unavailable process is
handled by `on_error` (`fail_open`, `fail_closed`, or `fail_verdict`). The
host periodically sends `$/ping` health checks; a plugin answers with a
successful JSON-RPC result. Plugins must not initiate their own JSON-RPC
requests; methods not defined by the contract are rejected.

The host sends `plugin/shutdown`, closes the plugin's standard input, and waits
up to `plugins.shutdown_timeout_ms`. Closing standard input is the primary
shutdown signal. If the process does not exit, the host terminates it.

`plugin/log` notifications and standard-error lines are accepted for
diagnostics. To avoid recording prompt or body content, telemetry retains only
the log level and message length, not the message text. See
[`configuration.md`](configuration.md) for timeouts, workers, and frame-size
settings.
