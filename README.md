# code-review-thomas

A code review skill for [Claude Code](https://code.claude.com). It reviews a diff the way I review a teammate's pull request: first the bugs the diff introduces, then what makes a codebase rot over time. That means code nothing calls, comments that repeat the code, tests that can't fail and patterns the rest of the repo doesn't use. Coding agents make several of these mistakes too, so the skill also works as a first pass on code an agent wrote.

The review reads like a PR comment: a one-line verdict, then numbered findings with `file:line`, so the reply can be "fix 2 and 5".

## What it checks

- **Bugs the diff introduces:** new data handled on one path but not the next, rules only the client enforces, copies of a changed helper elsewhere, cache keys, private data in public responses, writes that can half-apply, load.
- **SEO** on every page search engines index: rendering mode, what the server HTML contains, layout shift, metadata, structured data, redirects and robots rules.
- **YAGNI and dead code:** everything the diff adds needs a caller.
- **Comments and lint suppressions** that a better name or shape would remove.
- **Tests** that can't fail or only repeat another one, and risky logic with no test.
- **Fit:** helpers, folders, effects and Tailwind values that ignore how the codebase already does it.
- **i18n keys and feature flags**, including the data a flagged feature writes.

## Install

As a plugin:

```sh
claude plugin marketplace add SerDiuK/code-review-thomas
claude plugin install code-review-thomas@code-review-thomas
```

Then run it as `/code-review-thomas:code-review-thomas`. Alternatively, copy `skills/code-review-thomas` into `~/.claude/skills/` and run it as `/code-review-thomas`.

It uses `git`, `gh` for pull requests, and [crit](https://crit.md) for `--crit`.

## Usage

- With no argument, it reviews the current branch against the default branch, plus uncommitted changes. Pass a PR number, branch, commit range or path to review that instead.
- `--deep`: a few parallel agents also review the code the diff didn't touch, and verifiers try to disprove the findings that matter.
- `audit`: the same agents review the whole repo instead of a diff.
- `--crit`: the findings are posted as inline comments in a [crit](https://crit.md) review.

## A note on tone

SKILL.md is written for the model, not for people. Its wording is firm because a model tends to skip some checks, such as comments, tests and SEO, unless they are mandatory and get their own pass. The review it writes follows one rule: if I wouldn't type it in a PR comment to someone I respect, it stays out.

## License

MIT
