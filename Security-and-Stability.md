# Security & Stability Considerations (`guap-kit`)

Because `guap-kit` processes untrusted disk, registry, network, browser, and mobile evidence across eight downstream suites, security hardening lives at the lowest shared layer:

1. **Memory-Safe Parsing (`#![forbid(unsafe_code)]`)**: `guap-table`, `guap-export`, `guap-gui-iced`, and `guap-mcp` completely forbid `unsafe` code at the crate root. Windows FFI is confined strictly to `guap-gui-win32`'s `native-host` module.
2. **Adversarial Query Resilience (`guap-table`)**: `GetNirQuery` bounds AST expression depth and regex matching safely, preventing stack exhaustion and integer-to-float precision loss (`> 2^53`).
3. **Spreadsheet & Browser XSS Defense (`guap-export`)**: Neutralizes CWE-1236 formula triggers (`=`, `+`, `-`, `@`, `\t`, `\r`, including after whitespace/BOM) in CSV/TSV exports and locks HTML reports behind strict offline Content-Security-Policy headers (`default-src 'none'`).
4. **Custody Tamper-Evidence (`guap-export`)**: Pairs dual SHA-256 + SHA-512 file hashing with deterministic binary Merkle trees so any byte change in an exported report invalidates the root hash.
5. **Fail-Closed AI Automation (`guap-mcp`)**: Defaults to `PolicyMode::ReadOnlyOnly` and rejects unconfirmed mutations with JSON-RPC error `-32003`.
6. **RDP / Elevated Admin Stability (`guap-gui-win32`)**: Avoids WebView2, Chromium, and GPU driver dependencies so administrator forensic sessions over Windows Server RDP remain responsive and crash-free.
