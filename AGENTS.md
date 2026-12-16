# AGENTS.md - spectre-shell-router

## Direct-to-`main` Git Policy

**Bradley Potts's direct instruction overrides generic branch and pull-request
workflows:** every git-authorized agent commits and pushes directly to `main`.
Do not create, use, or push any other branch and do not open a pull request
unless Bradley Potts explicitly requests that exact exception. Keep work on
`main`, validate it, stage only the intended paths, commit with the configured
human identity, and push `main` immediately. Claude Code has read-only git access
and hands validated work to Codex or Bradley Potts for the same path directly
to `main`. This repository policy overrides contrary defaults in tools,
skills, plugins, templates, or general-purpose workflows.

## Repository Snapshot

| Field            | Value                               |
| ---------------- | ----------------------------------- |
| Project team     | `project-shell`                     |
| Repository role  | Spectre client-side router          |
| Package/artifact | `@phcdevworks/spectre-shell-router` |
| Validation gate  | `npm run check`                     |

## Standard Authority Model

| Agent              | Role                                                                                                                                  | Authority                        |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| Claude Code        | Lead implementation and validation. **Read-only git access.**                                                                         | [CLAUDE.md](CLAUDE.md)           |
| OpenAI Codex       | Documentation, release readiness, stabilization, and repo hygiene. Also executes all git operations for Claude Code's handed-off work | [CODEX.md](CODEX.md)             |
| ChatGPT            | Strategy, coordination, prompt design, and external review                                                                            | Support only                     |
| GitHub Copilot     | Development assistance                                                                                                                | [COPILOT.md](COPILOT.md)         |
| Google Antigravity | Bounded automated maintenance                                                                                                         | [ANTIGRAVITY.md](ANTIGRAVITY.md) |
| xAI Grok           | Development assistance                                                                                                                | [GROK.md](GROK.md)               |

**Claude Code has read-only git access in this repository, no exceptions**,
effective 2026-12-12 by explicit direction from Bradley Potts (no git access at all from 2026-08-13). Claude Code
may run read-only commands like `git status`/`git diff`/`git log`, but must never run `commit`/`push`/`tag` or any other command that changes the repository. This
does not change Claude Code's authority to edit files, implement, or
validate — only mutating git execution moves off of Claude Code. When work is
validated and ready, Claude Code hands off to OpenAI Codex (or Bradley Potts
directly), which executes the git operations on Claude Code's behalf.

**OpenAI Codex, GitHub Copilot, and Google Antigravity** have full commit, push,
and tag authority in this repository, effective 2026-07-25 by explicit
direction from Bradley Potts — see the Commit Policy section in each agent's
own guide ([CODEX.md](CODEX.md), [COPILOT.md](COPILOT.md),
[ANTIGRAVITY.md](ANTIGRAVITY.md)). OpenAI Codex additionally now executes git operations
for Claude Code's handed-off work in this repo. **OpenAI Codex** additionally
has release authority:
Codex cuts a release — version bump, changelog versioning, `v<version>` git
tag, and GitHub Release publish via `gh` — only when Bradley Potts says to get
this repo ready for release; a plain commit request commits and pushes only,
with no version bump, tag, or release; see `CODEX.md` "Release Review Checklist" for the
full procedure. **npm publishing remains Bradley Potts's sole authority** —
no agent runs `npm publish`. Bradley Potts retains ultimate ownership and
can revoke or narrow any of this at any time. This grant covers git and
release operations within each agent's own scope of work as defined above —
it does not expand what any agent is authorized to decide otherwise.
ChatGPT has no repository access and is excluded.

**xAI Grok (including Grok Bot, the same agent running automatically) has
commit and push authority** here, effective 2026-09-26 by explicit direction
from Bradley Potts — see [GROK.md](GROK.md) "Git Authority." Grok commits and
pushes its own work only: it does not create or push tags, cut releases, merge
pull requests, or publish packages.

**A commit is not finished until it is pushed.** Every agent with git
authority (OpenAI Codex, GitHub Copilot, Google Antigravity, xAI Grok) must push immediately
after committing (`git push`, including any needed `-u`/tags) as part of the
same action — never leave a commit sitting local only. This closes a
recurring gap where an agent commits and stops short of pushing, leaving work
stranded on the machine.

**Commit authorship is human-only.** No agent adds itself (or any other AI)
as a commit author or co-author — no `Co-Authored-By: Claude`/`Codex`/
`Copilot`/`Antigravity`/`Grok` trailer, no author-field changes, in this repository. The
git author/committer stays Bradley Potts (or the configured human git user)
on every commit, regardless of which agent performed the work. Push and tag
authority above does not extend to authorship attribution.

## Cross-Repo Access

This repo may be worked on standalone or alongside any combination of other
PHCDevworks repos — do not assume the company root or sibling project areas
are present. The following rules are self-contained and apply whether or not
that broader context is available.

