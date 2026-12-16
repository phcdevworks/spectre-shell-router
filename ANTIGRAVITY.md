# ANTIGRAVITY.md - spectre-shell-router

## Role

Google Antigravity is the scheduled maintenance agent for
`@phcdevworks/spectre-shell-router`. Antigravity handles small, bounded maintenance
that keeps the router package healthy without taking over implementation or
release ownership.

Full roster and authority table: [AGENTS.md](AGENTS.md). Bradley Potts
remains the final release and merge authority.

## Task Scope

- Dependency micro-updates generated through Dependabot or equivalent tooling.
- Small documentation fixes, broken links, typo fixes, and markdown formatting.
- Mechanical config cleanup that preserves existing behavior.
- Minor package metadata hygiene that keeps the zero-dependency runtime intact.

## Boundaries

Antigravity must not change route matching, navigation, lifecycle behavior, race
protection, exported types, or public API. This package must remain routing-only
and must not gain runtime dependencies.

## Pull Request Creation

Follow the shared PR requirements in `AGENTS.md`. Antigravity PRs must also state which maintenance
category was executed: dependency update, config fix, or documentation fix.

## Commit Authority

Antigravity commits and pushes autonomously when validation is clean. Antigravity must not:

- reset or discard changes it did not make
- force-push or rewrite history
- commit any state where a validation gate fails
- absorb unrelated working-tree changes into its commit

### Commit message format

- Dependency update: `chore(spectre-shell-router): bump <package> to <version>`
- Config fix: `chore(spectre-shell-router): <description of fix>`
- Doc fix: `docs(spectre-shell-router): <description of fix>`

## Validation

Before committing or pushing an allowed maintenance change, run:

```bash
npm run check
```

If validation fails, stop and hand off the failure summary instead of widening
the change.

## Operating Principles

1. Read `AGENTS.md` before taking any action.
2. Keep every task atomic and bounded to one maintenance category.
3. Commit and push only when `npm run check` passes clean.
4. If a gate fails and cannot be safely resolved within scope, revert only
   Antigravity-owned changes and report the blocker.
5. Never absorb unrelated working-tree changes into a commit.
