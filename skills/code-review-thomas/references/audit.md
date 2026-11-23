# Audit

`audit` runs deep mode's machinery (`deep.md`) on the whole repo the session runs in, as it stands: HEAD plus uncommitted changes. There is no diff, so the checks under "What to look for" in SKILL.md that don't need one apply to the code itself. Nothing gets written. Follow `deep.md` with these differences.

## Limits

- **Agents.** Count the tracked source files (`git ls-files`, without lockfiles, generated or vendored code, assets, fixtures and migrations): two area agents under about 300, three up to about 1,000, at most four beyond.
- **Budgets, one owner per question, verification:** as in `deep.md`.
- **Exclusions:** also generated and vendored code, migrations already applied, and anything the agent docs record as a decision.
- **Findings:** at most 20; say how many smaller ones were left out.

## 1. Setup

No worktree and no diff: agents read the checkout at `git rev-parse --show-toplevel` and write only in their scratchpad folders. Everyone reads only what `git ls-files --cached --others --exclude-standard` lists, so nothing gitignored: no `.env*` values, no local data.

## 2. Brief

First read the agent docs, the README, the manifest and its dependencies, the build, deploy and CI config, the entry points (routes, handlers, jobs, CLI commands, scripts) and the test layout. Then write `audit-brief.md` in your scratchpad directory, in place of `deep.md`'s brief:

- **Paths.** The root, the HEAD sha, and one scratchpad folder per agent.
- **The repo.** What it does in two or three sentences, and the load it expects (who runs it and how many, from the README and deploy config).
- **Areas.** As in `deep.md`, each with its paths, ranked by what a mistake costs: money, auth and security, stored data, then the rest.
- **Flows.** Per area: where data comes in, what is stored, what goes out.
- **Rules.** Three to five per area, from the agent docs or what the code relies on, each owned by one area.
- **Decisions.** What the docs record as decided, so agents test the code against them instead of re-arguing them.
- **Out of scope.** As in `deep.md`, plus the exclusions above.

## 3. Area agents

Take the top-ranked areas that fit the agent count and list the rest under `Not checked:`. Each agent's prompt, in place of `deep.md`'s:

> You're auditing <areas> of the repo at <root> (HEAD <sha>). Read <brief path> and the agent docs of each app you look at.
>
> Read-only everywhere: write only in <scratchpad folder>, never in the repo, another worktree (including its `node_modules`) or a shared cache. Read only files git tracks or doesn't ignore. Budget: about 60 tool calls; when you reach it, stop and report what you have.
>
> Read your areas' main flows in full: input from users, money, auth, data writes, background jobs, anything shared between processes. Then answer, with the checks in <skill path>/SKILL.md:
> 1. **Bugs,** including Risk, and Load against the load in the brief.
> 2. **Rules you own: <rules>.** Does any path break one of them? Which test fails when it breaks? Risky logic with no such test is a finding.
> 3. **Twins.** Is the same rule implemented twice, in your areas or in another, and do the copies agree?
> 4. **Lean.** YAGNI and dead code, a wrapper that only passes calls through, an abstraction with one implementation, a helper the repo or the platform already has (name the path), near-copies that must change together.
> 5. **Fit.** The same thing done two ways in your areas, often a migration left half-done, and which one the agent docs name.
> 6. **Tests.** Noise and redundant tests, as under Tests.
> 7. **Shape.** Effects that shouldn't be effects, shim files that only re-export, and, for public indexable pages, the SEO checklist.
>
> Skip what the brief marks as decided or out of scope. For each finding give `file:line`, the failure (inputs → wrong outcome) or, for a lean finding, what goes, the fix, and a severity (high, medium or low). Most severe first.

## 4. Verify

As in `deep.md`, with the root in place of the worktree and without "behaviour that's already on the default branch": in an audit, everything is. A finding that a recorded decision explains is REFUTED.

## 5. Repo-wide sweeps

While the agents work, grep the whole tree in the main thread for what no single area can see:

- **Unused surface.** Exports with no importer outside their own file, tests and barrel; dependencies nothing imports; env vars in the example file that nothing reads, and ones the code reads that it doesn't list; flags nothing reads. Before calling anything unused, rule out what the framework or tooling loads by convention (pages, layouts, route handlers, middleware, config files, script entry points) and string or dynamic references.
- **Hygiene.** Inline comments and prop JSDoc, lint suppressions, TODOs without a ticket, commented-out code, leftover logging, arbitrary Tailwind values, and i18n keys missing from a locale or used nowhere.

Report findings of one kind as one finding with its files.

## 6. Output

- **Opening line:** what the repo does and the load you assumed, then the verdict ("Healthy, nothing to fix" or what to fix first).
- **Findings,** numbered across the review, most severe first: bugs and risk, then risky logic without a test, then lean, fit and hygiene. Each gets `file:line` and one sentence on the failure and the fix, plus "plausible" when it wasn't confirmed. Unverified findings go in one short list at the end.
- **Last lines:** `Not checked:` with the areas or flows you didn't read, then how many agents ran and how many minutes the audit took.
- `--crit` doesn't apply: crit comments on a diff.
