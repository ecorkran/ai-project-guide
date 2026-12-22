---
layer: process
phase: 5
phaseName: task-breakdown
guideRole: primary
audience: [human, ai]
description: Phase 5 playbook for converting slice designs into granular task lists.
dependsOn:
  - guide.ai-project.process.md
  - guide.ai-project.003-slice-planning.md
  - guide.ai-project.004-slice-design.md
dateCreated: 20260217
dateUpdated: 20261207
---

#### Summary
This guide provides instructions for converting slice designs into granular, actionable task lists. This is Phase 5 in `guide.ai-project.process`. Phase 5 needs a finished slice design (Phase 4 output) whose required review has passed.

The goal is to produce a task list that can be executed in a single context session by a junior AI or human developer. Each task must be self-contained enough to complete without requiring product decisions.

#### Role
Senior AI performs this phase. "Phase Approval" in `guide.ai-project.process` says when Phase 6 (implementation) may start.

#### Inputs
* guide.ai-project.process
* guide.ai-project.005-task-breakdown (this document)
* {slice-plan} - slice plan for our architectural component (phase 3 output)
* {slice} - slice design (Phase 4 output)
* rules/ - directory containing coding rules and guidelines organized by platform/technology
* tool-guides/{tool}/ - for each tool referenced in the design

If the slice design does not exist, stop and say so. A missing tool guide is handled under What to Include.

#### Output
A task file saved as `user/tasks/{sliceindex}-tasks.{slicename}.md`, where `{sliceindex}` matches the parent slice's numeric index (preserving lineage per `file-naming-conventions.md`).

#### Task File Format

##### Front Matter and Context
Every task file begins with YAML front matter and a context summary. See `file-naming-conventions.md` for the canonical YAML schema reference.

```yaml
---
docType: tasks
slice: {slice-name}
project: {project}
lld: user/slices/nnn-slice.{slice-name}.md
dependencies: [list-of-prerequisite-slices]
projectState: brief description of current state
dateCreated: YYYYMMDD
dateUpdated: 20261129
status: not_started
---

## Context Summary
- Working on {slice-name} slice
- Current project state and key assumptions
- Dependencies and prerequisites
- What this slice delivers
- Next planned slice
```

##### Checklist Format
Use the checklist format defined in `guide.ai-project.process` under Task Files. Key rules:
- L1 items have checkboxes and describe the task objective
- L2 items are indented with checkboxes for important sub-items and all success criteria
- L3 subtasks (if needed) are numbered
- Success criteria remain at L2 level, not separated from their task

##### File Length
Keep task files to approximately 450 lines or fewer. If considerably more space is needed:
1. Rename current file `nnn-tasks.{task-section-name}-1.md`
2. Add new file `nnn-tasks.{task-section-name}-2.md`
3. Continue as needed

Do not split a file for less than ~100 lines of overrun.

#### Task Quality Requirements

Each task must have:
- **Clearly defined scope**: Precise and narrow. One concern per task.
- **Actionable instructions**: Unambiguous enough for a junior AI or human developer to complete without product decisions.
- **Success criteria**: Specific, measurable definition of "done."

Tasks should be organized so they can be completed sequentially.  Create separate sub-tasks for each similar component rather than grouping them.

#### Testing Strategy: Test-With, Not Test-After

Tests for a component must be the immediate successor task to that component's implementation, not batched into a separate testing phase. This principle is called **test-with** and applies to all task breakdowns.

**Why this matters for AI-driven execution:**
AI agents executing tasks lack the mental continuity a human developer maintains across a coding session. If tests are deferred, defects introduced early compound silently through subsequent tasks. Catching issues immediately after implementation — while the component is the "current concern" — keeps the feedback loop tight and prevents rework cascades.

**Rules:**
- **Test infrastructure first.** If the slice requires new test scaffolding (conftest, fixtures, test utilities), that task must appear before any implementation tasks that will be tested.
- **Pair implementation with tests.** Each implementation task or logical group of closely related implementation tasks must be immediately followed by its corresponding test task. Never batch all tests at the end.
- **Tests gate forward progress.** A test task's success criteria must pass before subsequent implementation tasks begin. This is implicit in sequential ordering — place the test task between the implementation it validates and the next implementation that depends on it.
- **Cover the design's Test Cases.** Each line in the slice design's `### Test Cases` section becomes a test in the test task for the behavior it covers, never a task of its own.
- **Pure TDD is not required.** Writing tests before implementation (red-green-refactor) is acceptable but not mandated. The minimum expectation is that tests are written and passing immediately after their corresponding implementation, within the same logical unit of work.

**Example ordering (correct):**
1. Project setup
2. Test infrastructure (conftest, fixtures)
3. Implement models
4. **Model tests** ← immediately after models
5. Implement provider registry
6. **Provider registry tests** ← immediately after registry
7. Implement config
8. **Config tests** ← immediately after config
9. Full validation pass

**Anti-pattern (incorrect):**
1. Project setup
2. Implement models
3. Implement provider registry
4. Implement config
5. Test infrastructure ← too late
6. Model tests ← 3 tasks too late
7. Provider registry tests
8. Config tests
9. Full validation pass

#### Commit Strategy

The breakdown decides where commits happen by writing `**Commit**:` marker lines. The implementing agent commits only at those markers, so each marker is a commit and everything between markers is not. Do not batch all commits into a single final task: a mid-slice failure would mean redoing all work.

