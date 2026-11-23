# Deep mode

The light review reads the diff. Deep mode also reads what the diff didn't touch: code that now receives the new data, the rules that data must keep on every path that writes it, and what each audience gets. It runs in five steps (setup, brief, area agents, verification, output) with general-purpose agents. Start each step's agents in one message so they run in parallel, and start each verifier as soon as its area agent reports.

## Limits

Deep mode is capped so it stays quick and affordable:

- **Agents.** Pack the areas the diff reaches into two area agents for a diff under about 60 changed files, three up to about 150, and at most four beyond that. Give each agent its own files, with no overlap.
- **Budgets.** About 60 tool calls per area agent and 40 per verifier. An agent that reaches its budget stops and reports what it has, most severe first.
- **One owner per question.** Each rule in the brief, and each cross-cutting check (cache keys and memo comparators, exposure and ownership, risk, load), belongs to the one area whose code enforces it. The other agents skip it.
- **Verification where it matters.** Verify the findings that touch money, security, personal or stored data, and those the area agent rates medium or higher. List the rest as unverified.
- **Exclusions.** The brief names what the user has ruled out, so no agent spends time on it.

## 1. Setup

For a PR or a branch, check out its head in a detached worktree next to the repo, so agents read the right code without touching the user's checkout:

1. Fetch the head: `git fetch origin pull/<n>/head`, or the branch.
2. Create the worktree: `git worktree add --detach ../<repo>-review-<n> <sha>`.
3. Save the diff against the merge base to `diff.patch` in your scratchpad directory.

Remove the worktree with `git worktree remove` once the review is delivered.

## 2. Brief

Before starting any agent, write the brief to `deep-brief.md` in your scratchpad directory. Build it from the diff, the PR description, and the plan or PRD when the repo keeps one.

- **Paths.** The worktree, the merge base, `diff.patch`, and one scratchpad folder per agent.
- **New data.** What the diff stores, indexes or starts reading (columns, document fields, snapshot fields, enum values, kinds, files), and what an empty value means.
- **Real values.** When the feature reads a field that already exists, list the values it takes in the local database (a read-only `SELECT DISTINCT … LIMIT 200`), so placeholders such as `none`, `N/A` or empty strings show up before any agent starts.
- **Precedent.** The existing concept the feature says it behaves like ("like X"), or failing that its closest sibling.
  - For a concept, grep its branch sites (flags, filters, type guards, query params, enum checks). List the files that branch on it but never mention the new concept, split by area: each slice is that agent's checklist.
  - For a pattern (another webhook handler, another stored document, another screen of the same kind), list the sibling implementations instead. The agents compare retention, ownership checks, errors and limits.
- **Namesakes.** Places that already use the new concept's names for something else, such as a product attribute, a status value or an import field.
- **Areas.** The repo's business areas, from its layout (the agent docs, its apps, domain and feature packages). Each groups code that shares data and rules, such as billing, accounts, the core domain, each client app, the public API, and SEO and routing.
- **Rules.** Three to five rules the feature depends on, one sentence each: what must hold whichever path writes the data. Name the area that owns each one.
- **Audiences.** The list under Feature-flag coverage in SKILL.md, plus any the feature adds. Installed app versions count with or without a flag.
- **Decisions and claims.** Known limitations, accepted trade-offs and out-of-scope items, each with the assumption it rests on, and the PR description's claims. Agents test the assumptions and claims against the code; they don't re-argue the decisions.
- **Checked facts.** What you've already established, with its evidence, so no agent redoes it.
- **Out of scope:**
  - product and UX opinions;
  - deploy order and version skew between parts that ship in the same deploy;
  - anything else the user has ruled out.

## 3. Area agents

Take the areas from the brief that the diff reaches and pack them into agents (see Limits). Name the areas you skipped in the output. Each agent's prompt is the brief below, with the placeholders filled in and the agent's checklist appended:

> You're reviewing <target> in <worktree> for these areas: <areas>. The merge base is <base sha> and the diff is in <diff path>. Read <brief path> and the AGENTS.md of each app you look at.
>
> Read-only everywhere: write only in <scratchpad folder>, never in the repo, another worktree (including its `node_modules`) or a shared cache. Read-only queries to the local database, the observability and issue-tracker tools you have, or other repos are fine. Budget: about 60 tool calls; when you reach it, stop and report what you have.
>
> In your areas, answer:
> 1. **Precedent.** Does each file on your checklist handle the new concept, or have a reason not to? For a pattern, where does the new code differ from its siblings?
> 2. **Untouched readers.** What does code the diff didn't change do when it receives the new data?
> 3. **Touched code.** Where the diff handles the new data on one path, what about the next path in the same function or query, and a record that is both the precedent and the new concept?
> 4. **Rules you own: <rules>.** Does any existing write path break one of them or silently lose the new data? Which test fails when each one breaks? A rule with no such test is a finding.
> 5. **Audiences.** What does each audience get in your areas, with the flag on and off when there is one?
> 6. **Twins.** Do copies of the helpers the diff changes, and other implementations of the same rule (SQL, search scripts, other apps), still agree?
> 7. **Checks you own: <checks>,** as described under Bugs in <skill path>/SKILL.md.
>
> Skip what the brief marks as checked or out of scope. Report technical findings only, and not an operation that just doesn't support the new data yet. For each finding give `file:line`, the failure (inputs → wrong outcome), the fix, a severity (high, medium or low), and whether the PR introduced it or it's already on the default branch. Most severe first.

## 4. Verify

As each area agent reports, start one verifier for its findings that need it (see Limits), with this prompt:

> You're verifying findings from a review of <target> in <worktree>, areas <areas>. Read <brief path>. For each finding, decide whether it's true by reading the real code path; line numbers may be stale.
>
> Try as hard to refute it as to confirm it: it may be wrong, overstated, guarded elsewhere, or behaviour that's already on the default branch. You may run an existing spec, or a throwaway script or query from <scratchpad folder>. Write nowhere else: not in the repo, another worktree (including its `node_modules`) or a shared cache. Budget: about 40 tool calls.
>
> For each finding answer CONFIRMED, PLAUSIBLE or REFUTED, with one line of evidence and the corrected `file:line`. Report anything new you notice on the way, with its own verdict.

Drop REFUTED findings and mark PLAUSIBLE ones.

## 5. Output

While the agents work, run the light review's other passes in the main thread: comments, tests, YAGNI, dead code, fit, i18n and SEO. The Bugs checks belong to the area agents. Then merge and dedupe everything into one review:

- **Order.**
  - When the feature is flagged, order the deep findings by gate:
    - **Before the first cohort:** it affects people without the flag, money or stored data as soon as anyone has the flag.
    - **Before default-on.**
    - **Later.**
  - Otherwise, order them by severity.
- **Each deep finding** gets `file:line`, one sentence on the failure and the fix, plus "already on <default branch>" when the PR didn't introduce it and "plausible" when it wasn't confirmed. Unverified findings go in one short list at the end.
- **Light findings** follow, as in Output. Its size guidance doesn't cap the deep findings: report every one that survived verification.
- **With `--crit`,** post everything as "Output to crit" describes, with the gate and verdict at the start of each body.
- **Numbering** runs across deep and light findings, in the order above.
- **Last lines:** `Not checked:` as in SKILL.md's Output, then how many agents ran and how many minutes the review took.
