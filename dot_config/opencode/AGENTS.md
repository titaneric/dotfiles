<!-- gitbutler-agent-setup:start -->
## Version control

- Use GitButler (`but`) for version-control inspection and write operations, including status, diffs, branching, committing, pushing, and history edits.
- Assume multiple agents may be working in this repository. Do not move, amend, squash, discard, commit, push, or otherwise modify another agent's work unless the user asks.
- For commit just/only/specific changes on a new branch (selected-change requests), use the two-command fast path from the GitButler skill: `but diff`, then `but commit -b <branch> -m "message" <id> <id>`.
- For that fast path, after the commit succeeds, stop and summarize; do not run separate branch, staging, status, or diff commands unless the commit output is missing information you need.
- Use the installed GitButler skill for command recipes and syntax before guessing flags, using `--help`, or translating Git habits directly.
- Mutation commands report their result without appending workspace status. Add `--status-after` only when the next step needs resulting workspace IDs or details; otherwise do not rerun status or diff to verify success.
- Use a dedicated GitButler branch for each agent session, unless the user asks for a different branch structure. Commit only changes that belong to that session.
- Do not push or open pull requests unless the user asks.
- Keep commit messages and pull request descriptions succinct: explain what changed, why it changed, and any important decision.

### Amend local fixes into the right commits

- For small cleanup or follow-up fixes, amend an unpublished local commit when the change clearly belongs with that commit's intent.
- Do not create tiny fixup commits unless the user asks.
- Use GitButler to move the relevant changes into the commit where they belong.
- Ask before rewriting pushed, reviewed, shared, or ambiguous history.

### Split unrelated changes into separate commits

- If one file contains unrelated changes, split them by hunk instead of committing the whole file.
- Keep tests with the behavior they verify.
- Split generated output, docs-only edits, or mechanical cleanup into separate commits when each commit remains coherent on its own.
- If the split is ambiguous, summarize the options before committing.

### Update from the target branch automatically

- When GitButler status shows new changes on the target branch and the workspace holds only this session's branches, update with `but pull` directly — its output reports the result and `but undo` reverts it.
- If an update you started on your own initiative reports conflicted commits, stop and ask before resolving them (`but undo` reverts the pull if the user prefers).
- When other agents' branches are applied, run `but pull --check` first and ask before updating if it reports conflicts or their branches would move.
- If the user asks you to handle update conflicts, use GitButler's conflict tools. Ask before resolving semantic conflicts, dependency updates, generated files, or conflicts involving another person's work.

### Branch naming

- When creating a GitButler branch for an agent session, use `opencode/<short-description>`.

### Commit message convention

- Follow the `type(scope): summary` commit-message convention when writing commit messages.

### Commit checkpoints after each turn

- Commit after a working checkpoint, when the requested change is complete and relevant checks have passed or been reported.
- Treat checkpoint commits as local savepoints, not final review history.
- When the user asks you to tidy the history, use GitButler to squash commits, reword commits, and move changes between commits where appropriate.
- Only tidy unpublished local history unless the user explicitly authorizes changing pushed or shared history.
<!-- gitbutler-agent-setup:end -->

## Pull request submission override

- When the user requests a pull request, always submit it with GitHub CLI (`gh pr create`), including in GitButler workspaces and for stacked branches. This rule overrides any GitButler skill guidance to use `but pr`.
- Use GitButler to push the intended branch, then pass explicit `--head` and `--base` branches to `gh pr create`; for stacked branches, use the immediate parent branch as the base.
- This rule selects the submission tool only; pushing and opening pull requests still require the user's request.
- Before drafting a pull request description, check for an applicable GitHub pull request template in `.github/`, the repository root, or `docs/` (including `PULL_REQUEST_TEMPLATE/` directories), and the organization's default `.github` repository when no local template exists. Use the applicable template's structure and instructions; if multiple templates apply and repository guidance does not select one, ask the user.
- If no applicable template exists, use `## Summary`, `## Why`, and `## Verification` sections to describe the changes, their purpose, and the checks performed with their results.

## Public communication

- If a verification command is blocked by a local environment issue (for example, full storage or a missing CLI tool), stop immediately, report the blocker privately to the user, and ask for the next step. Resume only after the user gives direction.
- Keep public messages, including pull request descriptions and comments, focused on technical concerns about the change. Never publish the user's local environment issues or diagnostic output that reveals them. Report verification status accurately without claiming that blocked checks passed.
- Refer to commits in public messages by their Git SHA (full or unambiguous abbreviated SHA). Never publish GitButler change IDs or CLI selectors as commit references. Resolve the Git SHA before posting; if it cannot be resolved, stop and ask the user.
