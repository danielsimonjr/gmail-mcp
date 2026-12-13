# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **`renovate.json`: self-hosted Renovate config for dev dependencies only.** Renovate opens dependency-update pull requests for the bun-managed root, which Dependabot cannot update. This repository commits a build bundle that Renovate cannot rebuild, so runtime, optional and peer dependencies, the `overrides` and `resolutions` pins, and the lock file stay with a human: those dependency types are disabled and lock file maintenance is off. The bundler and the dev dependencies that the source imports (`esbuild`) are also left to a human. A security alert on a runtime dependency opens no pull request. The config sets no day or hour limit: the start time of the Renovate run is the only schedule. At most one pull request is open, and at most one new pull request opens per hour. Non-major `devDependencies` updates form one group. The `github-actions` manager is off (Dependabot owns it), and `engines` and `packageManager` are never bumped.

## [0.5.2] - 2026-12-03

### Security

- **Two advisories in the dependency tree are closed.** `cross-spawn` 7.0.6 (GHSA-ghv9-86vm-4v8m, critical, command
  injection on Windows when a batch file is spawned) came in through the dev dependency `@modelcontextprotocol/client`.
  `qs` 6.16.0 (GHSA-6pq8-jhm2-2vcw, moderate) came in through `googleapis-common`. The parents already allow the fixed
  versions, so no override is needed. The lockfile now holds `cross-spawn` 7.1.2 and `qs` 6.17.1, and the client
  minimum is `^2.4.0`. `cross-spawn` is not in the bundle. `qs` is in the bundle, so `plugin/bundle/index.mjs` is
  rebuilt. `bun audit` reports no vulnerabilities.

### Changed

- **The bundle build gives the same bundle on every machine, and CI checks it.** The package `debug` asks for the
  optional package `supports-color` inside a try block, and no install brings it. A `node_modules` folder above the
  repository supplied `supports-color` and `has-flag`. A build on the author machine therefore held 128 lines
  that a build in a clean checkout did not hold. `scripts/bundle.mjs` now marks `supports-color` as external, and `debug`
  falls back to its basic colors. The script also reads the output file from the variable `BUNDLE_OUT`.
  The new script `scripts/check-bundle-content.mjs` (`bun run check:bundle-content`) builds the bundle into a temp
  file and compares the temp file with `plugin/bundle/index.mjs`. The CI job runs the script on Ubuntu and Windows
  after the install.
  Before this change no check read the committed bundle. The rebuilt bundle starts and reports version 0.5.1, as
  before. The rebuilt bundle reaches the installed plugin with the next version bump.

## [0.5.1] - 2026-10-24

### Security

