# Workspace Architecture (`guap-kit`)

`guap-kit` is structured as a clean **6-crate Cargo workspace** (`edition = "2024"`, MSRV `1.89`, resolver `2`), referenced as sibling workspace dependencies across `guap` and the downstream `*2rust` suites and verified end-to-end by `guap-e2e`.

```mermaid
flowchart LR
    TABLE["guap-table<br/>TableProvider, ColumnDef, Row, CellValue,<br/>GuapQuery, TableTextCompare, SuiteWorkbenchHost"]
    EXPORT["guap-export<br/>7-Format Serializer, Formula Sanitizer,<br/>CSP HTML, CustodyManifest (SHA-256/512)"]
    WIN32["guap-gui-win32<br/>Win32GridState + Virtual LVS_OWNERDATA Host<br/>(5-Zone Cockpit, DWM Dark Mode, Hex Pane)"]
    ICED["guap-gui-iced<br/>Iced 0.14 IcedDataGrid, 5-Zone Cockpit,<br/>Detail JSON & Hex Inspector"]
    MCP["guap-mcp<br/>JSON-RPC 2.0 stdio (2024-11-05 + guap/rollback)<br/>PolicyGate, schema::validate_against_schema, RollbackStore"]
    VOL["guap-volume<br/>Fail-Closed Read-Only Mount & Disk Write-Protection Probes<br/>(Linux /proc/mounts, macOS statfs, Windows Volume/Disk IOCTLs)"]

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

Four of the six crates enforce `#![forbid(unsafe_code)]` at crate root, isolating OS FFI strictly inside `guap-gui-win32` (`native-host`) and `guap-volume` (`statfs` / Win32 volume & disk IOCTLs, each documented with `// SAFETY:` invariants):

| Crate | Policy | Primary Responsibilities |
| :--- | :---: | :--- |
| **`guap-table`** | `#![forbid(unsafe_code)]` | Normalized tabular schema, `CellValue` variants, `GuapQuery` AST parser/evaluator, sorting, pagination, `TableTextCompare`, and `guap_table::shell` (`GuapShellState`, `ApprovalStatus::Stale`, `SuiteWorkbenchHost`). |
| **`guap-export`** | `#![forbid(unsafe_code)]` | RFC-4180 CSV/TSV (formula-neutralized), JSON/JSONL, air-gapped CSP HTML / HTML-vertical, pipe-escaped Markdown, `EdgeCaseFlag` (`SystemHiveMissing`), and binary Merkle `CustodyManifest` (RFC 6962 v2). |
| **`guap-gui-iced`** | `#![forbid(unsafe_code)]` | Pure-Rust cross-platform `iced 0.14` (`wgpu` + `tiny-skia`) `IcedDataGrid` widget, 5-zone cockpit (`ApproveCard` / `UndoExecutedCard`), filter bar, sortable headers, and detail JSON / hex dump panes. |
| **`guap-mcp`** | `#![forbid(unsafe_code)]` | Standalone JSON-RPC 2.0 `stdio` MCP server loop (`initialize`, `ping`, `notifications/initialized`, `tools/list`, `tools/call`, `guap/rollback`), `PolicyGate`, `schema::validate_against_schema`, and `RollbackSnapshot` / `RollbackStore`. |
| **`guap-gui-win32`** | Headless state safe; FFI gated behind `native-host` | Reusable `Win32GridState` (`--no-default-features`) + `winsafe` native `SysListView32` (`LVS_OWNERDATA` / `LVN_GETDISPINFO`) host and 5-zone cockpit (`ApproveCard` / `UndoExecutedCard`). |
| **`guap-volume`** | `#![forbid(unsafe_code)]` on Linux; documented OS FFI on macOS/Windows | Fail-closed evidence-root read-only mount and hardware/OS disk write-protection verification for Runbook #7 (`usb_offline_triage`). |
