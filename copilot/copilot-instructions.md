<!--
Static rubric for GitHub Copilot. Copy this file into a repo as `.github/copilot-instructions.md`
(or a path-specific `.github/instructions/*.instructions.md`) so Copilot Chat and PR summaries
apply it automatically.

LIMITATIONS vs. the Claude Code version of this reviewer:
- Copilot does not run skills/plugins or tools, so this is static text, not an agent. It cannot
  grep the repo to check whether a shared/common function already exists (category C below),
  cannot apply fixes, and does not learn from corrections over time.
- Treat this as a cheaper, dumber sibling of the `strict-code-review` Claude Code plugin — good
  as a baseline everyone gets automatically, not a replacement for running the real thing before
  a PR.
-->

# Code review standards

When reviewing or commenting on code in this repository, apply the following strictly. Prefer flagging a real issue even at lower confidence over staying silent, but say when you're unsure.

## Lint-equivalent issues
Flag unused imports/variables/parameters, unreachable code, shadowed variables, naming inconsistent with the surrounding file, magic numbers/strings that should be named constants, swallowed exceptions (empty catch, catch-and-log-only where the caller needed to know), missing null/undefined checks, and obvious off-by-one or boundary errors.

## SOLID
- **Single Responsibility**: flag a class/function doing two or more unrelated jobs.
- **Open/Closed**: flag a new `if/else`/`switch` branch on a type field that will need another branch every time a new type is added.
- **Liskov Substitution**: flag an override that narrows accepted input, widens thrown errors, or returns something callers of the base type don't expect.
- **Interface Segregation**: flag a new method bolted onto a broad shared interface when only one caller needs it.
- **Dependency Inversion**: flag new code reaching directly into a concrete low-level implementation instead of an abstraction the codebase already uses for that purpose.

Always say in one sentence what will break or get harder to change — don't just cite the letter.

## Reuse / DRY
Before approving new generic code (logging, retries, date formatting, validation, an HTTP client wrapper, a cache key builder, auth checks), check whether this repository already has a shared implementation (a `common/`, `shared/`, or `utils/` directory) and flag it if the new code duplicates or ignores it.

## Comments
- Flag a public function/class with non-obvious behavior that has no comment explaining *why*.
- Flag a comment that only restates what the code already makes obvious.
- Flag stale/misleading comments, commented-out code left in, and `TODO`/`FIXME` with no owner.

## Unnecessary / out-of-scope changes
Flag reformatting mixed into a logic change, renames/refactors the stated change didn't need, and dead code or leftover debug output.

## Critical files
Treat a change as needing mandatory human review (don't let it merge on an automated approval alone) if it touches: anything under a `network`/`http`/`client`/`api`/`auth`/`session`/`payment`/`billing`/`security`/`migration` path, config/`.env` files, or CI/deploy files (`Dockerfile`, `.github/workflows/*`, `docker-compose*`). Say so explicitly when it applies.

## Confidence
Label every comment `High`, `Medium`, or `Low` confidence:
- `High` — directly verifiable from the code itself (a deterministic lint-equivalent issue, a comment contradicting the code next to it).
- `Medium` — a real pattern that depends on judgment or on context you can't fully verify from this file alone.
- `Low` — plausible but speculative; say in one clause why you're not sure. Still worth raising rather than staying silent.
