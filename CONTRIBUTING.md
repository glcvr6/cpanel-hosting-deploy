# Contributing to cPanel Hosting Deploy

Thank you for helping improve cPanel Hosting Deploy.

This project is a Cursor plugin that can modify local and remote files. Contributions that affect deployment, synchronization, deletion, overwrite, backup, recovery, or credential handling require extra care.

## Before you start

1. Read `README.md` and `docs/ARCHITECTURE.md`.
2. Read `docs/SAFETY.md` before changing synchronization or destructive-operation behavior.
3. Read `docs/PROTECTION-TESTING.md` before changing Protection logic.
4. Skim `docs/TROUBLESHOOTING.md` and `docs/COMMANDS.md` for slash-command → MCP tool mapping (local status uses `cpanel_deploy_plan`).
5. Never commit cPanel credentials, API tokens, customer data, production paths, private logs, or generated secrets.
6. Test against a disposable/non-production cPanel account whenever possible.

## Development

The project intentionally has no runtime npm dependency tree. The MCP server uses Node.js built-ins and the Cursor MCP environment.

Run the local checks:

```bash
node --check server/cpanel-mcp.js
node tests/validate-plugin.js
for f in tests/*.js; do node "$f"; done
```

CI currently runs the syntax check plus `tests/validate-plugin.js` on Node.js 20 and 22. The remaining `tests/*.js` files are source/behavior regression guards—run them locally before opening a PR that touches `server/cpanel-mcp.js`.

If you add or change behavior, update the relevant documentation (`docs/`, `commands/`, `CHANGELOG.md` as needed) and `docs/TEST-MATRIX.md`.

## Pull requests

Please keep pull requests focused. A good PR should explain:

- what changed;
- why it changed;
- affected commands/MCP tools;
- safety implications;
- tests performed;
- whether behavior differs between `OFF`, `CUSTOM`, and `SECURED` modes.

For destructive-operation changes, include a reproducible test scenario and expected/actual results.

## Protection testing

Protection is implemented, but v1.11.0 is explicitly entering a broader real-world testing phase. Community testing is welcome. Prefer isolated cPanel accounts and test data.

Never attach credentials or unredacted logs. Redact hostnames, usernames, paths, tokens, cookies, and customer data where necessary.

## Commit style

Use clear, imperative commit messages, for example:

- `fix: prevent stale remote status during sync`
- `docs: expand protection testing guide`
- `test: cover remote deleted reconciliation`

## Reporting bugs

Use the GitHub bug-report template when possible. Include the plugin version, Cursor version, Node.js version if relevant, command used, Protection mode, reproducible steps, expected result, actual result, and sanitized diagnostics.

For security vulnerabilities, do **not** open a public issue. Follow `SECURITY.md`.
