# SPEC: kir-gdrive-connector

Google Drive → local raw sources connector for KIR.

## 1. Interface

CLI tool with commands:

```bash
# Authenticate with Google
kir-gdrive auth

# List available folders/files
kir-gdrive list [--folder FOLDER_ID]

# Sync a folder to local directory
kir-gdrive sync --folder FOLDER_ID --output ./raw-sources/

# Watch for changes continuously
kir-gdrive watch --folder FOLDER_ID --output ./raw-sources/
```

## 2. Authentication

### 2.1 OAuth 2.0 Desktop Flow

1. User registers a Google Cloud project and enables Drive API
2. User downloads `credentials.json` (OAuth client secret)
3. On `kir-gdrive auth`, opens browser for OAuth consent
4. Receives refresh token, stores in OS keychain (`keyring` library)
5. Access token refreshed automatically

### 2.2 Service Account (alternative)

For automated/CI environments:
- User provides service account JSON key file
- Domain-wide delegation for shared drives

### 2.3 Scopes Required

- `https://www.googleapis.com/auth/drive.readonly` — read file metadata and content
- `https://www.googleapis.com/auth/drive.metadata.readonly` — list files (minimal)

## 3. File Discovery

### 3.1 Folder-based Sync

```
--folder FOLDER_ID
```

Recursively lists all files in folder and subfolders.

### 3.2 File-list Sync

```
--files FILE_ID1,FILE_ID2,FILE_ID3
```

Downloads only specified files.

### 3.3 Query-based Sync

```
--query "mimeType='application/pdf' and modifiedTime > '2024-01-01'"
```

Google Drive query language for filtering.

### 3.4 Supported MIME Types

| Google type | Download as | Extension |
|-------------|-------------|-----------|
| `application/pdf` | PDF (native) | `.pdf` |
| `text/html` | HTML | `.html` |
| `application/vnd.google-apps.document` | `application/pdf` or `text/plain` | `.pdf` / `.txt` |
| `application/vnd.google-apps.spreadsheet` | `text/csv` | `.csv` |
| `application/vnd.google-apps.presentation` | `application/pdf` | `.pdf` |
| `text/plain` | Plain text | `.txt` |
| `text/markdown` | Markdown | `.md` |

Google Docs/Sheets/Slides are exported (not downloaded natively) — default to PDF.

## 4. Sync Strategy

### 4.1 Incremental Sync

State tracked in `kir-sources.json` at output root:
```json
{
  "folder_id": "1abc...",
  "last_sync": "2026-07-05T12:00:00Z",
  "files": {
    "1xyz...": {
      "name": "document.pdf",
      "mime_type": "application/pdf",
      "local_path": "document.pdf",
      "remote_modified": "2026-07-01T09:00:00Z",
      "local_hash": "sha256:abc123..."
    }
  }
}
```

Sync algorithm:
1. List all files in scope from Drive API
2. Compare `modifiedTime` with `kir-sources.json` entries
3. Download only new or changed files
4. Remove local files that no longer exist in Drive (if `--prune` flag)
5. Update `kir-sources.json`

### 4.2 Full Sync

`--full` flag: ignore `kir-sources.json`, re-download all files.

## 5. Output Structure

```
./raw-sources/
├── kir-sources.json
├── folder-name/
│   ├── document-1.pdf
│   ├── document-2.html
│   └── subfolder/
│       └── notes.md
```

Preserves Drive folder structure. Filename conflicts resolved by appending `-2`, `-3`.

## 6. Watch Mode

`kir-gdrive watch` runs continuously:
1. Poll Drive API every N seconds (configurable, default 60)
2. On change detected (new `modifiedTime`) → download updated file
3. Emit event that downstream KIR compilation can hook into
4. Optional: use Google Drive push notifications (webhook) instead of polling

## 7. Error Handling

| Condition | Behavior |
|-----------|----------|
| Auth expired | Refresh token automatically; if refresh fails, prompt re-auth |
| Rate limit (429) | Exponential backoff (1s, 2s, 4s, 8s, max 60s) |
| File too large (>100MB) | Skip with warning; configurable max size |
| File deleted remotely | Skip, keep local copy (unless `--prune`) |
| Network error | Retry 3 times with backoff; then skip and continue |
| Permission denied | Skip file, log warning |

## 8. Implementation Notes

- Use `google-api-python-client` (official Google SDK).
- `google-auth-oauthlib` for OAuth flow.
- `keyring` for cross-platform credential storage.
- Output files are immutable raw sources — KIR's compilation layer handles parsing.
- No Google Drive API write permissions needed.
- Async optional for watch mode; sync for single `sync` command.
