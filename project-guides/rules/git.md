---
name: git-rules
description: Git workflow conventions including commit message format, branch naming, PR process, and merge strategy. Use when committing, creating branches, or preparing pull requests.
steps: [design, tasks, implement, dispatch]
alwaysApply: true
---

### Git Rules

#### Branch Naming
A branch corresponds to one unit of work: slice implementation (Phase 6). Planning work (Phases 0–5: concept, initiative plan, architecture, slice plan, slice design, task breakdown, and reviews of those artifacts) does not get its own branch — it commits directly to the current integration target (see below). Fixes and other code changes outside a slice do not get a branch either, and commit to the target per `fixes.md`, unless `git.pull_requests` is `fixes`.

- **Slice work** → `{index}-slice.{name}`, where `{index}` is the slice's index and `{name}` is the document name without the `.md` extension.
- **Work outside a slice, when `git.pull_requests` is `fixes`** → `{type}/{issue}-{name}`, where `{type}` is the commit type and `{name}` is a short kebab-case summary. Leave out `{issue}-` when there is no issue. Never use the slice form: `sq pr create` would pull in slice documents.

##### Integration branch
A project may configure an **optional** integration branch that work forks from and merges into, instead of `main`. Read it with `cf config get git.integration_branch`. This key is optional and defaults to empty:

- **Unset (default):** no change from plain historical behavior. Work branches fork from `main` and merge into `main`, named exactly `{index}-{type}.{name}` — no prefix.
- **Set** (e.g. `dev/erik`):
  - Work branches are named the same as when unset — `{index}-{type}.{name}` (e.g. `910-slice.foo`), with no prefix.
  - Work branches fork **from** `{integration_branch}`, not `main`.
  - Work branches merge **into** `{integration_branch}`, not `main`.
  - **Never merge `{integration_branch}` into `main` unless the Project Manager named a release or a merge that includes it** (BLOCKED: a merge into `main` nobody authorized). Syncing `{integration_branch}` from `main` is allowed. If it conflicts, resolve the conflict, run the tests, and say what you resolved; if the tests fail afterwards, `git merge --abort` and continue without the sync, noting it.

