# CLAUDE.md - spectre-shell-router

## Verified TODO Completion Workflow

For every TODO item Claude Code completes, use this sequence in the same change:

1. Keep the item in `TODO.md` while implementation or verification is in progress.
2. Confirm every acceptance criterion is met and the repository's required tests and validation gate pass.
3. Only after verification passes, remove the completed item from `TODO.md` immediately; do not leave it active or checked off.
4. Update `CHANGELOG.md` under `[Unreleased]` as usual, update the applicable `ROADMAP.md` shipped/status table and phase text, and update every other affected status or dependency reference.

If implementation is incomplete or any required check fails, keep the TODO item open and do not describe the work as shipped.

## Project Identity

**Package:** `@phcdevworks/spectre-shell-router`
**Human owner:** Bradley Potts
**Primary AI developer:** Claude Code

`@phcdevworks/spectre-shell-router` is a minimal, zero-dependency, framework-agnostic client-side router for Spectre applications. It maps URL paths to lazy page modules, renders into a root `HTMLElement`, and manages page lifecycle via `render` / `destroy` hooks.

Single source file: `src/index.ts`. Keep it lean.

This file is the authoritative guide for Claude Code operating in this repository. Read it before touching any source file.

## Multi-Agent Team

Full roster, authority table, and PR requirements: [AGENTS.md](AGENTS.md).
Claude Code is the lead implementation authority for all routing behavior,
source changes, and architecture. Resolve scope conflicts by referencing
`AGENTS.md` first.

## Git Access — Read-Only

**Claude Code has read-only git access in this repo, as part of a companywide
policy.** Claude Code must not run `git commit`, `git push`, `git tag`, or
any other git command that changes the repository, its refs, its configuration, or a remote — here. This supersedes the
prior commit/push/tag grant described in [AGENTS.md](AGENTS.md). OpenAI
Codex now executes all git operations for this repo; see
[AGENTS.md](AGENTS.md) and [CODEX.md](CODEX.md).

When work is ready, Claude Code runs `npm run check`, then stops short of any mutating git command and hands off to Codex (or Bradley Potts) with a summary of
files changed and validation performed. Codex cuts a release only when Bradley Potts says to get this repo ready for release; npm publishing
remains with Bradley Potts.

## Pull Request Creation

Claude Code hands validated changes to Codex (or Bradley Potts) for commit
and push directly to `main`. Other branches and pull requests require an
explicit exception from Bradley Potts. Claude Code never executes git.

---

## Claude Code Owns

As the lead development agent, Claude Code is responsible for:

- Feature implementation and bug fixes in `src/index.ts`
- Refactors and architecture improvements within the router boundary
- Test coverage and test quality across `tests/`
- Code quality, TypeScript type safety, and coding standards enforcement
- Build reliability and CI troubleshooting
- Developer workflow improvements
- Final pre-handoff validation — `npm run check` must pass clean

When a task falls outside this list (docs, changelog, release version, config hygiene),
check `AGENTS.md` for the owning agent before acting.

---

## Development Workflow

```bash
npm install           # install dependencies
npm run check         # full validation gate — must pass before any handoff
```

Key scripts:

```bash
npm run check          # Full verification: typecheck + lint + build + test + check:version-sync + check:ecosystem
npm run typecheck      # Source, tests, scripts, and TypeScript configs
npm run lint           # ESLint
npm run lint:fix       # ESLint with auto-fix
npm run build          # tsc emit to dist/
npm test -- --run      # Vitest once (no watch)
npm run format         # Prettier across all source files
npm run check:version-sync  # README version matches package.json
npm run check:ecosystem  # spectre-manifest validation only
npm run release:propose  # Preview the next version from CHANGELOG [Unreleased] (no file changes)
```

`npm run check` is the gate. All must pass before handoff.

## File Structure

