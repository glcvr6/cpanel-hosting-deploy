---
name: cpanel-local-deploy
description: Safely deploy local changes to cPanel.
---
# cPanel Local Deploy

Use `/cpanel-local-deploy` / MCP tool `cpanel_deploy` (usually after `cpanel_deploy_plan`).

- Upload only NEW and CHANGED files after explicit confirmation.
- Protection may require confirmation keyword `OVERWRITE` for CHANGED remote overwrites.
- For local DELETED paths, offer restore / delete-to-trash / keep; remote delete requires keyword `DELETE`.
- Never delete remote-only files and never auto-resolve CONFLICT.
