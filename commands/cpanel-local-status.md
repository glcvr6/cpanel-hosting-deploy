---
name: cpanel-local-status
description: Show local project changes relative to the saved hosting manifest
---
# cPanel Local Status

Use MCP tool `cpanel_deploy_plan` for the selected connection. There is no MCP tool named `cpanel_local_status`.

Report NEW, CHANGED, UNCHANGED, and DELETED for currently enabled mappings only. This is read-only and never uploads, downloads, restores, or deletes.

This command intentionally does not scan remote-only changes. Use `/cpanel-remote-status` for that.