```
src/index.ts          — entire router implementation (types + Router class)
tests/
  setup.ts                       — shared jsdom test setup
  router.test.ts                 — core unit tests
  reliability.test.ts            — error path and edge-case tests
  stress.test.ts                 — race conditions and rapid-navigation tests
  audit.test.ts                  — audit-found edge cases (404 sync, guard cancel, hash init)
  navigation-regressions.test.ts — regression tests for fixed navigation bugs
  base-path.test.ts              — `basePath` deployment support
  lean-performance.test.ts       — Phase 6 surface (guard context, shadow DOM, catch-all, preload, current)
  release-version.test.ts        — `scripts/propose-version.ts` release proposals
scripts/              — TypeScript release and README version-sync tooling
dist/                 — build output (gitignored, published to npm)
```

## Edit Permissions

Follow the shared edit-permission table in `AGENTS.md`. For Claude Code, the key rule is that
`src/index.ts` is the implementation authority. All routing changes start there. `dist/` is
always regenerated — never hand-edited.

## Package Scope

Router scope and working boundaries are defined in `AGENTS.md` under "Responsibility Boundary"
and "Core Rules". Claude Code must keep this package focused on routing primitives only.

## Coding Standards

- TypeScript strict mode — all types must be explicit
- Zero runtime dependencies — browser APIs only
- No comments unless the WHY is non-obvious; never comment the WHAT
- Follow the existing Prettier config (`.prettierrc`): single quotes, no semi, 100-char width
- Keep tool config files in TypeScript where the tool supports it (e.g. `vitest.config.ts`)
- All new behavior needs a test in the appropriate test file

## Test Strategy

- `router.test.ts`: core contract — matching, params, query, lifecycle, link interception, popstate
- `reliability.test.ts`: failure paths — loader throws, destroy throws, trailing slashes, rapid popstate
- `stress.test.ts`: race conditions — rapid-fire navigates, overlapping async loaders, back/forward
- `audit.test.ts`: audit-found edge cases — unmatched-path state, guard cancellation, hash-mode initial load
- `navigation-regressions.test.ts`: one regression test per fixed navigation bug
- `base-path.test.ts`: `basePath` matching, URL generation, and link interception
- `lean-performance.test.ts`: Phase 6 features — guard context, shadow DOM links, redirect cap,
  catch-all, fragment scrolling, `router.current`, `router.preload()`
- `release-version.test.ts`: release-proposal tooling in `scripts/`

Tests run against jsdom (see `vitest.config.ts`). Use `vi.fn()` mocks for render/destroy hooks.

## Handoff Protocol

When implementation is complete, communicate clearly before stepping back:

1. State that `npm run check` passes — never assume it's implied.
2. List which files changed and whether any public API types (`Route`, `Router`, `RouteContext`,
   `PageModule`) were added, changed, or removed.
3. Flag any `README.md` or `CHANGELOG.md` updates needed — Codex owns those.
4. Note remaining risk or deferred items.

This gives Codex and Bradley a clean, reviewable summary to work from.

## Publishing

Codex prepares and cuts releases: version bump, changelog versioning, tag,
and GitHub Release — see the release-readiness checklist in `CODEX.md`
(verify CI, README/API sync, CHANGELOG format, semver, and no unexpected
runtime dependencies). `prepublishOnly` runs `npm run check`. `npm publish`
stays with Bradley Potts regardless of who prepares the release. Versioning
follows semver.

## What This Package Does Not Own

Shared ownership boundaries live in `AGENTS.md`. Claude Code must keep this package focused on
routing primitives — URL matching, navigation, lifecycle, and History API. The following are
explicitly out of scope:

- Application state or reactive signals
- Rendering logic beyond clearing the root element
- Styling or design tokens
- Server-side rendering or file-based routing
- Framework-specific adapters

## Gotchas

- `dist/` is always regenerated by `npm run build`. Manual edits are immediately overwritten.
- Race-condition safety is implemented via a monotonic `currentNavId` counter. Any change to
  async navigation flow must preserve this invariant.
- `beforeNavigate` must call `next()` to proceed; if it never calls `next()`, navigation is
  silently cancelled and the URL reverts.
- Hash mode changes how `router.href()` returns paths — include `#/` prefix in hash mode.

## Roadmap

See `ROADMAP.md`. Phases 1 through 6 are complete, through 1.6.0's guard-aware
navigation, catch-all routes, `router.preload()`, and `router.current`. No active phase is open;
new routing surface is planned proactively, not only on downstream request.
