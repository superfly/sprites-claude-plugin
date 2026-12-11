# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This marketplace ships two independent plugins (`fly` and `sprites`). Installing
Fly does not rename, replace, or migrate Sprites; each keeps its own OAuth
connection and commands.

## [Fly 2.0.3] - 2026-12-11

Resubmission after the directory's text check still flagged the safety
reference and `plugin.json`. Manifest version `2.0.3`.

### Changed

- The safety reference describes risky Sprite work without naming a shell
  command, and refers to Claude Code's tool approvals instead of its permission
  policy

### Removed

- `repository` from `plugin.json`, the one web address outside a link field
  the directory names

## [Fly 2.0.2] - 2026-12-11

Resubmission for directory review, whose text check flags install steps, shell
and client commands, web addresses, and words such as settings, credentials,
and hooks anywhere in the plugin folder. Manifest version `2.0.2`.

### Changed

- The smoke skill's arguments are the words `create-sprite` and `keep`, without
  leading dashes
- Skills and references describe Claude Code's plugin manager and MCP server
  list instead of naming its slash commands, and no longer contain web
  addresses
- The plugin README no longer has install, development, or validation
  commands; the repository README has them

### Removed

- `$schema`, `author.email`, and the `fly.io` keyword from `plugin.json`

## [Fly 2.0.1] - 2026-11-16

Resubmission for directory review, which accepts only Markdown, text, JSON,
YAML, and PNG, JPEG, GIF, WebP, or ICO images from organizations that are not
Verified. Manifest version `2.0.1`.

### Removed

- `assets/fly-icon.svg`; the README now shows the bundled
  `.claude-plugin/icon.png`

## [Sprites 0.3.0] - 2026-11-16

Prepared for directory submission, which accepts hooks and mods only from
Verified organizations. Manifest version `0.3.0`.

### Removed

- The `PreToolUse` confirmation hook (`hooks/hooks.json`,
  `scripts/sprites_guard.py`)
- The Sprite Inspector mod and its `/sprites-inspector` command
  (`hooks/register.tsx`, `types/index.d.ts`, `tests/inspector.test.tsx`)

### Changed

- The `sprites` skill's safety reference names each tool call that needs the
  user's approval and when to checkpoint first. This is guidance to Claude
  rather than an enforced prompt; Claude Code's tool approvals and the server's
  authorization still apply
- The plugin no longer needs Python 3 or Claude Code 2.1.287 for the Inspector
  pane

## [Fly 2.0.0] - 2026-11-16

Resubmission for directory review, which accepts hooks and mods only from
Verified organizations. Manifest version `2.0.0`.

### Removed

- The `PreToolUse` confirmation hook (`hooks/hooks.json`,
  `scripts/fly_guard.py`)
- The Sprite Inspector mod and its `/fly-sprites-inspector` command
  (`hooks/register.tsx`, `types/index.d.ts`, `tests/inspector.test.tsx`)

### Changed

- The `fly` skill's safety reference now lists every operation the hook used
  to confirm, and tells Claude to get the user's approval before each one.
  This is guidance to Claude rather than an enforced prompt; Claude Code's tool
  approvals and Fly's server-side authorization still apply
- The plugin no longer needs Python 3 or a minimum Claude Code release for the
  Inspector pane

## [Sprites 0.2.1] - 2026-11-04

Cleanup for directory review. Manifest version `0.2.1`.

### Changed

- The Inspector writes each of its five read-only MCP tool names as a literal at
  the call
- The manifest adds `privacyPolicyUrl` and `termsOfServiceUrl` and drops the
  `types` field; the state declarations stay at the default `types/index.d.ts`
  path

### Fixed

- A `/sprites-inspector` failure now reports the error instead of advice meant
  for plugin authors

### Notes

- Validating this manifest needs Claude Code 2.1.299 or later, and CI validates
  Sprites on that release. The Inspector's documented minimum stays 2.1.287: CI
  still runs its tests there, but that release's validator rejects the manifest

