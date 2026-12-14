---
name: cpanel-remote-status
description: Detect remote changes without modifying the local project.
---
# cPanel Remote Status

Use `/cpanel-remote-status` / MCP tool `cpanel_remote_status` for the selected connection.

Report REMOTE NEW, REMOTE UNTRACKED, REMOTE CHANGED, REMOTE DELETED, and CONFLICT for currently enabled mappings only. Never upload, download, restore, or delete project files.

`REMOTE UNTRACKED` is informational and is not a remote-sync candidate. Offer `/cpanel-remote-sync` only for REMOTE NEW / CHANGED / DELETED after the user reviews the status output.
