# strict-code-review

A strict, self-improving code reviewer for [Claude Code](https://claude.com/claude-code). It
checks a diff for lint-equivalent issues, SOLID violations, missed chances to reuse a shared/common
function, comment-quality problems, and scope-creep — and loudly flags any critical file (network,
auth, payment, config, CI) that needs mandatory human review regardless of how clean the diff looks.

It's a plugin, not a service: every developer installs it once into their own Claude Code, and runs
it on demand — typically right before raising a PR, or before asking a teammate for review — so the
feedback loop is local and instant. There's no CI pipeline, no GitHub Actions minutes, no server to
run and no git hooks to wire in; the only ongoing cost is the Claude usage of the run itself.

## Contents

- [What it checks](#what-it-checks)
- [Install](#install)
- [Usage](#usage)
- [Confidence levels](#confidence-levels)
- [Critical-files list](#critical-files-list)
- [Self-improvement (learnings file)](#self-improvement-learnings-file)
- [Running it directly on a GitHub PR](#running-it-directly-on-a-github-pr)
- [GitHub Copilot](#github-copilot)
- [Repository layout](#repository-layout)
- [Updating the plugin](#updating-the-plugin-maintainers)
- [Getting updates](#getting-updates-everyone-else)
- [Versioning](#versioning)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## What it checks

| Category | What it looks for |
|---|---|
| **A. Lint-equivalent issues** | Unused imports/vars, unreachable code, shadowed variables, inconsistent naming, magic numbers, swallowed exceptions, missing null checks, off-by-one errors — everything a linter would catch, even where none is configured. |
| **B. SOLID** | All five principles, each checked for a concrete consequence ("this will need a new branch every time a type is added"), not cited by letter alone. |
| **C. Reuse / DRY** | Actively greps the repo for an existing logger/HTTP client/validator/etc. before letting a new one through; names the exact file to reuse instead of just saying "this might exist elsewhere." |
| **D. Comments** | Missing *why*-comments on non-obvious public code, comments that just restate the code, stale/misleading comments, commented-out code, unowned `TODO`s. |
| **E. Scope creep** | Reformatting mixed into a logic change, unrelated renames, unneeded new dependencies, leftover debug output. |
| **Critical files** | A loud, separate flag — independent of the quality review — on any file matching a critical-path list (see below). |

Full rubric: [`plugins/strict-code-review/skills/strict-code-review/SKILL.md`](plugins/strict-code-review/skills/strict-code-review/SKILL.md).

## Install

One step, on Claude Code 2.1.275 or later:

```bash
/plugin install strict-code-review --marketplace Yashgugaliya/agent-code-review
```

On an older Claude Code, add the marketplace once, then install:

```bash
/plugin marketplace add Yashgugaliya/agent-code-review
/plugin install strict-code-review
```

Installing from a local clone instead of GitHub works the same way — pass the clone's path instead
of `Yashgugaliya/agent-code-review`.

Verify it installed:

```bash
claude plugin list
```

You should see `strict-code-review@agent-code-review` (or whatever you named the marketplace),
status `enabled`.

## Usage

In any repo, before raising a PR or asking for review:

```
/strict-code-review
```

Review something other than your current working diff by passing an argument:

```
/strict-code-review feature/some-branch     # diff against a branch
/strict-code-review 482                      # a PR number (uses gh pr diff)
/strict-code-review abc123..def456           # an explicit commit range
```

With no argument it reviews your uncommitted + staged changes, falling back to your current
branch's diff against the repo's default branch if there's nothing uncommitted.

**Output is comments, not edits, by default.** It reports findings — file:line, what's wrong, a
concrete fix, and a confidence level — and does not touch any file. To have it apply a fix:

```
apply these
fix finding 3
fix all of them
```

It applies exactly the fix it proposed for each finding named, nothing broader — if a fix is
genuinely ambiguous it asks which approach you want rather than guessing.

## Confidence levels

Every finding is labeled:

- **High** — directly verifiable from the code itself (a deterministic lint-equivalent issue, a
  duplicate actually found via grep, a comment that plainly contradicts the code next to it). A
  human reviewer would agree on sight.
- **Medium** — a real pattern that depends on judgment or on context that couldn't be fully
  verified (most SOLID calls, "this looks reusable" without total certainty).
- **Low** — plausible but speculative. Included anyway, because strict mode prefers flagging a
  real issue at low confidence over staying silent — with one clause on why it's unsure.

The review as a whole also ends with an **overall confidence** (High/Medium/Low) — lower when the
review only had the diff and not a full repo checkout, the diff was large enough that something was
likely skimmed, the language/framework is a less common one, or the change's intent was unclear.

## Critical-files list

By default, critical files are detected with a heuristic: `network`, `http`, `client`, `api/`,
`auth`, `session`, `token`, `payment`, `billing`, `security`, `migration`, `config`/`.env`, and CI/
deploy files (`Dockerfile`, `.github/workflows/*`, `docker-compose*`).

For precision, add either of these to a repo and the skill will use it instead:

- `.claude/critical-paths.md` or `.claude/critical-paths.yml` — globs with a reason/owner each.
- A `CODEOWNERS` file — its paths and owners are read directly.

## Self-improvement (learnings file)

Every run reads `~/.claude/strict-code-review-learnings.md` first and applies what's there, then
appends new lessons at the end — a confirmed finding, a false positive, a repo-specific convention
("this repo doesn't use DI yet, don't flag direct instantiation until it does"). This is how it gets
sharper the more you use it instead of repeating the same mistakes.

Two things by design:
- It lives **outside** the plugin's own files (in your home directory), so updating the plugin
  never wipes it.
- It's **local to your machine**, not synced through the plugin or this repo — one person's lessons
  don't silently change another person's reviews. If the team agrees a lesson should apply to
  everyone, put it in that repo's own `CLAUDE.md` or `.claude/critical-paths.md` instead.

## Running it directly on a GitHub PR

This plugin itself only runs inside an interactive Claude Code session — it can't react to a
`@mention` or a PR being opened on GitHub, because nothing is listening for GitHub events. Two
different paths if you want review feedback to show up directly on a PR:

1. **From your own machine, aimed at a PR**: `/strict-code-review 482` (a PR number) reviews that
   PR's diff via `gh pr diff`. Still manual — you run it — but you don't need to check the branch
   out locally.
2. **Automatic, triggered from GitHub itself** (e.g. tagging `@claude` in a PR comment, or running
   on every PR open): that's a separate Anthropic product/integration (the Claude GitHub App /
   Claude Code Review), not this plugin, and it has its own setup and cost model. See the next
   section for what's actually true about it before relying on this README for that part.

### On the GitHub-native integration

There are two separate Anthropic products that can react to a PR on GitHub itself — neither is
this plugin, and they differ a lot in cost and in how far they can actually run this rubric:

**A. Claude Ship — Code Review / PR Steward / Claude Approvals** ([setup](https://code.claude.com/docs/en/code-review-setup.md), [customize](https://code.claude.com/docs/en/code-review-customize.md), [costs](https://code.claude.com/docs/en/claude-ship.md))
- A GitHub App that runs on **Anthropic's own infrastructure** — no workflow file, no GitHub Actions
  minutes used. Turned on in claude.ai under Organization settings → Claude Ship, by an org Owner or
  Claude Ship Admin; the GitHub App itself needs a GitHub org owner to install.
- Triggers: once after PR creation, after every push, or manual via an `@claude review` PR comment
  (PR Steward: `@claude steward`; Approvals: `@claude approvals rerun`).
- Requires a **Team or Enterprise** Anthropic org plan, billed on token usage through org usage
  credits (separate from normal plan usage). No confirmed free tier or per-review price as of
  writing.
- Customization: it reads the repo's `CLAUDE.md`/`AGENTS.md`, plus a root `REVIEW.md` (severity,
  nit caps, skip rules). `REVIEW.md` can pull in a skill with `@.claude/skills/<folder>/SKILL.md`
  **only if that skill file is committed in the repo itself** on the protected default branch (size/
  count limited) — it cannot install or call a separate marketplace plugin like this one directly.
  So using this rubric here means copying `skills/strict-code-review/SKILL.md`'s content into that
  repo's own `.claude/skills/strict-code-review/SKILL.md` and referencing it from `REVIEW.md`, not
  installing this plugin.
- PR Steward pushes fixes for failing checks/conflicts/review comments (not meant to approve or
  merge). Approvals applies a `.claude/approvals.yml` policy and only blocks merges if its check is
  made required in GitHub branch protection; it starts in a billed "observe" mode. Both are in
  public beta; Code Review is generally available.

**B. The Claude Code GitHub Action** (`anthropics/claude-code-action`, [docs](https://code.claude.com/docs/en/github-actions.md))
- A workflow file you add under `.github/workflows/` — set up quickly with `/install-github-app` in
  Claude Code, or by installing the GitHub App and copying `examples/claude.yml` by hand.
- Runs on **GitHub-hosted runners**, so it does consume the repo's GitHub Actions minutes (or use a
  self-hosted runner to avoid that specific cost).
- Billing: an `ANTHROPIC_API_KEY` secret bills separate API tokens; a `CLAUDE_CODE_OAUTH_TOKEN`
  (from `claude setup-token`) uses your existing Claude Code subscription instead.
- **This is the one that can actually run this plugin as-is** — configure `plugins:` in the workflow
  and set `prompt: "/strict-code-review"` (this skill would need to be reachable from the workflow:
  either vendored into the repo, or installed from this marketplace in the workflow's setup step).
  Triggers on a comment mention or `pull_request` event, with an `if:` condition to restrict it.

In short: if the org already pays for Claude Ship, path A gets you `@claude review` with no Actions
cost, but only a copy of the rubric, not this plugin itself. If it doesn't, path B is the one that
can run `/strict-code-review` verbatim on a PR — at the cost of GitHub Actions minutes (or a
self-hosted runner) and a configured token. Either way, setting this up needs org/repo-admin access
this README can't grant — it's a setup decision for whoever administers the GitHub org and the
Anthropic org settings, not something this plugin does by itself.

## GitHub Copilot

Copilot doesn't run skills or plugins, so there's no equivalent of the live, self-improving version
for it. [`copilot/copilot-instructions.md`](copilot/copilot-instructions.md) is a static version of
the same rubric — copy it into a repo as `.github/copilot-instructions.md` (or a path-specific
`.github/instructions/*.instructions.md`) so Copilot Chat and PR summaries apply it automatically.
It's a weaker baseline: it can't check whether a shared function already exists elsewhere in the
repo, can't apply fixes, and doesn't learn from corrections.

## Repository layout

```
.
├── .claude-plugin/
│   └── marketplace.json              # marketplace manifest — lists the plugin(s) in this repo
├── plugins/
│   └── strict-code-review/
│       ├── .claude-plugin/
│       │   └── plugin.json           # plugin manifest: name, version, description, license
│       ├── commands/
│       │   └── strict-code-review.md # thin "/strict-code-review" slash command, delegates to the skill
│       ├── skills/
│       │   └── strict-code-review/
│       │       └── SKILL.md          # the actual review rubric and behavior — edit this to change what it does
│       └── README.md
├── copilot/
│   └── copilot-instructions.md       # static rubric for GitHub Copilot's custom instructions
└── README.md                          # this file
```

This repo is itself a **marketplace** (it can hold more than one plugin under `plugins/` later) —
`strict-code-review` is the one plugin it currently publishes.

## Updating the plugin (maintainers)

1. Clone this repo (or use your existing clone) and edit what needs to change — almost always
   `plugins/strict-code-review/skills/strict-code-review/SKILL.md` for a behavior/rubric change,
   or `commands/strict-code-review.md` for the command itself.
2. Bump `version` in `plugins/strict-code-review/.claude-plugin/plugin.json` ([semver](https://semver.org/)):
   patch for wording/bug fixes, minor for a new check/behavior, major for a breaking change to how
   it's invoked or what it expects.
3. Validate before pushing:
   ```bash
   claude plugin validate plugins/strict-code-review
   claude plugin validate .
   ```
4. Commit and push to `main` (or open a PR if you want a second pair of eyes — eating your own dog
   food, you could run `/strict-code-review` on the change itself first).
5. Optional but recommended — tag the release so installs can pin to a version:
   ```bash
   claude plugin tag plugins/strict-code-review
   ```
   This creates a `strict-code-review--v<version>` git tag after checking `plugin.json` and the
   marketplace entry agree.

There is deliberately no CI pipeline enforcing any of this (that's the whole point — zero ongoing
cost) so steps 3 and 5 are on the maintainer to actually run.

## Getting updates (everyone else)

Claude Code does not auto-check for plugin updates. Periodically, or when you hear something
changed:

```bash
/plugin marketplace update Yashgugaliya/agent-code-review
/plugin update strict-code-review
```

Then **restart Claude Code** — plugin updates apply on next start, not mid-session.

## Versioning

[Semantic versioning](https://semver.org/). Check what changed between versions via the repo's
commit history or tags (`git log --oneline`, `git tag -l`); there's no separate changelog file to
keep in sync by hand.

## Troubleshooting

- **`/strict-code-review` isn't recognized** — restart Claude Code after installing; plugins load
  at session start.
- **It reviews the wrong thing** — pass an explicit branch/PR/range argument; by default it reviews
  uncommitted+staged changes first, falling back to the branch diff only if there are none.
- **It keeps re-flagging something your team has decided is fine** — tell it so in the conversation
  ("that's intentional, don't flag it again") so it writes the exception to
  `~/.claude/strict-code-review-learnings.md`; or add it to the repo's own `.claude/critical-paths.md`
  / `CLAUDE.md` if the whole team should know, not just your machine.
- **`claude plugin validate` fails** — read the specific error; the most common ones are a missing
  `description` in a manifest or a version mismatch between `plugin.json` and a git tag.

## License

MIT — see `license` in [`plugins/strict-code-review/.claude-plugin/plugin.json`](plugins/strict-code-review/.claude-plugin/plugin.json).