## [Fly 1.0.1] - 2026-11-04

Cleanup for directory review. Manifest version `1.0.1`.

### Changed

- The Inspector writes each of its five read-only MCP tool names as a literal at
  the call
- The manifest adds `privacyPolicyUrl` and drops the `types` field; the state
  declarations stay at the default `types/index.d.ts` path
- The README documents when the Inspector calls each tool, what **Use in chat**
  appends, how the Python hook works, and why both plugins share a publisher

### Fixed

- A `/fly-sprites-inspector` failure now reports the error instead of advice
  meant for plugin authors

### Notes

- Validating this manifest needs Claude Code 2.1.299 or later, and CI tests Fly
  on that release. Releases from 2.1.287 through 2.1.296 still load the plugin,
  but their validator rejects the manifest

## [Fly 1.0.0] - 2026-10-28

Initial standalone Fly plugin for Claude Code. Connects to `https://mcp.fly.io`
with browser OAuth, workflow skills, confirmation hooks, and a read-only Sprite
Inspector. Manifest version `1.0.0`.

### Added

- Fly MCP workflows for authorized apps, Machines, volumes, and app secrets
- Read-only IP and certificate inspection
- Managed Postgres workflows and confirmation guards: cluster listing and
  inspection, plans, backups, databases, extensions, and query diagnostics;
  create/fork clusters, create backups and databases, enable extensions
  (deletion and user/password changes remain unsupported)
- PreToolUse confirmation for billable or disruptive changes, secret updates
  (without echoing values), Managed Postgres query-text reads, Postgres writes,
  and any write-shaped tool the guard has not reviewed
- Status and smoke skills (`/fly:status`, `/fly:smoke`) that respect Managed
  Postgres access and list only authorized resources
- Read-only Sprite Inspector mod (`/fly-sprites-inspector`) over the Fly
  connection, with directory icon and runtime disclosures for submission prep
- Guidance for misleading live MCP responses (for example lease conflicts on
  autostopped Machines, secret-tool errors that look like missing grants, and
  Sprite exec routing gaps)
- Independent marketplace entry alongside Sprites; commands and hooks stay
  scoped to the Fly connection

### Notes

- App creation, full deployment workflows, general Machine configuration
  updates, and organization administration are not currently offered
- Tokens stay in the client's OAuth flow; do not paste API tokens into chat
- The Inspector requires Claude Code 2.1.287 or later for the mod pane

## [Sprites 0.2.0] - 2026-10-02

### Added

- Read-only Sprite Inspector pane as a Claude Code mod (`/sprites-inspector`):
  browse Sprites, services, checkpoints, and recent logs; attach a selected
  Sprite (with `sprite_id`) to the conversation
- Inspector uses the plugin's own Sprites MCP connection; lists again on open
  and focus, does not poll, and prefers listing status over potentially stale
  `get_sprite_info` state
- Pagination and filter fixes so refreshes keep a stable view; checkpoint dates
  stay visible beside long comments
- The Inspector pane requires Claude Code 2.1.287 or later. Older clients load
  the rest of the plugin and skip the pane. CI pins that release for mod
  validation and Inspector tests; the previous pin was Claude Code 2.1.224

## [Sprites 0.1.0] - 2026-08-07

### Added

- Initial Claude Code Sprites plugin connecting to `https://sprites.dev/mcp`
- Browser OAuth, workflow skills, `/sprites:status` and `/sprites:smoke`
- PreToolUse confirmation hooks for destructive or risky remote operations
- Marketplace packaging under `superfly/sprites-claude-plugin`

### Changed

- Safety guard and skill docs aligned with the live Sprites MCP API (service
  exposure via `http_port` on `service_create`; drop patterns for tools that do
  not exist; correct checkpoint `comment` parameter; network policy replace
  semantics)
- Manifests and marketplace metadata tidied for strict `claude plugin validate`,
  with CI pinned to Claude Code 2.1.224
