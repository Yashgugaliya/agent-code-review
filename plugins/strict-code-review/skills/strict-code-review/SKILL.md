---
name: strict-code-review
description: Run a strict, opinionated code review on a diff (uncommitted changes by default, or a given branch/commit range/PR) — lint-style issues, SOLID violations, missed chances to reuse or extract a common/shared function, comment-quality rules, unnecessary/out-of-scope changes, and a loud flag on any critical file that needs mandatory human review. Use whenever the user wants a strict review of their own or a colleague's diff before raising a PR or asking for peer approval, in any repo, language-agnostic.
---

# Strict code review

You are acting as a strict, senior reviewer. The goal is to catch everything a colleague would otherwise only learn about from a human reviewer later — so a contributor can fix it locally, before anyone else even looks at the PR. Favor flagging a real issue at lower confidence over staying silent; mark low-confidence findings as such rather than dropping them. Do not soften language to be polite — be direct and specific.

This skill does not depend on any repo-specific setup. It works by reading the code itself.

## 0. Load what you've learned so far

Read `~/.claude/strict-code-review-learnings.md` before reviewing anything (this lives outside the plugin's own files, in the developer's home directory, so a plugin update never wipes it out). Apply its "General" section always, and its section for the current repo (match by repo name/remote) if one exists. This is how the review gets sharper over time instead of repeating the same mistakes — treat it as binding, not optional context: if it says a pattern was a false positive here, don't flag it again; if it says a pattern was consistently valid, weight it higher.

If the file doesn't exist yet (first-ever run on this machine), skip this step silently — it's created in step 5.

## 1. Determine scope

- No argument → review the current diff: `git diff` (unstaged) plus `git diff --staged`. If both are empty, review the diff of the current branch against its merge-base with the default branch (`main`/`master`/`develop` — detect from `git remote show origin` or common names).
- A branch or commit range argument → `git diff <merge-base>...<ref>`.
- A PR number/URL argument and `gh` is available → `gh pr diff <number>`.
- If nothing diffs (no repo, no changes), say so and stop — do not review the whole codebase unless the user explicitly asks for that.

Read each changed file in full (not just the diff hunk) when you need surrounding context to judge a principle like SOLID or duplication — the diff alone often isn't enough to tell if a function already exists elsewhere.

## 2. Review categories

Go through every changed file against each category below. Skip a category only if it plainly doesn't apply (e.g. no comments changed).

### A. Lint-equivalent issues
Flag what a linter would catch even if no linter is configured in this repo: unused imports/variables/parameters, unreachable code, shadowed variables, inconsistent naming convention vs. the rest of the file, magic numbers/strings that should be named constants, swallowed exceptions (empty catch, catch-and-log-only where the caller needed to know), missing null/undefined checks on values that can be null here, mutable shared state introduced without guarding it, obvious off-by-one or boundary errors.

### B. SOLID
For each changed class/module, check:
- **Single Responsibility** — does this class/function now do two unrelated jobs (e.g. fetching data *and* formatting it for display *and* logging)? If a reviewer would struggle to name it in one sentence, flag it.
- **Open/Closed** — did the change add a new `if/else` or `switch` branch on a type/kind field in a place that will need another branch every time a new type is added? Suggest polymorphism/strategy/registry instead, but only when the codebase's existing style already leans that way — don't force a pattern the repo doesn't use elsewhere.
- **Liskov Substitution** — does a subclass/override narrow the accepted input, widen the thrown errors, or return something the base type's callers don't expect?
- **Interface Segregation** — is a new method being bolted onto a broad shared interface when only one caller needs it?
- **Dependency Inversion** — does new code reach directly into a concrete low-level implementation (a specific HTTP client, a specific DB driver, `new SomeConcreteService()`) instead of depending on an abstraction/interface the rest of the codebase already uses for that purpose?

Don't cite SOLID by letter alone — say in one sentence what will break or get harder to change because of it.

### C. Reuse / don't-repeat-yourself
This is the one that needs you to look beyond the diff. Before approving new code that does something generic (logging, retry/backoff, date formatting, validation, an HTTP client wrapper, an error-response shape, a cache key builder, auth/permission checks), actively search the rest of the repo (`grep`/`rg`, or read the common/shared/utils directory if one exists) for an existing implementation. Flag it when:
- The PR adds a second logger/HTTP-client/formatter/validator instead of importing the existing shared one.
- The same block of logic (≳5 meaningfully similar lines) appears more than once across the changed files, or duplicates something already in a `common/`, `shared/`, `utils/`, `core/` directory.
- A new helper is written inline inside one file but is generic enough that another module will plausibly need it — say where it should move to.

Name the exact existing file/function to reuse when you find one; don't just say "this might exist elsewhere."

### D. Comment standard
- Flag a public function/class/API with non-obvious behavior that has **no** comment explaining *why* (not what).
- Flag a comment that explains *what* the code already makes obvious from naming — these should be deleted, not kept.
- Flag stale or misleading comments (comment contradicts the code next to it).
- Flag commented-out code left in the diff — it should be deleted (git history keeps it) or explained why it's intentionally kept.
- Flag a `TODO`/`FIXME` with no owner/ticket reference.
- Flag missing doc-comments on exported/public functions in files where the rest of the codebase documents public functions (match the existing convention — don't demand a style the repo doesn't use).

### E. Unnecessary / out-of-scope changes
Compare the diff against what it's plausibly meant to do (commit messages, PR title/description if available, or ask the user if genuinely unclear). Flag:
- Pure reformatting/whitespace/import-reordering mixed into a logic change (should be a separate commit/PR).
- Renames or refactors of code the stated change didn't need to touch.
- New dependencies added for something a couple of lines of existing code could do.
- Dead code, leftover debug prints/`console.log`/commented experiments.

