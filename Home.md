# `guap-kit` Project Wiki

Welcome to the official documentation hub for **`guap-kit`** — the shared pure-Rust foundation powering the GUAP `*2rust` suites (`forensics2rust`, `chrome2rust`, `mail2rust`, `android2rust`, `winctl2rust`, `net2rust`, `sys2rust`, and `fs2rust`).

- **Repository:** <https://github.com/adpaolucci/guap-kit>
- **Ecosystem Hub:** <https://guap.ca>
- **Rust Edition & MSRV:** Rust `2024 Edition`, requires Rust `1.88+`, workspace resolver `2`
- **License:** Apache-2.0

---

## Core Design Goals

1. **Single Tabular Model Across 200+ Tools:** Every downstream domain tool implements `TableProvider` once via `guap-table`, automatically gaining `GetNirQuery` filtering, multi-column sorting, column projection, pagination, and `TableTextCompare` diffing.
2. **Evidence-Safe Deterministic Exports (`guap-export`):** Emit `csv`, `tsv`, `json`, `jsonl`, `html`, `html-vertical`, and `markdown` with automatic CSV/TSV formula-injection neutralization (`=`, `+`, `-`, `@`, `\t`, `\r`), strict offline HTML Content-Security-Policy headers, and dual SHA-256 + SHA-512 binary Merkle `CustodyManifest` generation.
3. **Dual Native GUIs Without Electron or WebView2:** Share virtualized `SysListView32` (`guap-gui-win32` via `winsafe`, zero-GPU / RDP-safe) and cross-platform `IcedDataGrid` (`guap-gui-iced` via `iced 0.14` + `tiny-skia` software fallback) hosts.
4. **Fail-Closed AI Automation (`guap-mcp`):** Expose both read-only providers and mutating `ActionCommand`s over JSON-RPC 2.0 `stdio` (`2024-11-05`) with `PolicyMode::ReadOnlyOnly` default enforcement (`-32003` SAFETY REFUSAL) and `confirm_destructive` / `dry_run` schema injection.

---

## Wiki Directory

- **[Architecture](Architecture)** — 5-crate workspace layout, dependency DAG, and `#![forbid(unsafe_code)]` boundary.
- **[Table Query & Diff Engine (`guap-table`)](Table-Query-and-Diff-Engine)** — `TableProvider`, `ColumnDef`, `CellValue`, `GetNirQuery`, and `TableTextCompare`.
- **[Exports & Merkle Custody (`guap-export`)](Exports-and-Merkle-Custody)** — 7 deterministic export formats, CSV/TSV CWE-1236 formula neutralization, offline HTML CSP, and SHA-256/512 `CustodyManifest`.
- **[Dual GUI Hosts: Win32 & Iced](Dual-GUI-Hosts-Win32-and-Iced)** — `Win32GridState`, `LVS_OWNERDATA`, ComCtl v6 manifest guidance, and `IcedDataGrid`.
- **[MCP Protocol & Policy Gates (`guap-mcp`)](MCP-Protocol-and-Policy-Gates)** — `2024-11-05` `stdio` loop, `PolicyMode::ReadOnlyOnly` enforcement, and JSON-RPC error codes.
- **[Building, Testing & Integration](Building-Testing-and-Integration)** — Sibling path wiring in `*2rust` workspaces, feature flags (`native-host` vs `--no-default-features`), and test commands.
- **[Security & Stability](Security-and-Stability)** — `#![forbid(unsafe_code)]` core invariants, precision/nesting limits, formula safety, and fail-closed defaults.
