---
name: cpanel-local-status
description: Analyze local project changes for deployment without modifying hosting.
---
# cPanel Local Status

Use `/cpanel-local-status`. There is no MCP tool named `cpanel_local_status`; call `cpanel_deploy_plan` for the selected connection.

Report NEW, CHANGED, UNCHANGED, and DELETED for currently enabled mappings only. Do not scan remote-only changes (use `/cpanel-remote-status`). Never upload, download, restore, or delete.
