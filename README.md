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

## What it leaves to CI

If a tool can check something deterministically, it belongs in CI: formatting, lint rules, types, unused code and dependencies. CI gives the same answer every time, and a model doesn't.

So the skill leaves out formatting, even when a repo's docs have rules for it, and anything else the repo's CI already enforces. If CI doesn't run a check, or lets it fail, the skill still reports what it finds. A bug that breaks something at runtime is reported either way.

That keeps reviews short and fast, and spends them on what needs judgement.

## Example

A real run, unedited: `/code-review-thomas 3` on [marktperspectief#3](https://github.com/SerDiuK/marktperspectief/pull/3) at [`f5642ef`](https://github.com/SerDiuK/marktperspectief/commit/f5642ef32013e9f1c4b13ff4746eb87435b1efa0).

> One way in left open on the demo, and two test assertions to tighten.
>
> 1. `src/mcp/chat.ts:269` — The MCP gets around the upload refusal: nothing on the demo refuses the OAuth flow or `/api/mcp`, so a visitor who connects claude.ai can call `confirm_instrument`, which writes through `ingestRaw` just like an upload, and since `clearLedger` never deletes `instruments`, the row outlives the reload (the reason this PR gives for refusing uploads) and, when it has a Yahoo symbol, every nightly sync fetches it. `ingestRaw` can't hold the check, because `loadDemo` imports through it: refuse the three confirm tools in `src/mcp/server.ts` when `isDemo`, or all of `/api/mcp` on the demo. Adding `/oauth2/consent` to `accountPaths` wouldn't do it, since authorize skips consent once the shared user has given it once.
> 2. `src/lib/auth.test.ts:87` — The IP check passes if the sign-in writes no session, and the 403 doesn't show that it worked: the demo plugin's before hook runs ahead of the endpoint's session middleware, so it refuses an empty cookie too. The `userAgent: ""` override has no test, since the request sends no user agent. Send a `user-agent` header and assert both columns on the session this sign-in created (its token is in the cookie).
> 3. `src/features/import/actions.test.ts:43` — The `$count` assertion is implied by `["rejected"]`: every `rejected` result comes from `notImported`, which writes nothing, not even a `raw_imports` row. Drop it and `before`.
>
> Not checked: the OAuth connect flow on the live demo; that `/api/mcp` is reachable there is read from the code, not tried.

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
