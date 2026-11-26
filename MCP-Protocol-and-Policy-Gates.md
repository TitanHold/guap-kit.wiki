# MCP Protocol & Policy Gates (`guap-mcp`)

`guap-mcp` (`#![forbid(unsafe_code)]`) implements a reusable **Model Context Protocol (MCP)** JSON-RPC 2.0 `stdio` runtime (`protocolVersion: "2024-11-05"`) with strict safety policies for AI agent integration.

---

## 1. Supported JSON-RPC 2.0 Lifecycle

All tracing logs go strictly to `stderr`; `stdout` emits only newline-delimited JSON-RPC 2.0 frames:

- `initialize` — Returns `protocolVersion: "2024-11-05"`, server capabilities (`tools`), and suite metadata.
- `ping` — Empty `{}` heartbeat response.
- `notifications/initialized` / `notifications/cancelled` — Handled silently without emitting a response frame.
- `tools/list` — Emits JSON Schema definitions and MCP annotations (`readOnlyHint`, `destructiveHint`) for all registered providers and actions.
- `tools/call` — Executes tool dispatch under `PolicyMode` checks.

---

## 2. Error Codes & Fail-Closed `PolicyMode` Enforcement

| Code | Constant | Cause |
| :--- | :--- | :--- |
| `-32700` | Parse Error | Malformed JSON frame |
| `-32601` | Method Not Found | Unsupported JSON-RPC method or unknown tool name |
| `-32602` | Invalid Params | Missing required arguments or schema violation |
| **`-32003`** | **`SAFETY REFUSAL`** | Mutating tool invoked under default `PolicyMode::ReadOnlyOnly`, or missing `confirm_destructive: true` |

### Read-Only Default (`PolicyMode::ReadOnlyOnly`)
By default, MCP servers construct their dispatchers in `PolicyMode::ReadOnlyOnly`. Read-only `TableProvider` endpoints carry `readOnlyHint: true, destructiveHint: false`, while `ActionCommand` endpoints carry `readOnlyHint: false, destructiveHint: true` and automatically receive `dry_run` + `confirm_destructive` schema properties. Calling any `[MUT]` endpoint without explicit server policy opt-in **and** confirmation fails closed with `-32003` before touching OS, process, network, or filesystem state.
