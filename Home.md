# `guap-kit` Project Wiki

> [!WARNING]
> [!WARNING]
> **Status: Active Development — Not Ready for Public Use.** GUAP and `guap-kit` are currently under active development; APIs, CLI flags, profiles, and packaging formats are subject to change and are not yet ready for production or public use.

Welcome to the official documentation hub for **`guap-kit`** — the shared pure-Rust foundation powering the GUAP `*2rust` suites (`forensics2rust`, `chrome2rust`, `mail2rust`, `android2rust`, `winctl2rust`, `net2rust`, `sys2rust`, `fs2rust`, and `robocopy2rust`).

- **Repository:** <https://github.com/TitanHold/guap-kit>
- **Ecosystem Hub:** <https://guap.ca/guap-kit/>
- **Rust Edition & MSRV:** Rust `2024 Edition`, requires Rust `1.92+`, workspace resolver `2`
- **License:** Apache-2.0

> **Platform Support:** Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.

<!-- GUAP-ALPHA-START -->
## v1 Alpha Pre-Release

- **Initial v1 Alpha Release (`2026.12.15-7899`)**: [GUAP-Kit v1 Alpha (2026.12.15-7899)](https://github.com/TitanHold/guap-kit/releases/tag/2026.12.15-7899) *(Windows `x86_64` and Linux `x86_64`; macOS not currently supported)*.
<!-- GUAP-ALPHA-END -->

---

## Core Design Goals

1. **Single Tabular Model & Cockpit Shell (`guap-table`):** Every downstream domain tool implements `TableProvider` once via `guap-table`, automatically gaining `GuapQuery` filtering, multi-column sorting, column projection, pagination, `TableTextCompare` diffing, and shared `SuiteWorkbenchHost` cockpit lifecycle hooks (`approve_mutating_card()`, `undo_executed_card()`).
2. **Evidence-Safe Deterministic Exports (`guap-export`):** Emit `csv`, `tsv`, `json`, `jsonl`, `html`, `html-vertical`, and `markdown` with automatic CSV/TSV formula-injection neutralization (`=`, `+`, `-`, `@`, `\t`, `\r`), strict offline HTML Content-Security-Policy headers, and dual SHA-256 + SHA-512 binary Merkle `CustodyManifest` generation.
3. **Dual Native GUIs Without Electron or WebView2:** Share virtualized `SysListView32` (`guap-gui-win32` via `winsafe`, zero-GPU / RDP-safe) and cross-platform `IcedDataGrid` (`guap-gui-iced` via `iced 0.14` + `tiny-skia` software fallback) hosts, including 5-zone cockpit Approval Card and 1-Click Undo execution.
4. **Fail-Closed AI Automation & Compensating Rollback (`guap-mcp`):** Expose read-only providers and mutating `ActionCommand`s over JSON-RPC 2.0 `stdio` (`2024-11-05`) with `PolicyGate` (`-32003` `POLICY_DENIED` evaluated before `-32602` `INVALID_PARAMS`), pure-Rust `validate_against_schema` parameter enforcement, `RollbackSnapshot` / `RollbackStore` persistence, and vendor-namespaced `guap/rollback` execution (`capabilities.experimental.guapRollback = true`).
5. **Cross-OS Forensic Volume & Write-Protection Probes (`guap-volume`):** Fail-closed read-only evidence-root verification (`ro,noatime,nodev,noexec,nosuid` via `/proc/mounts` on Linux `FILE_READ_ONLY_VOLUME` + `IOCTL_DISK_IS_WRITABLE` `ERROR_WRITE_PROTECT` on Windows).

---

## Wiki Directory

- **[Architecture](Architecture)** — 6-crate workspace layout, dependency DAG, and `unsafe_code` boundary.
- **[Table Query & Diff Engine (`guap-table`)](Table-Query-and-Diff-Engine)** — `TableProvider`, `ColumnDef`, `CellValue`, `GuapQuery`, and `TableTextCompare`.
- **[Exports & Merkle Custody (`guap-export`)](Exports-and-Merkle-Custody)** — 7 deterministic export formats, CSV/TSV CWE-1236 formula neutralization, offline HTML CSP, and SHA-256/512 `CustodyManifest`.
- **[Dual GUI Hosts: Win32 & Iced](Dual-GUI-Hosts-Win32-and-Iced)** — `Win32GridState`, `LVS_OWNERDATA`, ComCtl v6 manifest guidance, and `IcedDataGrid`.
- **[MCP Protocol & Policy Gates (`guap-mcp`)](MCP-Protocol-and-Policy-Gates)** — `2024-11-05` `stdio` loop, `PolicyMode::ReadOnlyOnly` enforcement, and JSON-RPC error codes.
- **[Building, Testing & Integration](Building-Testing-and-Integration)** — Sibling path wiring in `*2rust` workspaces, feature flags (`native-host` vs `--no-default-features`), and test commands.
- **[Security & Stability](Security-and-Stability)** — `#![forbid(unsafe_code)]` core invariants, precision/nesting limits, formula safety, and fail-closed defaults.

---

## Roadmap (Planned)

See the [GUAP Ecosystem Roadmap](https://github.com/TitanHold/guap/blob/main/ROADMAP.md) for full details on planned Dual-Mode (`live-host` + `usb-forensics`) primitives in `guap-kit`:
- `TargetMode` (`live-host` | `offline-artifact` | `dual`) schema extensions and UI indicators across `guap-table`, `guap-gui-win32`, and `guap-gui-iced`.
- Hard-locked `PolicyMode::ReadOnlyOnly` (`-32003`) gating in `guap-mcp` for `usb-forensics` execution.
- Dual SHA-256 + SHA-512 Merkle `CustodyManifest` chaining (`guap-export`) linking pre-boot baselines to post-boot USB triage outputs.
