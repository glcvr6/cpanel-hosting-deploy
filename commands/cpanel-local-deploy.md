---
name: cpanel-local-deploy
description: Safely deploy local changes to cPanel
---
# cPanel Local Deploy

1. Call `cpanel_deploy_plan` first and show NEW / CHANGED / DELETED.
2. Require explicit confirmation before calling `cpanel_deploy` with `confirm: true`.
3. Upload only NEW and CHANGED files. When Protection guards overwrites, send confirmation keyword `OVERWRITE`.
4. For each local DELETED path, ask Restore / Delete-to-cPanel-Trash / Keep. Remote delete requires keyword `DELETE` in that file's `deletionActions` entry.
5. Never delete remote-only files and never auto-resolve CONFLICT.
