# Changelog

All notable changes to this project will be documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the versioning reflects package releases published to npm.

## [Unreleased]

### Added

- A manual `Publish to npm` GitHub Actions workflow publishes a tagged release
  through npm Trusted Publishing (OIDC), so no npm token is stored. It refuses
  to publish a version without a `v<version>` tag or one already on npm.
  Trusted Publishing must be configured for this package on npmjs.com before
  the first run.

### Changed

- Updated the TypeScript 7 native compiler tooling to 7.1.2 and refreshed
  compatible transitive development dependencies.
- Brought the repo to the companywide repo standard (`REPO_STANDARD.md` in both
  HQ roots, 2026-12-15): standard `.editorconfig`, `.gitattributes`, and
  `.claude/settings.json`, Dependabot config, and issue templates; every agent
  guide carries the required sections; guides name Claude Code without a model
  ID. Added `.codex/README.md` and a release-readiness playbook. Retired issue
  templates `docs_request.md`; their standard replacements cover them.
- Google Antigravity replaces Google Jules as the bounded automated-maintenance
  agent (Bradley Potts, 2026-12-15), with the same scope and commit authority:
  `JULES.md` is now `ANTIGRAVITY.md`, and every agent guide names Antigravity.
- CI uses `actions/checkout@v7`, matching the other npm packages.
- Claude Code now has read-only git access here, as companywide (Bradley
  Potts, 2026-12-12): it may read status, diffs, and history, and every
  mutating git command stays denied in the agent guides and
  `.claude/settings.json`. Codex still executes all commits and pushes.

## [1.6.0] - 2026-10-17

**Release Title:** Guard-Aware Navigation and Catch-All Routing

Contract change type: additive

### Added

- `NavigationContext` now carries `params`, `query`, and `meta` (shallow-merged across a nested
  route chain, child keys winning). Routes are matched before `beforeNavigate` runs, so guards
  can act on route metadata such as `meta.requiresAuth`.
- Catch-all route segments: a trailing `*` matches the rest of the path (zero or more segments)
  into `params['*']`. `path: '*'` serves an in-place 404 without changing the URL, and
  `router.href()` accepts a `'*'` param. A `*` anywhere but the final segment, or on a route
  with child routes, throws at construction.
- `router.current` — read-only getter for the most recently rendered `RouteContext`; `null`
  before the first render, after an unmatched or failed navigation, and after `destroy()`.
- `router.preload(path)` — best-effort warm-up that runs every loader in the matched chain
  without rendering. Unmatched paths and loader failures resolve silently; the signal passed to
  preloading loaders is aborted on `destroy()`.
- `navigate(path, { state })` and `replace(path, { state })` attach caller state to the history
  entry (new exported `NavigateOptions` type).
- `RouteParams<'/users/:id'>` — exported type-only helper that infers param keys from a path
  string, including `'*'`. No runtime cost.

### Changed

- Updated development tooling, including the ecosystem manifest validator, ESLint, TypeScript
  ESLint, Vitest, jsdom, and transitive packages, and aligned the CI validation matrix with the
  toolchain's Node.js requirements. The published package's Node.js engine range is unchanged.
- Push navigations to a URL with a fragment (e.g. `/guide#install`) scroll the matching element
  into view instead of scrolling to the top, when `scrollRestoration` is enabled in history mode.
- `back()` and `forward()` now throw after `destroy()`, matching `navigate()` and `replace()`.
- Route path patterns are split once at construction instead of on every navigation.

### Fixed

- Link interception now resolves the clicked `<a>` through `event.composedPath()`, so links
  rendered inside shadow roots (e.g. Spectre web components) are routed instead of triggering a
  full page load.
- A `beforeNavigate` guard that keeps redirecting is stopped after 10 consecutive redirects:
  `onError` receives a "Redirect limit" error and the URL reverts to the current route, instead
  of looping forever.

## [1.5.1] - 2026-10-12

**Release Title:** Hash Fragment Navigation Fix

Contract change type: semantic change

Release impact: patch

### Changed

- Standardized the package summary against the approved PHCDevworks product
  description.
- Updated the development toolchain, including ESLint, TypeScript ESLint, Vitest, jsdom,
  Prettier, Node.js types, globals, and the declared npm package-manager version.
