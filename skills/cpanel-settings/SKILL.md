---
name: cpanel-settings
description: Configure cPanel Protection modes and operational settings
---
# cPanel Hosting Deploy Settings

Use `/cpanel-hosting-settings` with MCP tools `cpanel_get_settings` / `cpanel_set_settings`. Never expose API tokens.

Protection is per connection:
- `SECURED` — all Protection keys forced on
- `CUSTOM` — keys enabled unless set to `false`
- `OFF` — original v1.10.3 core path (default)

Exact group/key names, clamps, and lock behavior are in `docs/CONFIGURATION.md`. When Protection is `OFF`, deploy/sync/download skip `.hosting/operation.lock`, but manifest, connections-store, and protection-state locks still apply.
