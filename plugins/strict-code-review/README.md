# strict-code-review (plugin)

A strict, self-improving code reviewer: lint-equivalent issues, SOLID violations, missed chances
to reuse a shared/common function, comment-quality rules, scope-creep, and a loud flag on any
critical file (network, auth, payment, config, CI) that needs mandatory human review. Call
`/strict-code-review` in any repo before raising a PR or asking a teammate for review. It reports
findings as comments by default and only edits files when you explicitly ask it to apply a fix.

Install:

```bash
/plugin install strict-code-review --marketplace <owner>/<repo>
```

See the repository root `README.md` for full usage instructions, including the companion static
rubric for GitHub Copilot.
