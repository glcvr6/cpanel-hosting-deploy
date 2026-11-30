# Configuration

## Connection fields

A connection consists of:

- connection name;
- cPanel host URL (must be `https:`);
- cPanel username;
- cPanel remote root/home path;
- cPanel API token.

The distributed plugin leaves these fields blank.

Connections are stored outside the project at `%APPDATA%/cPanel Hosting Deploy/connections.json` (Windows `APPDATA`, else `~/AppData/Roaming/cPanel Hosting Deploy`), not under `.hosting/`.

In v1, API tokens are encrypted and decrypted with Windows DPAPI. Adding or editing a live token therefore requires Windows. Connection metadata can still be inspected without returning the secret.

## Mappings

Mappings connect a local workspace-relative directory to a remote cPanel directory:

```json
{ "local": "public", "remote": "/home/example/public_html", "enabled": true }
```

Constraints verified in code:

- `local` must be relative to the workspace (no drive letters, UNC roots, or `..` escapes).
- `remote` must stay under the connection `remoteRoot`.
- `enabled: false` keeps the mapping stored but out of status, deploy, sync, and download scope.
- At least one enabled mapping is required for download and workspace-setup flows.

User-selected remote folders are not restricted to a single `public_html` root; the configured cPanel account must simply have access to the selected path. Because arbitrary paths can include system/configuration/mail/log data, select mappings deliberately.

### Enabled vs disabled mappings

Local Status and Remote Status compare only paths that belong to currently enabled mappings. Manifest entries for disabled mappings remain on disk so re-enabling a mapping can resume from prior baseline history, but they are not queried or compared while disabled.

## Exclude patterns

New connections default to excluding:

- `node_modules`
- `.git`
- `.env`
- `logs`

Matching rules:

- A pattern containing `/` matches that relative path and everything beneath it.
- A single path component matches that name anywhere in the relative path.
- Protection backup/report directories and `.zip` files are also ignored.

Tune excludes through connection configuration rather than editing generated `.hosting` state by hand.

## Protection settings

Protection is configured per connection via `/cpanel-hosting-settings` (`cpanel_get_settings` / `cpanel_set_settings`):

- `OFF` — backward-compatible core workflow (all Protection keys treated as disabled);
- `CUSTOM` — selected Protection keys; a key is enabled unless set to `false`;
- `SECURED` — complete Protection policy (all keys forced on).

Default mode is `OFF`.

### Protection groups and keys

Exact group → key names from `PROTECTION_GROUPS` in `server/cpanel-mcp.js`:

| Group | Keys |
|---|---|
| `changeDetection` | `localChanges`, `remoteChanges`, `conflicts`, `newDeleted`, `remoteUntracked` |
| `contentVerification` | `sizeMtime`, `sha256`, `deepCheck` |
| `conflictProtection` | `reviewDiff`, `conflictProtection` |
| `backupProtection` | `backupBeforeDestructive`, `localBackups`, `remoteBackups`, `backupRetention` |
| `operationSafety` | `retry`, `partialSuccess`, `resume`, `locks` |
| `destructiveProtection` | `deleteConfirmation`, `overwriteConfirmation`, `forceConfirmation`, `restoreConfirmation` |
| `acceptedState` | `acceptedDecisions`, `acceptedAutomatic`, `acceptedRevalidate` |
| `reporting` | `reports`, `unknownHandling` |

When Protection is `OFF`, deploy/sync/download skip `.hosting/operation.lock`. Manifest, connections-store, and protection-state locks still apply.

### Related numeric / boolean settings

Defaults and clamps verified in `normalizeSettings`:

| Setting | Default | Notes |
|---|---|---|
| `largeFileThresholdBytes` | 3 MiB | MCP input uses `largeFileThresholdMB`; stored/read as bytes |
| `retryAttempts` | 3 | Clamped 1–10; used when `retry` is enabled |
| `reportRetention` | 10 | Clamped 1–1000 |
| `backupRetention` | 10 | Clamped 1–1000 |
| `autoDeploy` | `false` | Can auto-confirm deploy when accepted LOCAL decisions apply |
| `verifyAfterSync` | `false` | Requests post-sync verification when content verification is enabled |
| `verifyMethod` | `sha256` | Stored as a string |

Local backups live under workspace `sync-backup/`; reports under `sync-reports/`; remote backups under `.cpanel-sync-backup/`. Those paths (and `*.backup` markers) are ignored by Protection path filters so they do not re-enter status/deploy plans.

## Plugin install variables (optional bootstrap)

`.cursor-plugin/plugin.json` exposes optional Cursor plugin variables that become process env for the MCP server. Verified consumers in `server/cpanel-mcp.js`:

| Variable | Effect |
|---|---|
| `CPANEL_CONFIG_CONNECTION_NAME` | Name used when bootstrapping or renaming the single `Default` connection |
| `CPANEL_CONFIG_HOST` | HTTPS cPanel host |
| `CPANEL_CONFIG_USERNAME` | cPanel username |
| `CPANEL_CONFIG_REMOTE_ROOT` | Account remote root |
| `CPANEL_CONFIG_API_TOKEN` | API token (Windows DPAPI encryption on store) |

Bootstrap creates a connection only when the store is empty **and** all of host/username/remoteRoot/apiToken are set. Prefer interactive `/cpanel-hosting-config` for day-to-day setup. Leave tokens blank in distributed configs; never commit real values.

## Credentials

Never store credentials in this repository. Never paste an API token into an issue, pull request, README, test fixture, or log.

## Related docs

- `docs/TROUBLESHOOTING.md` — common setup and runtime pitfalls
- `docs/SAFETY.md` — destructive-operation and state-safety rules
- `docs/COMMANDS.md` — slash command → MCP tool mapping