The integration branch affects **git topology only** (fork point and merge target) — not the branch name. It does not move documents or change where artifacts resolve — the `project-documents/user/...` layout under the branch is unchanged. The configured value is relative and contained (never absolute, never `..`, no trailing slash, no Windows drive/`\`); `cf` rejects invalid values when the key is set.

##### Worktrees
The target is a property of the config, never of the checkout. The branch you happen to be on is not evidence of the target — always read it (step 1 below), in the primary tree and in every git worktree.

`git.integration_branch` is stored per checkout directory, so each git worktree registered with `cf worktree init` resolves its own value. The convention is that a worktree's value is that worktree's own long-lived branch: planning work commits there, slice branches fork from it and merge back into it, and the normal checklist below applies unchanged. This gives a hierarchy of `main` ← integration branch ← worktree branch ← slice branch.

- **Upward merges:** a slice branch merges into its target in Phase 7. A worktree's branch merges into the integration branch it was forked from once the slices on it are merged, using the same merge steps. A merge into `main` follows the rule above. Refreshing a worktree's branch from either is allowed, with conflicts handled as for the integration-branch sync above.
- **Unregistered worktree:** if you are in a git worktree and `cf worktree list --json` has no entry whose `worktreePath` is your checkout's root (use `--json`; the plain table abbreviates paths), the value `cf` returns belongs to the primary checkout, not to this worktree. Do not use it. Register the worktree with `cf worktree init`, giving the worktree's own long-lived branch as its integration branch, say so in one line, and continue. If the worktree is on a slice branch and has no long-lived branch of its own, use the branch the slice branch was forked from.
- **Target checked out elsewhere:** git refuses to check out a branch that another worktree already has checked out. Do not force it and do not pick a different target. Find the worktree that has the target (`git worktree list`). If `git -C {that tree} status --porcelain` is empty, run the merge there with `git -C {that tree} merge {branch-name}` and say so. If that tree has uncommitted changes, leave the slice branch unmerged, note which tree holds the target, and report it; this is not a `BLOCKED:` reason.

Before starting work:
1. read `cf config get git.integration_branch`; call its value (or `main` if empty) the **target**

**If starting a fix or other code change outside a slice:** follow `fixes.md`, which reads `git.pull_requests`. When it is `fixes`, the pushes of the target and the merge listed there are authorized. The push and merge limits under Phase 7 below are about slice branches and do not apply to them.

**If committing planning work (Phases 0–5):**
2. ensure you are on the target. Do not create or switch to a work branch. Commit directly.

**If starting slice implementation (Phase 6):**
2. determine the branch name per the rules above (no prefix, regardless of target)
3. verify you are on the target or the expected slice branch
4. if the expected slice branch does not exist, create it from the target: `git checkout -b {branch-name} {target}`
5. if the branch already exists, switch to it: `git checkout {branch-name}`
6. never start work from another unit's branch, unless the slice design names that unit as a dependency that is not yet merged; then fork from it and say so

**Merging (Phase 7 only, after code review passes):**
Phase 6 ends with the work committed on the slice branch. Do not merge the slice branch, and do not push the slice branch or the target, during implementation; never write either as a task, sub-item, or Success Criteria. Other git operations the slice's own work needs are ordinary tasks the agent does: pushing a scratch branch it created (for example to open a draft test PR), deleting that branch afterwards, pushing to a fixture repository. Never write a step as something the Project Manager must do. Merge the slice branch into the target only during Phase 7 (Slice Integration), after the slice's code review has passed:
1. re-read the target (step 1 above) — do not infer it from the current branch or from memory
2. `git checkout {target}`, then `git merge {branch-name}`
3. if the checkout fails because the target is checked out elsewhere, follow that rule above; for any other checkout failure, read the error and fix it. If the merge conflicts: `git merge --abort`, `git checkout {branch-name}`, merge the target into the slice branch, resolve, run the tests, commit, then repeat step 2. If the tests fail after resolving, leave the slice unmerged and report the conflict and the failing tests. Never force a checkout or a merge.

Do not hold a branch open across units. Delete scratch branches you created, local and remote, when the work that needed them is done.

#### Branch Protection
GitHub has two independent mechanisms: classic branch protection and rulesets. A 404 from `repos/{owner}/{repo}/branches/{branch}/protection` means only that no *classic* rule exists.
- Before stating that a branch is or is not protected, also check `gh api repos/{owner}/{repo}/rules/branches/{branch}` — it lists every active rule on the branch, including ones inherited from organization rulesets.
- Report "unprotected" only when both come back empty. If either call fails for a reason other than "not found" (permissions, auth), say so instead of concluding anything.

#### Release Versioning
Versions are MAJOR.MINOR.PATCH. What goes in the CHANGELOG does not decide the bump: a non-empty CHANGELOG, an `### Added` section, a new flag, option, parameter, config key, or check is never by itself a reason for a minor version.
- **Patch** (the default): fixes, refinements to existing systems, new flags/options/parameters/config keys, new checks or warnings, guide and documentation changes.
- **Minor**: only a new user-facing feature or a significant new AI capability.
- **Major**: only when the Project Manager explicitly asks for it.

Pick the bump yourself, state the version and the reason in one line, and continue. Never ask the Project Manager to confirm a version number.

#### Commit Messages
Use semantic commit prefixes. The goal is a readable `git log --oneline`.

Format: `{type}: {short imperative summary}`

Types:
- `feat` — New functionality or capability
- `fix` — Bug fix
- `refactor` — Code restructuring without behavior change
- `test` — Adding or updating tests
- `style` — Formatting, whitespace, linting (no logic change)
- `guides` - Update or addition to project guides (system/project level)
- `docs` — Update or addition to user/ guides or documentation (slices, readme, etc)
- `review` — Code review, design review, or audit documentation
- `package` - Updates related to packaging, npm, package.json, PyPi, etc
- `chore` — Build config, dependencies, tooling, CI

Actions (optional, use if applicable):
- `update`: primarily update/edit to existing information
- `add`: primarily addition of new code or information
- `extract`: primarily used in refactoring
- `reduce`: if primary work involves reduction or streamlining

#### Guidelines:
- Summary is imperative mood ("add X" not "added X" or "adds X")
- Keep to ~72 characters
- No period at end
- Scope is optional but useful in monorepos: `feat(core): add template variable resolution`

#### Examples:
feat: add context_build MCP tool
fix: update to handle missing template directory gracefully
refactor(core): extract service instantiation into shared helper
docs: add MCP server installation instructions to README
test: add unit tests for prompt_list tool handler
chore: update @modelcontextprotocol/server to v2.1