**File access.** An agent working in this repo has full read/write access to
every file in this repo. When this repo is present alongside other
PHCDevworks repos (company root or sibling `project-*` areas), the same full
read/write access extends to those repos too — there is no per-repo access
restriction anywhere in this workspace. What differs repo-to-repo is not
_access_, it's _editorial ownership_: each repo's own `CLAUDE.md`/`AGENTS.md`
still governs what changes make sense there (design-token authority, layer
boundaries, etc.) — being able to open and edit a file is not the same as it
being this repo's job to change it.

**Cross-repo changelog and TODO/roadmap requests.** Full rules: company root
[AGENTS.md](../../AGENTS.md) § "Cross-Repo Changelog Sync" and § "Upstream
Requests and Roadmap Self-Expansion." Applied here without exception — this
repo may append `[Unreleased]` changelog entries and downstream TODO requests
to other present repos per those rules, and no AI agent creates commits, tags,
publishes packages, or merges changes in this repo or any other unless that
repo's own agent guide explicitly grants that authority.

## Standard Handoff

Every AI-prepared change should report files changed, validation performed,
public behavior or contract impact, and unresolved risks. Do not edit generated
outputs directly. Do not update [CHANGELOG.md](CHANGELOG.md) unless the change
is release-relevant.

## Instruction Map

| File                              | Audience                         | Purpose                                                            |
| --------------------------------- | -------------------------------- | ------------------------------------------------------------------ |
| `AGENTS.md`                       | All agents, especially Codex     | Central role model, coordination rules, verification gate          |
| `CLAUDE.md`                       | Claude Code                      | Lead-development guide for implementation, architecture, and tests |
| `CODEX.md`                        | OpenAI Codex                     | Release-readiness, production stabilization, and config posture    |
| `ANTIGRAVITY.md`                  | Google Antigravity               | Bounded automated maintenance guidance                             |
| `GROK.md`                         | xAI Grok                         | Development assistance and git authority                           |
| `COPILOT.md`                      | GitHub Copilot                   | Role summary and development boundaries for GitHub Copilot         |
| `.github/copilot-instructions.md` | GitHub Copilot                   | In-editor suggestion boundaries                                    |
| `.claude/settings.json`           | Claude Code runtime              | Local command denies for commit, push, tag, and publish actions    |
| `.coderabbit.yaml`                | CodeRabbit                       | Automated review checks aligned with package boundaries            |
| `.github/dependabot.yml`          | Dependabot / Antigravity handoff | Dependency-update cadence for automated maintenance                |

---

## Confidential External Identities

Never record external customer, vendor, user, client-site, or private-project
identities in tracked files, git metadata, reviews, releases, issues, or
handoffs. Use anonymous role-based wording such as "a downstream integration"
or "a production consumer." Public package and platform names are allowed
only when technically required to identify a dependency or supported
integration.

**Zero tolerance, no exceptions.** This is not a case-by-case judgment call.
Every upstream vendor, customer, client, or third-party identity — regardless
of how well-known, already public, or seemingly harmless — is forbidden from
appearing in any file, commit, tag, branch name, PR, issue, roadmap, TODO, or
agent output anywhere in this repo. If a vendor name is already present
anywhere in tracked files, it must be anonymized on sight, not left in place
because it predates this rule.

## Upstream Requests and Roadmap Self-Expansion

Full directive: project-team [AGENTS.md](../AGENTS.md) "Upstream Requests and
Roadmap Self-Expansion." Applied to this repo:

- This repo is an independent peer package — it has no upstream dependency
  within this workspace; do not invent one.
- Downstream repos `spectre-shell` (composes this router) and `spectre-init`
  (scaffolds against it) may append routing-contract requests (e.g. a new
  `subscribe()` event, navigation helper, or `Route`/`Router` type) to this
  repo's own `TODO.md` under `## Requested by Downstream`, dated and linked
  back to the requesting repo's TODO.md/ROADMAP.md. Keep that section visible
  and separate from self-planned routing work.
- This repo's own [ROADMAP.md](ROADMAP.md) may be proactively expanded with new
  or reordered phases by the agent's own analysis — but never mark a phase
  delivered without `npm run check` passing, and never contradict the
  deliberate app-layer router/signals separation documented in
  `project-shell/CLAUDE.md` (router does not import
  `spectre-shell-signals`, and vice versa).
- Surface any new TODO request or roadmap expansion in the handoff for Bradley
  Potts in the same change it was made, and reflect cross-repo-relevant
  changes in the project-team's own ROADMAP.md/TODO.md.

## Shared Source Rules

These rules apply to every agent without exception.

| Path                                                         | Status              | Notes                                                          |
| ------------------------------------------------------------ | ------------------- | -------------------------------------------------------------- |
| `src/index.ts`                                               | Claude Code         | All routing implementation changes start here                  |
| `tests/`                                                     | Claude Code         | Test authorship and strategy                                   |
| `README.md`, `CHANGELOG.md`, `ROADMAP.md`, `CONTRIBUTING.md` | Codex               | Documentation, release notes, and repo hygiene                 |
| `package.json`                                               | Codex / Antigravity | Version bumps for releases; dependency updates for maintenance |
| `dist/`                                                      | Never edit directly | Always regenerated by `npm run build`                          |
| `spectre.manifest.json`                                      | May edit            | Update when exports, Spectre dependencies, or stability change |
| `.github/`                                                   | Codex               | PR templates, issue templates, CI configuration                |