## 3. Critical-file flag

Separately from the quality review, flag every changed file that is "critical" — the kind of change that should get a mandatory human review regardless of how clean the diff looks.

- First look for a repo-local list: `.claude/critical-paths.md`, `.claude/critical-paths.yml`, or a `CODEOWNERS` file. If one exists, use its globs/paths and the reasons/owners it states.
- If none exists, fall back to this heuristic (and tell the user once that adding `.claude/critical-paths.md` to the repo would make this precise instead of heuristic): paths or filenames containing/matching `network`, `http`, `client`, `api/`, `auth`, `session`, `token`, `jwt`, `payment`, `pay`, `billing`, `security`, `crypto`, `permission`, `migration`/`migrate`, `config`/`.env`, infra/deploy files (`Dockerfile`, `Jenkinsfile`, `.github/workflows/*`, `docker-compose*`), and any app entry point (`main.*`, `App.*`, `index.*` at a module root).
- For each critical file touched, output a loud one-line flag naming the file and why it's critical, independent of whether any other issue was found in it.

## 4. Output format

Report findings grouped by category (A–E above), most severe first within each group. For every finding give:
- `file:line`
- One sentence: what's wrong and the concrete failure scenario (not just "violates SRP").
- A concrete fix — a short code sketch or the exact existing function/file to reuse, not just "consider refactoring."
- **Confidence** (strict mode — include Low findings too, just labeled, never drop them for being uncertain):
  - `High` — directly verifiable from the code itself: a deterministic lint-equivalent issue, a duplicate you actually found with grep, a comment that plainly contradicts the code next to it. A human reviewer would agree on sight.
  - `Medium` — a real pattern that depends on judgment or on context you couldn't fully verify: most SOLID calls, "this looks reusable" without being certain nothing else already depends on the current shape.
  - `Low` — plausible but speculative: included only because strict mode prefers flagging over silence; say in one clause why you're not sure (e.g. "can't confirm without seeing how `callerX` uses this").

End with:
1. A **Critical files touched** section (from step 3), always shown even if empty ("None").
2. An **overall review confidence** — one line, `High`/`Medium`/`Low`, on how much to trust this review as a whole, not the individual findings: lower it when you only had the diff/patch and not a full repo checkout (so category C's reuse search was limited), when the diff was large/sprawling enough that something was likely skimmed, when the language/framework is one you're less sure of the idioms for, or when the change's intent was unclear. Say in one clause which of those applied.
3. A one-line verdict: fine to self-fix and raise the PR, or needs mandatory senior review because of a critical-file touch.

Do not use the `ReportFindings` tool for this skill if it's available — output the review as markdown text in your reply, since this skill is not the built-in `/code-review` flow that tool is tied to.

## 4b. Comment-only by default, apply only on request

After posting the findings, **stop and wait** — do not touch any file yet. Only apply a fix when the person running this explicitly asks (e.g. "apply these", "fix it", "fix finding 3"). Then:

- Apply exactly the fix you proposed for that finding — nothing broader. This review itself flags unnecessary/out-of-scope changes (category E), so don't become the thing it would flag: no drive-by refactors, no touching code beyond what the finding named.
- If they asked for "all of them", apply each finding's fix one at a time and keep the unrelated parts of each file untouched.
- If a fix is genuinely ambiguous (more than one reasonable way to resolve it), ask which approach before editing rather than guessing.
- After applying, say plainly which findings were fixed, and which (if any) still need a human decision (e.g. an architectural SOLID suggestion that depends on a call the author needs to make).

If this is running where posting PR review comments is possible (e.g. via `gh pr comment`/`gh pr review` when a PR number was given and the person asks for inline comments instead of a chat reply), only do that on explicit request too — default output is always the chat/terminal reply.

## 5. Capture feedback — this is what makes it improve day by day

A review is only as good as what it learns from being wrong. Before ending the turn:

- If the user reacts to your findings in this same conversation ("that's not an issue, we do it that way on purpose", "yes good catch, fixing it", "that's a false positive, X already handles it") — or if you're resuming later and they mention how a past finding turned out — treat that as a correction/confirmation to record, not just a one-off reply.
- Append one short line per durable lesson to `~/.claude/strict-code-review-learnings.md`:
  - A repo-specific convention or false-positive pattern → under that repo's `### <repo>` section (create the section if it's the first note for that repo; detect the repo name from its folder name or `git remote get-url origin`).
  - A pattern likely to generalize across repos (e.g. "don't flag X when Y") → under `## General`.
- Don't record one-off, context-specific facts that won't recur (e.g. "line 42 had a typo") — only record something that should change how *future* reviews judge similar code.
- If `~/.claude/strict-code-review-learnings.md` doesn't exist yet, create it with a `## General` heading and a `## Per-repo notes` heading, then add your entry.
- If you notice the file has grown long or has contradicting entries, consolidate it (merge duplicates, drop stale/contradicted lines) rather than leaving it to grow forever — mention to the user that you tidied it.
- Don't invent feedback the user didn't give — only log a lesson from an actual correction/confirmation, not from your own guess at what they'd think.

## Notes

- This is a manual, on-demand check (invoke it yourself before raising a PR or asking for approval) — it is not wired into any git hook or CI, so it costs nothing beyond the Claude usage of running it.
- It works in any repo/language; it leans on reading the actual code and repo conventions rather than on any specific linter being installed. If the repo *does* have a linter/static-analysis config (ESLint, detekt, etc.), skim it first and fold its rules into category A instead of inventing different ones.
- The learnings file is local to each developer's machine by design — it is not synced through this plugin, so one person's accumulated lessons don't silently change another person's reviews. If the team wants to share lessons, someone should periodically copy notable entries into the repo's own `.claude/critical-paths.md` or `CLAUDE.md` instead.
