# Workspace Architecture (`guap-kit`)

`guap-kit` is structured as a clean **5-crate Cargo workspace** (`edition = "2024"`, MSRV `1.88`, resolver `2`), referenced as sibling workspace dependencies across the downstream `*2rust` suites and verified end-to-end by `guap-e2e`.

```mermaid
flowchart LR
    TABLE["guap-table<br/>TableProvider, ColumnDef, Row, CellValue,<br/>GetNirQuery, TableTextCompare"]
    EXPORT["guap-export<br/>7-Format Serializer, Formula Sanitizer,<br/>CSP HTML, CustodyManifest (SHA-256/512)"]
    WIN32["guap-gui-win32<br/>Win32GridState + Virtual LVS_OWNERDATA Host<br/>(DWM/UxTheme Dark Mode, Hex Pane)"]
    ICED["guap-gui-iced<br/>Iced 0.14 IcedDataGrid,<br/>Detail JSON & Hex Inspector"]
    MCP["guap-mcp<br/>JSON-RPC 2.0 stdio (2024-11-05)<br/>PolicyMode Gates & ActionCommand Dispatch"]

    EXPORT --> TABLE
    WIN32 --> TABLE
    WIN32 --> EXPORT
    ICED --> TABLE
    ICED --> EXPORT
    MCP --> TABLE
    MCP --> EXPORT
```

---

## Crate Summary & `unsafe_code` Boundary

Four of the five crates enforce `#![forbid(unsafe_code)]` at crate root, isolating Windows FFI exclusively inside `guap-gui-win32` (when its default `native-host` feature is enabled):

| Crate | Policy | Primary Responsibilities |
| :--- | :---: | :--- |
| **`guap-table`** | `#![forbid(unsafe_code)]` | Normalized tabular schema, `CellValue` variants, `GetNirQuery` AST parser/evaluator, sorting, pagination, `TableTextCompare`. |
| **`guap-export`** | `#![forbid(unsafe_code)]` | RFC-4180 CSV/TSV (formula-neutralized), JSON/JSONL, air-gapped CSP HTML / HTML-vertical, pipe-escaped Markdown, and binary Merkle `CustodyManifest`. |
| **`guap-gui-iced`** | `#![forbid(unsafe_code)]` | Pure-Rust cross-platform `iced 0.14` (`wgpu` + `tiny-skia`) `IcedDataGrid` widget, filter bar, sortable headers, and detail JSON / hex dump panes. |
| **`guap-mcp`** | `#![forbid(unsafe_code)]` | Standalone JSON-RPC 2.0 `stdio` MCP server loop (`initialize`, `ping`, `notifications/initialized`, `tools/list`, `tools/call`), `PolicyMode`, and schema injection. |
| **`guap-gui-win32`** | Headless state safe; FFI gated behind `native-host` | Reusable `Win32GridState` (`--no-default-features`) + `winsafe` native `SysListView32` (`LVS_OWNERDATA` / `LVN_GETDISPINFO`) host. |