- Expanded contributor governance for an additional development assistant and clarified that
  future routing work may be planned proactively within the package boundary.

### Fixed

- Ignore browser `popstate` events caused by ordinary in-page fragment links in hash mode, so
  anchors such as `#section` do not trigger route navigation.

## [1.5.0] - 2026-09-06

**Release Title:** Routing Reliability, Base Paths, and Cancellable Loaders

Contract change type: additive

### Added

- Added `RouterOptions.basePath` for deploying an app under a URL prefix (e.g. `/portal`) —
  stripped before route matching and re-applied by `navigate()`, `replace()`, `href()`, and
  link interception.
- `Route.loader` now receives an `AbortSignal`, aborted when a navigation is superseded by
  another before the loader resolves (or on `router.destroy()`), so expensive in-flight work
  (e.g. `fetch()`) can be cancelled. Existing loaders that ignore the argument are unaffected.

### Changed

- Updated development tooling to ESLint 10.10 and Vitest 5.0.

### Fixed

- Handle malformed path encoding through `onError` and the configured error route instead of
  producing an unhandled rejection.
- Clean up rendered parent pages when a required nested routing outlet is missing.
- Preserve the full previous URL, including query strings and fragments, when a navigation
  guard cancels navigation in history or hash mode.
- Invoke `onError` for unmatched routes even when no error route is configured.

## [1.4.0] - 2026-08-10

**Release Title:** Nested Routing

Contract change type: additive

### Added

- Added nested routes through `Route.routes`, including relative child paths, index routes,
  merged ancestor parameters, named child route URL generation, persistent parent layouts,
  and deepest-first lifecycle cleanup.

### Changed

- Refreshed development dependencies and simplified roadmap and TODO tracking around remaining
  production-readiness work.

## [1.3.0] - 2026-07-21

Release Title: TypeScript 7 Compatibility

Contract change type: additive

### Changed

- Added a `typescript` peer dependency range, `^5.0 || ^6.0 || ^7.0`, adding
  TypeScript 7 support alongside TypeScript 6. Internal tooling
  (ESLint/typescript-eslint) runs against TypeScript 6 via an
  `npm:@typescript/typescript6` alias since `typescript-eslint` does not yet
  support TypeScript 7's programmatic API; TypeScript 7's native compiler is
  available via the `@typescript/native` devDependency alias. Bumped
  `typescript-eslint` to `^8.65.0`.

## [1.2.0] - 2026-07-07

Release Title: Production Readiness and Ecosystem Manifest

Contract change type: additive

### Added

- **`errorRoute` option on `RouterOptions`**: when a `loader` throws or no
  route matches, the router navigates to `errorRoute` (via `replace()`)
  instead of silently clearing the outlet. Throws at construction time if
  `errorRoute` does not match an existing route path.
- **`onError(error, context)` callback**: fires whenever a `loader` throws or
  no route matches, regardless of whether `errorRoute` is configured, so apps
  can log or report errors without requiring a redirect.
- **`router.back()` / `router.forward()`**: thin wrappers around
  `history.back()` / `history.forward()`.
- **`router.replace(path)`**: navigates to `path` using `history.replaceState`
  instead of `pushState`, so no new history entry is added. Same
  race-condition guard as `navigate()`.
- Added `@phcdevworks/spectre-manifest` as a devDependency.
  `spectre.manifest.json` at the repo root declares this package's ecosystem
  role, layer, exports, and allowed dependency targets. `check:ecosystem`
  validates it in the check pipeline.

### Fixed

