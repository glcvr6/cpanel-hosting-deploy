# Architecture

cPanel Hosting Deploy is a Cursor plugin composed of Cursor commands/rules/skills plus a local MCP server.

## Components

```text
Cursor
  |
  +-- commands/        User-facing slash commands
  +-- skills/          Workflow instructions
  +-- rules/           Persistent deployment/safety guidance
  +-- mcp.json         MCP server registration
  |
  `-- server/cpanel-mcp.js
          |
          +-- connection/config state
          +-- cPanel API/Fileman operations
          +-- local manifest and SHA-256 tracking
          +-- local deployment planning
          +-- remote status/synchronization
          `-- Protection policy layer
```

## Workspace resolution

The MCP server resolves the active project root at startup and for scoped operations. Preferred sources, in order:

1. `WORKSPACE_FOLDER_PATHS` (Cursor workspace context; supports multi-root JSON/list forms)
2. `CURSOR_PROJECT_DIR`
3. `CURSOR_WORKSPACE`
4. `VSCODE_CWD`

Unresolved `${workspaceFolder}` placeholders are ignored. Cursor application and plugin installation directories are rejected. The server does **not** fall back to `process.cwd()`, because a globally started plugin MCP process may be running inside Cursor's install tree.

`cpanel_download` can accept an absolute `workspace` override when Cursor does not expose workspace context. That override is validated the same way: absolute path, existing directory, inside the intended project, never a Cursor/plugin install path.

## State model

The plugin maintains a local manifest under `.hosting/manifest.json`. The manifest provides the baseline used to classify tracked files as `UNCHANGED`, `CHANGED`, `NEW`, or `DELETED`.

Remote status additionally distinguishes:

- `REMOTE NEW` — remote file appeared after the saved remote baseline and is not tracked locally;
- `REMOTE CHANGED` — tracked remote size/mtime differs from the remote metadata baseline;
- `REMOTE DELETED` — tracked local file exists but the remote file is gone;
- `REMOTE UNTRACKED` — remote file exists outside the tracked local baseline (commonly files already present when the first remote baseline was established);
- `CONFLICT` — local and remote both diverged from the shared baseline, or an untracked remote path already has a local file.

Local and remote status compare only paths that belong to **currently enabled** folder mappings. Manifest entries for disabled mappings are retained but skipped so unrelated folders cannot block status.

`cpanel_remote_status` may update `.hosting/remote-meta.json` when `advanceBaseline` is allowed and no actionable differences remain. With Protection `OFF`, `REMOTE UNTRACKED` counts as a difference and blocks that quiet baseline accept. With `CUSTOM`/`SECURED`, untracked-only results do not block baseline accept so a clean protected status can still record the observation while continuing to report untracked files. `cpanel_remote_sync` always refreshes comparison with `advanceBaseline:false`, and its sync candidates are only `REMOTE NEW`, `REMOTE CHANGED`, and `REMOTE DELETED` — never `REMOTE UNTRACKED` or `CONFLICT`.

## Persisted state and concurrency

State lives in two places:

1. **Shared connection store** (outside the project): `%APPDATA%/cPanel Hosting Deploy/connections.json` on Windows (`APPDATA`, else `~/AppData/Roaming/cPanel Hosting Deploy`). Guarded by `connections-store.lock` in the same directory.
2. **Per-workspace `.hosting/`** under the resolved project root:
   - `manifest.json` — local SHA-256 deployment baseline
   - `remote-meta.json` — remote size/mtime observation baseline
   - `protection-state.json` — accepted Protection decisions
   - `manifest.lock`, `protection-state.lock`, `operation.lock` — concurrency locks

Related workspace artifacts (ignored by Protection path filters so they do not re-enter plans):

- `sync-backup/` — local pre-destructive backups
- `sync-reports/` — operation reports when reporting is enabled
- remote `.cpanel-sync-backup/` — remote backup tree under the connection

State writes use atomic temporary-file replacement. Read-modify-write transactions that concurrent MCP processes can touch are serialized with dedicated locks.

Locks record `operation`, `pid`, `createdAt`, and a `lockId`. A waiter may remove a lock only when the recorded PID is dead (`ESRCH`) and then create its own. Cleanup unlinks a lock only when the on-disk `lockId` still matches the owner that acquired it.

`withOperationLock` (deploy, upload, sync, download, workspace-setup) runs only when Protection enables the `locks` setting. Manifest, connections-store, and protection-state locks always apply.

## Remote safety and recovery

Remote status snapshots carry size/mtime metadata through planning. Before sensitive overwrite, restore, delete, or synchronization actions, the live remote state is revalidated against the decision snapshot. A mismatch fails closed instead of silently acting on newer remote content.

Partial synchronization updates the remote baseline only for files that were successfully synchronized. Interrupted operations therefore remain detectable rather than being marked successful prematurely.

## Protection layer

v1.11.0 adds a policy layer around the existing core workflows:

- `OFF` — original v1.10.3 core path;
- `CUSTOM` — selected Protection groups;
- `SECURED` — complete Protection policy.

The Protection layer is intentionally designed so the core deployment engine remains separate from policy decisions. Exact group/key names, defaults, and clamps are catalogued in `docs/CONFIGURATION.md`.

## Remote operations

The plugin uses cPanel API/Fileman capabilities available to the configured account. Remote deletion uses cPanel's trash operation rather than an irreversible filesystem deletion where the API supports that path.

### Explicit remote download

`cpanel_download` is a two-step operation:

1. **Preview** — lists every enabled mapping as `remotePath` → absolute `localMappedPath`, reports the resolved workspace source, and returns a `confirmationToken` hashed from connection name + workspace + mapping destinations.
2. **Confirm** — requires `confirm: true` and the matching token. Changing the workspace or mappings invalidates the token.

File bytes are fetched with authenticated Fileman `get_file_content` UAPI first (byte-preserving Latin-1 round-trip plus size validation). If that path fails, the server tries the legacy `/download` route and surfaces both errors when the fallback also fails. Writes stay inside the active workspace, reject symlink escapes, and refuse Cursor/plugin installation destinations. Manifest updates for successful files run under the manifest lock; failed files are reported without pretending the whole download succeeded.

cPanel API requests use a 120-second timeout.

### Workspace setup from hosting

`cpanel_workspace_setup` is an onboarding path, not a general download:

- Requires `confirm: true` and at least one enabled mapping.
- Each local target must be missing or an empty directory; non-empty folders are rejected.
- Remote mappings must sit under the connection `remoteRoot` (not the root itself).
- Downloads use the legacy `/download` route with `wx` local creates; mappings persist only after a successful run.
- For ongoing overwrite-capable pulls, use `cpanel_download` instead.

## Design principle

The system favors explicit user decisions over hidden reconciliation. In particular, remote-only files are not silently deleted, conflicts are not silently resolved, and destructive operations require explicit confirmation according to the active Protection policy.
