---
name: cpanel-connections
description: Onboard a workspace and configure cPanel connections and local-to-remote mappings.
---
# cPanel Connections

Use this skill for `/cpanel-hosting-connections`.

First call `cpanel_workspace_state`, then choose a path:

1. New/empty local folder — choose remote folders and use `cpanel_workspace_setup` (`confirm: true`) only for missing/empty local destinations; it never overwrites existing project files.
2. Existing local project — map local folders to remote folders without automatic download; use `cpanel_download` / remote sync later when the user wants content.
3. Existing configuration — offer mapping/connection changes (enable/disable/add/remove).

Users may choose any accessible remote folder. Do not hardcode `public_html`. Never print or expose API tokens.
