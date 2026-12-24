---
name: fixes-rules
description: "How to make a fix (any work committed as fix:) without slice ceremony. Use for bugs, regressions, broken behavior, or an issue to be closed with Fixes #n."
steps: [design, tasks, implement, dispatch]
alwaysApply: true
---

### Fixes

A fix is any work that will be committed as `fix:`. Decide the commit type before starting. A fix, and a feature too small to be a slice, follow this instead of the slice workflow.

Before starting, read `cf config get git.pull_requests`. An "Unknown config key" error means this `cf` predates the key: treat it as `none`. Any other error is a failure to fix, not a `none`.
- `none`: commit to the target, as the bullets below say.
- `fixes`: every code change outside a slice (fix, small feature, refactor) goes through a reviewed pull request, as **Pull requests** below says. Where a bullet says to commit to or work on the target, or says no branch or review, **Pull requests** replaces it. Docs, planning and release commits still go straight to the target.
- `all`: not supported yet. Stop with an error that says so; do not treat it as `fixes`.

- **Feature, not fix:** a fix restores intended behavior; new capability is a feature. A feature gets its own slice only when it is a vertical slice of functionality: it needs design, spans several components or steps, or changes a file or state format others depend on. Anything smaller (a new flag, a behavior change, a few dozen lines) takes the small path below and is committed as `feat: {summary}`, with no slice, branch, task file or review. Say which path in one line and start. Size alone never turns a fix into a feature.
- **Small fix or small feature:** the issue, or the PM's request when there is no issue, is the spec. Write a test that fails for the reported reason (for a feature, a test of the new behavior), make the change, run format, lint, typecheck and the touched area's tests, then commit to the target as `fix: {summary}` or `feat: {summary}`, adding `Fixes #{n}` when an issue exists. No branch, task file or review.
- **Fix that needs several steps:** add a task group titled with the issue number to the standing fixes task file (`9nn-tasks.standing-fixes.md`) and work it on the target, committing at the group's `**Commit**:` markers, or once per group if it has none. If the project has none, create it as the process guide describes under Fixes.
- **Found while implementing a slice:** a bug in the slice's own code is part of the slice. For anything else, file an issue only if it is actually broken, or high severity and at least reasonably likely to occur. Otherwise leave it and continue.
- No review unless the Project Manager asks.

**Pull requests** (`git.pull_requests` is `fixes`). One pull request per fix; fixes that change the same code share one. The setting is the Project Manager's standing authorization for the pushes and the merge in these steps, `main` included. If there is no GitHub remote, or `gh` is missing or not signed in, stop with an error. Never fall back to a local merge.
1. Bring the target level with the remote before branching: `git pull --no-rebase origin {target}`, then `git push origin {target}`. Otherwise its unpushed commits land in the pull request. If the push is refused, report the error; never force it.
2. Branch from the target, named as the git rules say. Write the failing test, make the change, run the checks and commit, as above.
3. Open the pull request against the target: push the branch and use `gh pr create --base {target}` with a body you wrote. `sq pr create --base {target}` also works when `sq --version` is newer than 0.26.1; do not use it on a fix branch before that, because it can publish model chatter as the body (squadron#427).
4. Review it with `sq review pr {number} --post --inline`, or the project's own reviewer. Compare the review's verdict with `cf config get workflow.review_threshold`. Do not use the exit code: `sq` exits 0 for both PASS and CONCERNS.
5. Fix the findings that are real, rerun the checks and push. If the verdict did not clear the threshold, review again and repeat. If it did, no second review is needed.
6. Once CI, if there is any, is green, merge with a merge commit: `gh pr merge {number} --merge --delete-branch`. Then check out the target and `git pull --ff-only origin {target}`. If GitHub refuses the merge, leave the pull request open and report the rule that blocked it. Never use `--admin`, and never change the repo's rules to get past it.
7. If the review saved a file in the project, commit it on the target as `review: {summary}` and push the target. Do not commit it on the fix branch, where it would change the pull request after its review.