- **The server bundle carries the fixed MCP server SDK and zod.** `bun audit` reported 14 advisories on this tree
  (6 high, 7 moderate, 1 low) and reports none after this change. `bun.lock` moves `@modelcontextprotocol/server`
  and its dependency `@modelcontextprotocol/core` from 2.0.0 to 2.3.0 and `zod` from 4.5.4 to 4.6.6. Both are
  runtime dependencies, so the new `plugin/bundle/index.mjs` contains them. The declared ranges (`^2.0.0` and
  `^4.0.0`) already admitted the fixed versions.
  - Server SDK, fixed in 2.3.0 (affected `>=2.0.0 <2.3.0`): GHSA-jm63-cq47-j5jp (high), GHSA-46jr-4wx8-v453
    (high) and GHSA-rvq5-wwqv-78pq (moderate). Their titles name HTTP clients, HTTP requests and bearer
    authentication. This server serves over stdio only, so the bundle held no path that those titles describe;
    the dependency moves anyway.
  - `zod`, fixed in 4.6.6: GHSA-mrhx-c7xc-m3w5 (high), memory exhaustion while validating oversized constrained
    collections.
  - Development dependencies, none of them in the bundle: `@modelcontextprotocol/client` (2.0.0 to 2.3.0, used by
    the protocol test only) with GHSA-6qxp-vccf-f47h (high) and GHSA-6prh-2h8m-c8cw (moderate); `source-map-js`
    (1.2.1 to 1.2.2) with GHSA-68fv-2mgg-jv7q (high); and `vite` (8.2.2 to 8.2.4, with its `launch-editor`) with
    GHSA-587h-7wmj-h5pm (high), GHSA-698v-4r3x-3vcv, GHSA-r825-w8mm-5pxw, GHSA-rq7h-c2jc-7f22 and GHSA-vfpm-58rq-9qcg
    (moderate), and GHSA-9jrq-w75r-8gcw (low).
  - `uuid` 9.0.1 (GHSA-w5hq-g745-h8pq, moderate, missing buffer bounds check in `v3`, `v5` and `v6` when a buffer is
    passed) comes only through `@google-cloud/local-auth`, whose latest release (3.0.1) pins `google-auth-library`
    9 and so `gaxios` 6, and `gaxios` 6 pins `uuid` `^9.0.1`. `bun audit fix` cannot cross that range. The new
    `overrides` entry `"uuid": "^11.1.1"` in `package.json` resolves it to 11.1.1. The plugin bundle has no `uuid`
    section (`googleapis` brings its own `gaxios` 7, which uses `crypto.randomUUID`); the entry matters only for the
    `gmail-mcp-auth` command, where `gaxios` 6 calls `uuid.v4()` and nothing else. The module loads and
    `v4()` returns a 36-character id under the override; the OAuth flow itself was not run.
  - Measured on the rebuilt bundle over stdio, with an empty configuration folder: the server reports `0.5.1`,
    lists the same 24 tools as the previous bundle (same hash of the sorted names), and answers an unknown tool
    name with the same error. The previous bundle rebuilds byte for byte from the previous lock when built at the
    path depth of the original build, so the new bundle differs only by `zod`, the server SDK, the version string
    and the identifier renames that `esbuild` makes when a module gains a name. `typecheck`, `build` and `vitest`
    (15 files, 99 tests) pass.
  - The plugin reaches this fix through its own version: `plugin/.claude-plugin/plugin.json` moves to 0.5.1, which
    is the version the bundle reports.

## 2026-10-01

- **Removed the dead root `npm` Dependabot entry.** No dependency-update ecosystem works on a
  Bun-managed root right now: `bun` fails with "Unsupported bun.lock 'lockfileVersion' 2" and `npm`
  aborts during file fetching with "npm_and_yarn ecosystem cannot update bun.lock". Each error
  recommends the other. Measured fleet-wide 2026-10-01: 19 dead updater jobs. The entry was failing
  weekly and proposing nothing, so it was removed and the reason recorded in `dependabot.yml`.
  Security alerts are unaffected; automated remediation is what stops. `github-actions` updates
  continue.

## [0.5.0] - 2026-09-17

### Changed

- **Bun pinned to 1.4.2** in `packageManager`, `engines.bun` and the CI workflow.
  All three move together: a manifest pin that CI does not honour describes an
  install nobody performs.

### Fixed

- **The protocol test pinned the version it then asserted, so it could not fail.**
  `tests/protocol.test.ts` opened the client with
  `versionNegotiation: { mode: { pin: "2026-07-28" } }` and asserted the negotiated
  version equalled `"2026-07-28"`. A pin is echoed back, so the assertion restated its
  own input and passed while the built server negotiated `2025-11-25`. The test now
  opens an UNPINNED client and asserts against `LATEST_PROTOCOL_VERSION`, so it fails
  when the real negotiated version moves.

- **Corrected the `2026-07-28` protocol claim in README, `src/index.ts` and the 0.4.0
  entry.** Verified by probing the shipped `bundle/index.mjs` over stdio with a real
  `initialize` + `tools/list`: `negotiated: 2025-11-25 | tools/list: 24`.

### Changed

- `vitest` 4.1.11 -> 5.0.0, with `bun.lock` regenerated under Bun 1.4.2 (Dependabot
  uses the npm ecosystem and does not touch the Bun lockfile, so CI failed at
  `bun install --frozen-lockfile` before any test ran).

### Known

- An UNPINNED client negotiates the **legacy** era against this server while still
  agreeing on `LATEST_PROTOCOL_VERSION`. The old test hid this by pinning. Recorded,
  not changed -- protocol behaviour is an ADR-level call.

## [0.4.0] - 2026-09-05

### Changed

