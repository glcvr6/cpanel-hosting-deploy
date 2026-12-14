---
name: cpanel-remote-status
description: Detect remote-only, remote-changed, and remote-deleted files without modifying the local project
---
# cPanel Remote Status

Read-only remote-to-local comparison via MCP tool `cpanel_remote_status`.

Detect:
- REMOTE NEW — remote file appeared after the saved remote baseline and is not tracked locally
- REMOTE UNTRACKED — remote file exists outside the local tracked baseline (typically present when the first baseline was established)
- REMOTE CHANGED — tracked remote size/mtime differs from the saved remote metadata baseline
- REMOTE DELETED — tracked local file no longer exists on hosting
- CONFLICT — local and remote both appear changed, or an untracked remote path already has a local file; never overwrite automatically

Scope and side effects:
- Compares only currently enabled mappings (disabled mapping history in the manifest is skipped).
- Never uploads, downloads, restores, or deletes project files.
- May write `.hosting/remote-meta.json` when it is safe to accept the current remote observation as the baseline (see `docs/ARCHITECTURE.md`).
- `REMOTE UNTRACKED` is reported for awareness and is **not** a `/cpanel-remote-sync` candidate.

After showing changes, ask whether the user wants to synchronize actionable items. Use `/cpanel-remote-sync` for explicit per-file `sync`/`keep` choices on `REMOTE NEW`, `REMOTE CHANGED`, and `REMOTE DELETED` only.
