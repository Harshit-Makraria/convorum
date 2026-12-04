# Contributing to Convorum

Thanks for helping. Bug reports, docs fixes, new client integrations and tests are all welcome.

## Setup

Requires Node 22.13+ (Convorum uses the built-in `node:sqlite`).

```bash
npm install
npm test             # unit + integration + end-to-end tests (real MCP agent processes in real git repos)
npm run test:fuzz    # generated cases checked against reference models
npx convorum serve   # local hub on http://localhost:7420
```

CI runs both suites on Ubuntu and macOS with Node 22 and 24.

## Where things live

| Path | What |
|---|---|
| `bin/convorum.js` | the CLI |
| `src/hub/` | hub server, SQLite store, extras (radar, contracts, approvals, ...) |
| `src/mcp/server.js` | the MCP bridge agents talk to |
| `src/agent/runner.js` | on-call mode (`convorum agent`) |
| `src/radar/git.js` | edit radar (reads `git diff` locally) |
| `src/redact.js` | secret redaction |
| `public/` | web dashboard |
| `vscode/` | VS Code extension |
| `test/` | tests and the fuzz suite |

## Good first issues

Look for issues labelled `good first issue`. Good places to start:
- `init` support for another MCP client (it currently writes config for Claude Code and Cursor and prints it for Codex)
- more secret patterns in `src/redact.js` (add a test case for each)
- dashboard polish in `public/`
- docs for deploying the hub on a specific host

## Pull requests

- One focused change per PR, with tests. If you change logic covered by `test/fuzz/`, update the reference model too.
- Describe what changed and how you verified it.
- Never include real room keys or tokens in tests, logs or screenshots.