- **Bun toolchain for TypeScript development.** Install and scripts use Bun
  (`bun install`, `bun run …`); `packageManager` / `engines` declare Bun ≥1.4 and
  Node ≥24. Node remains the MCP server runtime — the Claude Code plugin still
  launches `node …/bundle/index.mjs`. Docs and the `bundle` script no longer
  assume npm/Node for the toolchain.

- **MCP SDK v2 (package major).** Upgraded from
  `@modelcontextprotocol/sdk` v1 to `@modelcontextprotocol/server` v2 and replaced
  the hand-wired `server.connect(StdioServerTransport)` entry with `serveStdio`, which
  negotiates the connection era on open, while still serving legacy clients on the same
  stdio transport. The negotiated PROTOCOL version is `2025-11-25`
  (`LATEST_PROTOCOL_VERSION`), not `2026-07-28` -- the package major and the protocol
  version are separate facts, corrected 2026-09-07 after probing the built artifact.
  Added protocol integration tests covering negotiation and tool listing.

## 0.3.3 — 2026-08-22

- **Rebuilt the bundle for googleapis 176.** Dependabot auto-merged #38 (174.0.1 ->
  176.0.0, a MAJOR bump) and CI passed, but CI does not rebuild `bundle/index.mjs` and
  this repo has no staleness gate — so the file the plugin actually LOADS stayed
  11030+/7987- behind, still carrying googleapis 174 while the lockfile said 176.
  Verified before rebuilding: 14 files / 97 tests pass on 176, typecheck clean.

### ⚠ RELEASE ORDER: bump the version BEFORE rebuilding the bundle

The first 0.3.3 commit built the bundle and *then* bumped the manifests, so the shipped
artifact reported **0.3.2** while `.claude-plugin/plugin.json` — which keys the plugin
cache — said 0.3.3. The bundle embeds `VERSION` at build time.

**This is the second time.** c65af02 records "the 0.3.2 entry claimed the bundle reports
0.3.1". Repeating it is the tell that the ORDER is the rule, not the care taken:

    bump package.json + .claude-plugin/plugin.json  ->  bun run bundle  ->  commit all

A rebuild before the bump embeds the old string, and matching version numbers in the
manifests prove nothing — that is exactly what goes stale. Caught here by a staleness
sweep across every bundle-shipping repo, not by noticing.

### Changed

- **The plugin now lives in `plugin/`.** The marketplace entry installed the whole
  repository root. The root carries `package.json` and `bun.lock`, so Claude Code's
  installer ran `bun install --frozen-lockfile --ignore-scripts` on every install, and
  the cached plugin held **321.4 MB** of `node_modules` (355.8 MB total) — typescript,
  vitest, esbuild and the `@modelcontextprotocol/client` test stack, none of which the
  shipped server runs. The installer has no omit-dev option, so the only fix is to
  install a directory that has no lockfile.

  `plugin/` now holds `.claude-plugin/plugin.json`, `.mcp.json`, `bundle/` and `skills/`
  and NOTHING else — no `package.json`, no lockfile. The repository root keeps its own
  `package.json` and `bun.lock` for development, and `scripts/bundle.mjs` writes to
  `plugin/bundle/index.mjs`. The marketplace entry must become `git-subdir` with
  `path: "plugin"`.

  `bundle/index.mjs` is fully self-contained: it has **zero runtime externals** —
  `googleapis` and `google-auth-library` are runtime dependencies, but esbuild inlines
  them into the artifact. Verified by copying `plugin/` alone into an empty directory
  (no `node_modules` and no `package.json` anywhere above it) and driving the real server
  over stdio — `initialize` and `tools/list` both succeed and return **24 tools**,
  negotiating `2025-11-25`. Repeated with every non-builtin `import` and `require` denied
  by a loader hook: still 24 tools, zero denials. The guard is failure-capable — a control
  server that does `require("typescript")` under the same guard fails with
  `DENIED_EXTERNAL_REQUIRE: typescript`.

  Version 0.5.0, not 0.4.0. The plugin cache is keyed by version and already holds
  `local-marketplace/gmail-mcp/0.4.0/`, so reusing that number would have reinstalled
  nothing and measured no change.

