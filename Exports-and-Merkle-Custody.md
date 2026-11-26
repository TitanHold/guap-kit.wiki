# Exports & Merkle Custody (`guap-export`)

`guap-export` (`#![forbid(unsafe_code)]`) renders any `guap-table` dataset into 7 audit-ready output formats and builds cryptographic SHA-256 / SHA-512 custody seals.

---

## 1. Supported Formats (7 Deterministic Outputs)

| Format Identifier | Description | Security & Escaping Properties |
| :--- | :--- | :--- |
| `csv` | RFC-4180 Comma-Separated Values | Formula neutralization + clean `"` escaping |
| `tsv` | Tab-Separated Values | Formula neutralization + `\t` / `\r` / `\n` escaping |
| `json` | Pretty JSON array + schema envelope | Standard JSON escaping |
| `jsonl` | Newline-delimited JSON objects (`1 row/line`) | Streaming-friendly, optional `detail_json` inclusion |
| `html` | Single-file dark/light interactive table | Zero CDN links; strict offline CSP meta policy |
| `html-vertical` | Record-card / key-value property layout | Optimized for wide rows (`vhtml`) |
| `markdown` | GitHub-Flavored Markdown table | Escapes `\|` pipes and newlines |

---

## 2. CSV / TSV Formula Injection Neutralization (CWE-1236)

When opening telemetry or forensic strings (such as browser URLs, registry values, or filenames) in Excel or LibreOffice Calc, untrusted leading characters could otherwise trigger formula execution. `guap-export` automatically neutralizes any cell whose value starts with **`=`**, **`+`**, **`-`**, **`@`**, **`\t`**, or **`\r`** — even after leading whitespace or a UTF-8 BOM (`\u{FEFF}`).

---

## 3. Dual SHA-256 + SHA-512 Merkle `CustodyManifest`

Batch and single-table exports can write a deterministic JSON `CustodyManifest` recording:
- Dual **SHA-256** and **SHA-512** hashes of each exported artifact (`--custody` / `--custody-manifest`).
- Balanced binary **Merkle root** hashes summarizing multi-table suite exports into a single verifiable root digest, with extensible hooks for RFC-3161 trusted timestamping.
