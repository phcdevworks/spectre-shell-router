# Codex Release Readiness

Use this checklist when Codex is asked to review, stabilize, or prepare a
release of `spectre-shell-router`.

## Preflight

- [ ] Read `AGENTS.md`, `CLAUDE.md`, and `CODEX.md`.
- [ ] Run `git status --short` and note uncommitted changes Codex did not make.
- [ ] Read `CHANGELOG.md [Unreleased]` and confirm each entry matches the diff.

## Validation

- [ ] `npm run check` passes clean.
- [ ] If a command cannot run, record the command, the failure, and the
      remaining risk in the handoff.

## Documentation

- [ ] `README.md` reflects user-facing behavior.
- [ ] `CHANGELOG.md [Unreleased]` covers every user-facing change.
- [ ] `ROADMAP.md` and `TODO.md` reflect shipped work.
- [ ] The repo passes the HQ `REPO_STANDARD.md` check.

## Release Handoff

- [ ] Summarize changed files and why they changed.
- [ ] Commit and immediately push intended changes directly to `main`.
- [ ] Only when Bradley Potts says to get this repo ready for release: bump
      the version, move `[Unreleased]` into a dated release entry, tag
      `v<version>`, and publish the GitHub Release. Publishing to a package
      registry stays with Bradley Potts.
