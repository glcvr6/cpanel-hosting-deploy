---
name: cpanel-local-upload
description: Explicit full local-to-remote upload with confirmation.
---
# cPanel Local Upload

Use `/cpanel-local-upload` / MCP tool `cpanel_local_upload` only when the user knowingly wants a full mapped local-to-remote upload.

Before `confirm=true`, show that matching remote files will be overwritten, new local files will be added, and remote-only files will not be deleted. Protection may require confirmation keyword `OVERWRITE`.
