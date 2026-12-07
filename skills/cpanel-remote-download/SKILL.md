---
name: cpanel-remote-download
description: Explicitly download configured hosting files to local.
---
# cPanel Remote Download

Use `/cpanel-remote-download` / MCP tool `cpanel_download`.

1. Call `cpanel_download` without `confirm=true` (pass absolute `workspace` only if Cursor workspace context is missing).
2. Show every previewed `remotePath` → absolute `localMappedPath` and warn that existing local files may be overwritten.
3. After an unambiguous yes, call again with `confirm: true` and the exact `confirmationToken` from that preview.
4. If the token is invalid or workspace/mappings changed, show the fresh preview and ask again. Never reuse a prior approval for different destinations.

Never bypass workspace-boundary, symlink, or Cursor/plugin install-path protections.