## [0.3.2] - 2026-08-16

### Fixed

- **The server reported itself as `0.2.0` while shipping as `0.3.1`** — two releases stale.
  `src/index.ts` carried the version as a string literal, so it drifted the moment
  `package.json` moved and nothing compared the two. This is worse than cosmetic:
  `serverInfo.version` is the field used to prove a deploy actually landed, so a stale deploy
  and a healthy one were indistinguishable. The version is now **injected at build time** from
  `package.json`; the literal is gone.

### Added

- **`scripts/bundle.mjs` — the shipped artifact is reproducible again.** `bundle/index.mjs` was
  committed with **no build script and no bundler dependency**, so a source fix could land while
  the plugin kept serving whatever was committed, and no gate would notice because the tests run
  against `src/`. The flags were recovered from the shipped artifact rather than guessed: the
  `__commonJS`/`__toESM` helpers name esbuild, the line-2 `createRequire` banner names the format
  and the shim, and the line-1 shebang names the entry as a bin.
  - **The banner deliberately adds no shebang.** `src/index.ts` already begins with one and
    esbuild preserves it; emitting a second puts `#!/usr/bin/env node` on line 2, which is a
    syntax error rather than a comment. That crashed a sibling repo's first rebuild.
  - Verified by **executing** the rebuilt bundle over MCP stdio, not by diffing it: it reports
    `Gmail-mcp 0.3.2` and lists all 24 tools. 97 tests pass.
  - Released as **0.3.2** rather than re-shipping 0.3.1: the plugin cache is keyed on version,
    so a same-version swap is a no-op that would have deployed nothing — the very mechanism
    that let the stale version sit unnoticed.

## [0.3.1] - 2026-08-15

### Security (2026-08-03)

- `@hono/node-server` 1.19.x -> 2.0.12 (medium, needs 2.0.5), via
  `@modelcontextprotocol/sdk` 1.29.0 -> 1.30.0.

The hono fix required an indirection: the MCP SDK pinned `@hono/node-server`
to `^1.19.9`, so no in-range update could reach 2.x. SDK 1.30.0 widened that
to `^1.19.9 || ^2.0.5` and is itself inside the existing SDK range, so the
fix is lock-only — no manifest change.


### Added

