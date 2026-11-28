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

## 3. RFC 6962 Dual SHA-256 + SHA-512 Merkle `CustodyManifest` (v2)

Batch and single-table exports emit a deterministic JSON `CustodyManifest` (`custody_version: 2`) cryptographically sealing every exported artifact:

- **Streaming Dual Digests (`hash_file_streaming`)**: Hashes exported artifacts in `64 KiB` chunks simultaneously into lowercase hex **SHA-256** and **SHA-512** digests so multi-gigabyte artifacts (such as GGUF models or large forensic dumps) never cause OOM spikes.
- **RFC 6962 Domain-Separated Merkle Trees**: Computes balanced binary `merkle_root_sha256` and `merkle_root_sha512` digests using explicit **RFC 6962** domain prefixes — **`0x00`** for leaf nodes and **`0x01`** for internal branch nodes — preventing second-preimage attacks. Unpaired trailing nodes on odd-count layers are promoted directly without duplication so `[A, B, C]` never collides with `[A, B, C, C]`.
- **Leaf Metadata Binding (`metadata_merkle_root_sha256`)**: Computes an additional RFC 6962 SHA-256 Merkle root over length-prefixed encodings of every leaf's `index`, `path`, `size_bytes`, `sha256`, and `sha512`, defeating path-renaming, reordering, and metadata-tampering attacks.
- **Overflow-Checked Construction & Downgrade-Proof Verification (`CustodyVerifyMode`)**:
  - `try_build_custody_manifest` validates `u64::checked_add` across all leaf sizes to prevent `total_bytes` overflow.
  - `verify_custody_manifest` (`CustodyVerifyMode::CompatV1`) verifies leaf counts, sequential indices, checked byte totals, dual content Merkle roots, and rejects any `custody_version >= 2` manifest whose `metadata_merkle_root_sha256` has been stripped (while remaining compatible with genuine legacy v1 manifests).
  - `verify_custody_manifest_strict` (`CustodyVerifyMode::StrictV2`) strictly requires `metadata_merkle_root_sha256` to be present and valid on **all** manifests, defeating metadata-stripping downgrade attacks completely.
- **Automatic `.custody.json` Sidecars**: Single-table exports written via `write_table_export_with_custody` automatically emit a sibling `<artifact_path>.custody.json` manifest (computed by `custody_sidecar_path`) containing the v2 `CustodyManifest` alongside the exported deliverable, with extensible hooks for RFC-3161 trusted timestamping.