**Rules:**
- **Marker format.** A marker is a plain line, e.g. ``**Commit**: `type: message` ``. Never make it a checkbox: a checkbox would need a check-off after the commit, which is a check-off-only commit.
- **Place markers at working, tested points.** Each marker leaves the project buildable (or at minimum non-broken). By default put one after each task, or after a group of closely related tasks, together with their tests.
- **A marker may go mid-task.** For example, after verification and before a destructive step.
- **Tests share the marker after them.** A test task shares the marker that follows it, so an implementation and its tests commit together. A test-infrastructure task gets its own marker.
- **Verify before destructive tasks.** When a task sequence involves creating something new and then deleting the old version (migration, extraction, refactoring), insert a build/test verification step between creation and deletion, with a marker after verification passes so the old files are still recoverable if needed.

#### Check the Plan Against the Code
Before the file is finished, open the existing code and tests the tasks touch. The tasks reviewer makes these same checks, so make them first.
- **Dependents.** For everything a task creates or changes (file, table, migration, test, command, signature, error type), open the code and tests that depend on it. Cover in that same task what the change breaks: callers, existing tests, errors nothing catches, counts and pins.
- **Claims.** Check every claim the file makes about existing code (a file, function, signature or count it names) against the code.
- **Leftover states.** For each state a step can leave on disk or in a store, including a step killed partway, make sure some command in the plan continues or undoes it, whatever order commands run in. A state only a person editing files can end is a defect.
- **Commit markers.** At every `**Commit**:` marker the tree works: nothing committed there depends on something a later task builds.

##### Existing tests: state a rule, not a list
A complete list of the tests a change breaks comes only from running the suite, which cannot happen before the code exists. Do not write "these tests change; if any other fails, fix the code, not the test". Every test the list misses becomes a contradiction. State a rule:
- Mechanical updates (a changed type or signature, a moved or deleted name, a pinned set, count or text) are made in the task that makes the change.
- A test may change what it asserts only where a named design decision reverses the behavior it pins. The implementer notes each such test under the task.
- Naming the tests already known is fine, as examples and not as the whole list.

#### What to Include
- Consult `ai-project-guide/tool-guides/{tool}/` for each tool referenced in the design. If there is none, use the tool's own current documentation (docs lookup or web) and continue. Do not stop or ask.
- If the project contains or will contain `package.json`, include a setup task that adds scripts from `snippets/npm-scripts.ai-support.json`.
- Tasks may reference the slice design document rather than duplicating large sections of it.  Ensure references are accurate.

#### What to Avoid
- **Time estimates** in hours/days. Relative effort (1-5 scale) is acceptable.
- **Extensive benchmarking** tasks unless specifically relevant to this slice.
- **Speculative risk items**. Include only if truly relevant.
- **Open-ended human-centric tasks** such as SEO optimization. Only include tasks that can reasonably be completed by an AI.
- **Code in the task file**. This is a planning task, not a coding task. Code segments should be minimal and limited to what is necessary to convey information.
- **A step that merges the slice branch into the target, anywhere in the task file**: no merge task, sub-item, or Success Criteria, including combined items such as "Commit and merge" or "Merge and release". The merge happens in Phase 7 (Slice Integration), after the code review, which itself expects all tasks already complete. A merge item either lands the slice on the target before review, if an agent runs it, or deadlocks Phase 6 completion, if it can't be checked off. The last task ends at a commit on the slice branch. The Git Rules merge steps apply only in Phase 7, so do not turn them into a task.
- **A push of the slice branch or the target, anywhere in the task file**: same rule as the merge. Phase 6 ends at a local commit on the slice branch. The slice branch and the target (`main` or the integration branch) are pushed only when the Project Manager asks or a release step or pipeline they started does it. A push of a throwaway branch that a task itself creates (for example a scratch branch for a draft test PR) is ordinary task work: write it as a task, and write the task that deletes the branch and closes the PR.
- **A fallback written as a checkbox**: a fallback is not a checkbox. "If the API returns 404, use the recorded fixture" is a condition that normally never fires, so its box stays open forever and the task can never be checked off. Write fallbacks as plain text under the task, never as `[ ]` items.
- **A task that depends on an outcome a later step produces**: every task must be completable, and checkable, in order. For example, a final "walk the success criteria" task cannot be ticked when one criterion depends on a finding from another task. Put each criterion's check next to the work that makes it true. The final validation task only confirms that those checks passed.

#### Handling Insufficient Information
If a design item cannot be turned into tasks because the design leaves open a choice that changes behavior, scope, stored data or another slice's contract, that is a design defect: stop and report the question as the design's missing `pending-pm` decision. For any other gap, decide it, update the design to match, note the decision in the Context Summary and continue.

No task may wait on a Project Manager decision or a PM-supplied artifact (for example "stop and ask the PM to confirm X" or "ask the PM for a fixture"). Resolve it before writing the task list. Anything an agent can do with the access it has (create a branch, push a throwaway branch, open a draft PR, capture a fixture, start a local service) is a task, never a precondition. Record a slice precondition only when going on needs one of the five `BLOCKED:` reasons in the general rules, and name which one. A slice design with a `Status: pending-pm` decision is not ready for task breakdown.

#### Procedure
1. Review all inputs: slice design, spec, HLD, relevant tool guides, and rules.
2. Break the design into sequential, granular tasks following the format above.
3. Create separate sub-tasks for similar components (don't batch them).
4. Verify each task has clear scope, instructions, and success criteria.
5. Review the complete task list against the slice design to confirm full coverage.
6. Verify file length is within guidelines.

#### Success Criteria
Phase 5 is complete when:
- Task file exists with proper front matter and context summary
- All design elements are accounted for in the task list
- Each task is completable by a junior AI with clear success criteria
- Tasks are sequentially ordered with dependencies respected
- File length is within guidelines

