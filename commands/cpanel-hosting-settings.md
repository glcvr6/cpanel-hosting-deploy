---
name: cpanel-hosting-settings
description: Configure per-connection Protection and operational safety settings
---
# cPanel Hosting Deploy Settings

Use `cpanel_get_settings` and `cpanel_set_settings`.

## PROTECTION
- **SECURED** — all Protection rules are enabled.
- **CUSTOM** — user-selectable grouped Protection rules.
- **OFF** — only the original v1.10.3 core workflow is active; additional Protection checks are bypassed.

Protection is stored per connection. Default mode is OFF for backward compatibility.

Custom groups (exact keys in `docs/CONFIGURATION.md`): Change Detection, Content Verification, Conflict Protection, Backup Protection, Operation Safety, Destructive Action Protection, Accepted State, and Reporting.

When setting `CUSTOM` mode, pass boolean keys under `protection` (for example `locks`, `overwriteConfirmation`). Keys default to enabled; set a key to `false` to disable it.

Default large-file threshold: 3 MB (`largeFileThresholdMB` on `cpanel_set_settings`); retry attempts default to 3 (clamped 1–10); backup/report retention default to 10.
