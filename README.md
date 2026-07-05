# kir-gdrive-connector

Source connector: Google Drive → local raw sources for KIR.

## What

Fetches documents from Google Drive into a local directory for ingestion by the
[KIR compiler](https://github.com/compile-knowledge/kir).

Watches for changes and re-fetches updated files — acts as a bridge between
cloud storage and the KIR compilation pipeline.

## Architecture

```
Google Drive
    │
    ▼
kir-gdrive-connector  (fetch + sync)
    │
    ▼
Local raw sources  →  KIR Compiler
```

## Input

- Google Drive folder ID or file IDs
- Google API credentials (OAuth 2.0 or service account)

## Output

- Local directory of raw source files (mirror of selected Drive content)
- Sync manifest (`kir-sources.json`) tracking file state for incremental fetch

## Key Design Decisions

1. **Mirror, not streaming** — downloads files locally; KIR works on local filesystem
2. **Incremental sync** — only downloads changed files (based on `modifiedTime`)
3. **Format support** — downloads native format; conversion to Markdown is handled by input adapters (kir-pdf-adapter, kir-html-adapter)
4. **Configurable scope** — folder-based or file-list-based selection
5. **Authentication** — OAuth 2.0 desktop flow; credentials stored in OS keychain

## Dependencies

- Python 3.13+
- Google Drive API client library
- Google OAuth client library

## Status

**Stub** — this repository contains the architectural specification.
Implementation is pending (post-M3).

See [SPEC.md](SPEC.md) for the detailed specification.