- **Windows CI leg.** CI ran on `ubuntu-latest` only — but Windows is the *production*
  platform for this MCP server (it runs on the user's Windows box), so CI had never once
  tested the OS the server actually ships on. The `build` job now runs a
  `[ubuntu-latest, windows-latest]` matrix.

### Fixed

- **`package.json` was never bumped for 0.3.0, and the repo had no tags at all.**
  The 0.3.0 release commit (`e4f5df3`) moved `.claude-plugin/plugin.json` and the
  marketplace entry but left `package.json` at `0.2.0` and created no tag, so the
  version the plugin cache keys on had nothing behind it — a reserved-but-unshipped
  release. `package.json`, `plugin.json` and the marketplace entry now all read
  `0.3.1`, and `v0.3.0` has been tagged retroactively at `e4f5df3` so
  `git describe` has something to measure against.

---

## [0.3.0] - 2026-07-06

### Added

- **Companion skill** — `gmail` (`gmail-mcp:gmail`, `/gmail`), a
  **safety-tiered** playbook over the 24 tools: read/search is free; send,
  forward, reply, and delete tools are gated behind explicit, in-the-moment
  user confirmation. Ships at `skills/gmail/SKILL.md`.

---

## [0.2.0] - 2026-05-24

### Changed

- **Rewrote in TypeScript** on `@modelcontextprotocol/sdk` + `googleapis` +
  `@google-cloud/local-auth`. The Python `server.py` is retired; the stale
  GWS wrapper `server.js` is also retired. Invocation changes from
  `python -X utf8 server.py` to `node dist/index.js`. Auth setup is
  `node dist/auth-cli.js` (was `python server.py --auth`). Tool surface
  is 23 existing + 1 new = 24 total.
- **Renamed display to "Gmail-mcp"** (capital G) in README title,
  `package.json` description, and the MCP `Server({name})` constructor.
  Directory and `mcp__gmail__*` tool prefix are unchanged.

### Added

- **Pagination** on `gmail_list_emails`, `gmail_search_emails`,
  `gmail_list_drafts`, and `gmail_list_labels`. Each accepts an optional
  `page_token` parameter and returns `next_page_token` when more pages exist.
- **Attachment metadata** in `gmail_read_email` and `gmail_get_draft`: a new
  `attachments` field lists `[{filename, mime_type, size, attachment_id}]`
  for every attached file.
- **Attachment sending** on `gmail_send_email`, `gmail_reply_email`,
  `gmail_forward_email`, `gmail_create_draft`, and `gmail_update_draft`: an
  optional `attachments: string[]` of local file paths is base64-encoded and
  inserted into the MIME multipart body.
- **New tool `gmail_download_attachment`** — saves an attachment to disk
  (default `~/Downloads/<filename>`); accepts `message_id`, `attachment_id`,
  `filename`, and optional `save_path`.
- **References-chain threading** per RFC 5322 §3.6.4 on `gmail_reply_email`
  and `gmail_create_draft(in_reply_to=...)`. Previously only `In-Reply-To` was
  set; now `References: <orig-References> <orig-Message-ID>` is constructed,
  fixing deep-thread breakage in strict clients.
- **Transient-error retry**: 429/500/502/503/504 are retried up to 3 times
  with exponential backoff. 400/401/403/404 are not retried.
- **Batch delete** on `gmail_delete_emails(permanent=true)` uses Gmail's
  `messages.batchDelete` (one API call) instead of N sequential
  `messages.delete` calls.
- `readOnlyHint` / `destructiveHint` MCP annotations on all 24 tools
  (9 read-only; 6 destructive: `send_email`, `send_draft`, `forward_email`,
  `reply_email`, `delete_emails`, `delete_label`).

### Fixed

- **Sender map mutex.** `withSenderMap` serializes concurrent `scan_labels`
  and `sort_inbox` calls via a Promise-chain mutex, preventing lost updates
  on overlapping writes to `~/.gmail_sorter/sender_map.json`.
- **Corrupted sender map recovery.** Bad JSON in `sender_map.json` is now
  backed up to `.corrupted.<ISO-timestamp>` with a stderr log, and the server
  falls back to an empty map rather than crashing.
- **Stderr logging** on token-refresh failures, map-save failures, and retry
  exhaustion. Previously silent.
- **Consistent error envelope.** All tools return `{status:"error", error:
  "..."}` via a `wrap()` helper — previously Google API exceptions bubbled as
  MCP transport errors.

### Removed

- `server.py` — Python FastMCP implementation.
- `server.js` — stale GWS stdio wrapper.
- `requirements.txt` — Python dependency list.

### Token compatibility

`loadToken` reads both `googleapis`-style tokens (`access_token`,
`refresh_token`, `expiry_date`, …) and legacy `google-auth-oauthlib`-style
tokens (`token`, `scopes[]`, `expiry` ISO string, …). Existing
`~/.gmail_sorter/token.json` files written by the Python implementation are
recognized without modification — no re-auth is needed after upgrading.

### Tests

97 vitest tests across 14 files: state persistence + sender-map mutex +
corruption recovery, auth token loading (both formats), Gmail client
mocking, format/MIME helpers, handler suites for sorting / read / organize /
mark / compose / draft / attachment, tool-definition annotation checks, and
a `TOOLS↔HANDLERS` symmetry smoke test.

---

## [0.1.0] - 2026-04-26 (Python — retroactively versioned)

The complete Python implementation, never tagged as a release.

### Added

- `server.py` — FastMCP server exposing 23 Gmail tools via `google-api-python-client`
  and `google-auth-oauthlib`.
- `--auth` flag on `server.py` to run the one-time browser OAuth flow and
  write `~/.gmail_sorter/token.json`.
- Sender→label habit map at `~/.gmail_sorter/sender_map.json`, built by
  `gmail_scan_labels` and consumed by `gmail_sort_inbox`.
- Optional `gws` credential path fallback:
  `~/.config/gws/client_secret.json`.
- `requirements.txt` listing `google-api-python-client`,
  `google-auth-httplib2`, `google-auth-oauthlib`, `mcp[cli]`, `fastmcp`.