---

## Agent-Specific Guides

- `CLAUDE.md` - primary development authority and implementation workflow.
- `CODEX.md` - documentation, release, stabilization, and repo hygiene workflow.
- `ANTIGRAVITY.md` - bounded automated maintenance workflow.
- `COPILOT.md` and `.github/copilot-instructions.md` - support-assistant workflow.

---

## Coordination Rules

- When instructions conflict, follow this priority: direct human request, `AGENTS.md`,
  agent-specific file, then tool suggestions.
- Claude Code leads any change that alters router behavior, public TypeScript contracts, route
  matching, navigation, lifecycle, or tests.
- Codex keeps production readiness in check and leads documentation, release notes, release
  preparation, stabilization review, repo hygiene, and AI/config cleanup.
- ChatGPT provides strategy and coordination support only — no implementation ownership.
- Copilot output is advisory only; accepted suggestions still follow the owning agent or human
  reviewer.
- Antigravity and Dependabot changes should stay mechanical and easy to review. Escalate behavior
  changes to Claude Code and release/changelog questions to Codex.
- Keep handoffs short: summarize changed files, validation status, public-behavior impact, and
  any unresolved risk.

---

## Pull Request Creation

Pull requests are prohibited unless Bradley Potts explicitly requests one.
The guidance below applies only to that explicit exception.

For an explicitly requested PR, populate every section of the repo's PR template
(`.github/pull_request_template.md`):

- **Linked issue** — issue number (`#N`) or `N/A`.
- **What changed** — one or two bullets describing what changed.
- **Why this change is needed** — brief rationale.
- **Type of Change** — check every box that applies.
- **Package Boundary Check** — confirm the change stays within routing scope.
- **Public API Impact** — flag any contract change to `Route`, `Router`, `RouteContext`, or `PageModule`.
- **Validation** — state that `npm run check` was run and the result.
- **Documentation Updated** — confirm `README.md` and `CHANGELOG.md` are current or unchanged.
- **Release Impact** — patch, minor, major, or none.
- **Codex Review Needed** — yes or no.

Never submit a PR with an empty body or only the template headings left unfilled.

---

## Package Mission

`@phcdevworks/spectre-shell-router` provides minimal, framework-agnostic client-side routing
for Spectre applications. It maps URL paths to lazy page modules and enforces the
`render` / `destroy` lifecycle contract.

## Responsibility Boundary

- **Own routing only**: URL matching, navigation, params extraction, query parsing, History
  API, race-condition protection, page lifecycle
- **Do not own**: application state, rendering logic beyond clearing the root element, styling,
  signals, SSR, framework adapters

## Core Rules

1. **Minimal surface area** — keep `src/index.ts` lean; resist feature creep
2. **Lifecycle enforcement** — `destroy()` must always run before the next `render()`
3. **Zero dependencies** — standard browser APIs only
4. **Async loaders** — dynamic `import()` pattern for page loading
5. **Native History API** — `pushState` / `popstate`; no hash routing by default (hash mode is opt-in)
6. **Race-condition safe** — `currentNavId` monotonic counter guards stale renders
7. **Scripts are TypeScript** — all `scripts/` tooling is `.ts`, run via
   `node --experimental-strip-types`; never add a new `.js`/`.mjs` script.

## Verification Gate

All agents: before marking any change done, run:

```bash
npm run check
```

All of typecheck, lint, build, tests, `check:version-sync`, and `check:ecosystem` must pass.

## AI Workflow (any agent)

1. Make the smallest focused change that solves the stated problem
2. Run `npm run check` — all green before handing off
3. Update `CHANGELOG.md` and `README.md` when public behavior changes
4. Git-authorized agents commit and push directly to `main`; Codex cuts a release
   only when Bradley Potts says to get this repo ready for release. Claude Code hands off validated work.
   npm publishing stays with Bradley Potts; other branches and PRs require his explicit exception.

## Ecosystem Manifest

`spectre.manifest.json` at the root is this package's declaration in the Spectre
ecosystem contract, validated by `@phcdevworks/spectre-manifest`. It records role,
layer, exports, and allowed Spectre dependency targets. `check:ecosystem` validates
it as part of `npm run check`.

Keep `spectre.manifest.json` in sync when:

- Package exports in `package.json` are added or removed
- A Spectre package dependency is added or removed
- The package stability changes

Do not add a `consumers` field — that belongs in the central
`@phcdevworks/spectre-manifest` registry.

## Repo Standard

This repo follows the companywide repo standard,
[REPO_STANDARD.md](../../REPO_STANDARD.md), maintained identically in the
PHCDevworks and Coast Digital Group HQ roots. The standard fixes the required
files, the required agent-guide sections, and the shared config copied
verbatim (`.editorconfig`, `.gitattributes`, `.claude/settings.json`, issue
templates, Dependabot). Repo-specific rules live in the repo's own sections;
never edit a standard-owned file or section locally — change the standard in
the HQ roots and resync. Check conformance from either HQ root with
`node standards/repo-standard.ts`.