- Added `@types/node` as a devDependency so `scripts/check-readme-version.ts`
  resolves Node globals correctly (no functional impact — script already ran
  fine via `node --experimental-strip-types`, this only affects editor/IDE
  type-checking and any future widening of `tsconfig.json`'s `include`).

## [1.1.0] - 2026-06-04

Release Title: Router Options and Navigation Reliability

Contract change type: additive

### Added

- **Router Options**: Added `RouterOptions` with opt-in hash routing mode, route guards via `beforeNavigate`, and configurable scroll restoration.
- **Named Routes**: Added optional route names and `router.href()` path generation, including encoded params and hash-mode paths.
- **Navigation**: Added automatic scroll reset on push navigation and saved-position restoration on browser back/forward navigation.
- **Release Tooling**: Added `scripts/propose-version.ts` and the `release:propose` script to classify unreleased contract changes before proposing a semver bump.
- **Repo Coordination**: Added AI-agent governance docs, issue templates, PR-template requirements, and CI/release-readiness tracking.

### Changed

- **Documentation**: Refreshed README usage, Node.js requirements, CI/package metadata, roadmap, TODO tracking, and contribution guidance.
- **CI**: Expanded GitHub Actions coverage with a Node.js version matrix, concurrency control, and workflow timeouts.
- **Package Metadata**: Added public npm publish config, package manager metadata, Node.js engine requirements, and GitHub-oriented repository/homepage metadata.
- **Dependencies**: Refreshed development dependencies and lockfile entries.

### Fixed

- **Navigation**: Ensured `currentPath` is updated even when no route matches (404), providing correct context for subsequent navigation guards.
- **Navigation**: Implemented automatic URL reversion using `history.replaceState` when a navigation is cancelled by the `beforeNavigate` guard.
- **Route Matching**: Strengthened `matchRoute` to decode URL segments before comparison, ensuring static routes with special characters (like spaces) match correctly.
- **Reliability**: Hardened router boundary behavior, lifecycle cleanup, link interception, and stale async navigation handling.

## [1.0.0] - 2026-04-25

Release Title: Stable Router Release and Navigation Polish

### Added

- **Publish Validation**: Added a `prepublishOnly` check that builds and runs the test suite before publishing.
- **Tooling**: Added a dedicated `typecheck` script and included Prettier in development dependencies.

### Changed

- **Package Version**: Promoted the package to the stable `1.0.0` release line.
- **Navigation**: Preserved native browser behavior for modified or non-primary link clicks so actions like opening links in a new tab are not intercepted.
- **Initialization**: Marked the initial asynchronous navigation call as intentionally fire-and-forget during router construction.
- **Build Output**: Pinned TypeScript `rootDir` to `src` so emitted files stay scoped to the package source tree.
- **Dependencies**: Refreshed development dependencies and lockfile entries.

## [0.0.2] - 2026-04-13

Release Title: Router Class Refactor and Navigation Hardening

### Added

- **Router API**: Introduced the `Router` class as the primary package interface for route registration, navigation, and teardown.
- **Coverage**: Expanded the test suite with stress scenarios for rapid navigation, back transitions, complex params, and query-heavy routes.

### Changed

- **Architecture**: Refactored procedural routing logic into a `Router` class with a smaller, routing-focused surface.
- **API Consistency**: Synchronized `Router` initialization with the standard `README.md` constructor pattern.
- **Lifecycle**: Standardized page hooks to `render` and `destroy` so route-module cleanup stays ordered during navigation.
- **Robustness**: Implemented navigation tracking to prevent race conditions and added global link interception for same-domain anchors.
- **Tooling**: Migrated ESLint to a TypeScript config, refreshed package metadata, and updated development dependencies.
- **Documentation**: Reworked `README.md`, contribution guidance, and project metadata to better reflect package ownership and usage.

## [0.0.1] - 2026-02-05

Release Title: Initial Router Foundation

### Added

- **Initial Release**: Minimal, framework-agnostic client-side router for Spectre-based applications.
- **Features**: Includes string-based path matching, dynamic parameter extraction, and native History API integration.

[unreleased]: https://github.com/phcdevworks/spectre-shell-router/compare/v1.6.0...HEAD
[1.6.0]: https://github.com/phcdevworks/spectre-shell-router/compare/v1.5.1...v1.6.0
[1.5.1]: https://github.com/phcdevworks/spectre-shell-router/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/phcdevworks/spectre-shell-router/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/phcdevworks/spectre-shell-router/compare/1.3.0...1.4.0
[1.3.0]: https://github.com/phcdevworks/spectre-shell-router/compare/1.2.0...1.3.0
[1.2.0]: https://github.com/phcdevworks/spectre-shell-router/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/phcdevworks/spectre-shell-router/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/phcdevworks/spectre-shell-router/compare/0.0.2...1.0.0
[0.0.2]: https://github.com/phcdevworks/spectre-shell-router/compare/0.0.1...0.0.2
[0.0.1]: https://github.com/phcdevworks/spectre-shell-router/tree/0.0.1
