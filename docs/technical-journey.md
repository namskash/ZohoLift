# Technical journey

A memory aid for how the WorkDrive uploader evolved. The stages group related changes; they are not all distinct releases. The first recorded commit already contained a working uploader and manifest, so earlier experimentation is not fully visible in Git.

## 1. Foundation: direct API backup and OAuth

The goal was an online-only backup using the WorkDrive API, without TrueSync/FUSE bulk-sync behavior. The initial code already had an uploader, OAuth helper, dry-run support and a metadata manifest.

### OAuth: client, grant, refresh and access

- A **Self Client** in Zoho API Console represents the CLI app. Its client ID identifies the app; its client secret helps authenticate it. The Zoho account authorizes that client for the requested WorkDrive scopes. This separates the account owning the data from the app accessing it.
- A **grant code** is a short-lived, one-time authorization code generated for the client. `scripts/zoho_auth.py setup` exchanges it, together with the client ID and secret, for a refresh token. The grant code is consumed.
- The **refresh token** is stored privately in `~/.local/state/zoho-wd-backup/credentials.json`. The client ID and secret remain in environment variables, outside the project configuration.
- An **access token** is the short-lived credential sent with WorkDrive API requests. At the start of each sync run, the app uses the refresh token and client credentials to obtain one. It does not periodically refresh it during a run.

Why both tokens? The access token is sent with each WorkDrive request; the refresh token is sent to Zoho's authorization endpoint when obtaining an access token. A leaked access token has a limited lifetime, and a leak in normal API request handling need not expose the refresh token. This is damage limitation: someone who steals the refresh token **and** client credentials can obtain access tokens.

## 2. Usability: setup, configuration and reports

- `setup.py` interactively configures the uploader and creates an example source list if needed.
- Private `config.json` holds the local root, destination folder ID and sync options. Private `backup-dirs.txt` lists source directories relative to the local root.
- `logs/` contains run logs and activity reports; these may contain sensitive paths.
- The README documents setup and operation. Uploads follow the configured `apply` setting; `--dry-run` overrides it. Remote deletion is separately configurable and has no extra confirmation prompt.

### Why a manifest?

`state/manifest.json`, handled by `scripts/manifest_store.py`, is the app's memory of previously tracked files. Comparing local path, size and modification time with prior metadata helps identify files that need uploading. It also tracks remote IDs for controlled deletion. It stores neither file contents nor hashes, so matching metadata does not prove matching content.

The original shape, still largely in use, is:

```json
{
  "version": 2,
  "sources": {
    "example-source": {
      "remote_folder_id": "example-folder-id",
      "files": {
        "example.txt": {
          "size": 123,
          "mtime_ns": 123456789,
          "remote_id": "example-file-id",
          "remote_size": 123
        }
      }
    }
  }
}
```

An optional `download_verified: true` was added later for files verified by streaming a download. The first recorded commit already used `state/manifest.json`; it also contained migration support for an older `state/docs-manifest.json`. Git does not show how that earlier manifest was introduced.

## 3. Efficiency: avoid a second full remote listing

At startup, the app reads the manifest, scans local metadata and recursively lists the remote tree. The scan and listing become in-memory dictionaries. The initial remote listing is still needed to plan the sync.

**Before the optimization:** list the remote tree → upload → list the entire tree again → verify → update the manifest. The second listing checked every non-skipped local file for a matching remote path and size, and checked that the destination folder existed. If a listed size differed, the app streamed a download and counted its bytes. Missing files or unresolved size mismatches stopped the manifest update. Deletions also had a separate full listing afterward to check they were gone.

**After `1eaa28c` (`script: Update the sync script`):** list once → upload → verify uploads using responses and targeted lookups → update the manifest. The app copies the original remote dictionary and adds each uploaded file's ID and size from its upload response. If the size is missing, it looks up that file by ID. The later missing-ID recovery is described in stage 4. This avoids re-listing the entire tree, but relies more heavily on API responses rather than an independent full post-upload listing.

### Size mismatches and 0-byte responses

If Zoho reports a size different from the local size—for example, 0 bytes for a non-empty file—the app streams the remote file in chunks and counts bytes. It does **not** save the download or compare content. The byte count must match exactly; there is no error tolerance. A successful fallback is marked `download_verified` in the manifest, allowing later runs to avoid re-uploading when the remote ID and local size and modification time still match. A genuine empty file matches a 0-byte response directly. Download verification is limited to files below 250 MB.

### Folder creation, deletion and manifest writes

- **Folders:** Missing folders are created parent-first. IDs returned by creation are added to the in-memory folder map and used for child folders and uploads. The final step checks that the source destination folder ID is available; it does not re-list folders independently.
- **Deletion:** When enabled, eligible manifest-tracked files are sent to WorkDrive Trash in batches of up to 200 IDs. The app checks the batch response for errors, but no longer re-lists to independently confirm each deletion. Directories are not deleted.
- **Manifest:** After verification and any deletion requests succeed, each source is written with its destination folder ID and matching file metadata. Files missing locally are omitted; skipped files retain their old entries. The app writes a temporary file and atomically replaces the manifest, rather than writing it in place. This write strategy was already present before the optimization.

## 4. Reliability: missing IDs and rate limits

- `3bb1bc7` — `fix: recover missing upload IDs after file uploads`: an upload can succeed without returning an ID. The app lists the destination folder's **direct children**, page by page, using `find_remote_file_in_folder()`—not recursive `list_remote()`—and searches for a unique filename/size match. If there is no exact-size match, a sole filename match can be used, with size verification still required. If the file cannot be uniquely identified, the run stops without updating the manifest.
- `a9d0b4f` — `fix: retry WorkDrive reads on rate limits`: HTTP 429 responses trigger **exponential backoff**: waits of 5, 10 and 20 seconds before retries, or longer when Zoho's numeric `Retry-After` requests it. Persistent rate limiting stops the run. Read timeouts also have retries.

## 5. Visibility and remaining work

- `c28dd63` — `feat: Better logs`: improved run logging and visibility.
- `edbea0e` — `chore: A small script to check status`: `scripts/status-check.py` checks OAuth refresh and performs a small, read-only WorkDrive folder listing.
- Concurrent remote listing was investigated but remained blocked; the initial recursive listing can still take time.
- Files over 250 MB are reported and skipped; large-file uploads are not implemented. Remote-only files are preserved unless deletion is enabled. A first-run same-path/same-size remote match may be assumed present, not content-verified.
