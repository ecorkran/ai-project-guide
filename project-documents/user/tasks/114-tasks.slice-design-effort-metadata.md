---
docType: tasks
slice: slice-design-effort-metadata
project: ai-project-guide
lld: user/slices/114-slice.slice-design-effort-metadata.md
dependencies: [yaml-schema-standardization]
projectState: "Documentation-only guide repo; cf accepts effort, but design validation needs the guide installed at its consumer-project path."
dateCreated: 20261221
dateUpdated: 20261221
status: in_progress
---

## Context Summary
- Working on the slice-design-effort-metadata slice (114).
- Add a design-stage `effort` estimate, an integer from 1 to 5 on the slice-plan scale.
- A scope change updates the design estimate only; a change without scope impact leaves it unchanged.
- Existing designs are not bulk-backfilled, and the `cf` validator is not changed.
- Dependency: completed slice 110 (`yaml-schema-standardization`).
- Next planned slice: none currently specified.

## Tasks

- [x] **Task 1: Add the effort field to the canonical slice-design schema**
  - **Objective:** Define the required design-stage estimate in `file-naming-conventions.md`.
  - [x] Add `effort` to the canonical `slice-design` frontmatter example.
  - [x] State that it is an author-set integer from 1 to 5 for the design's current scope, distinct from the slice-plan estimate.
  - **Success Criteria:**
    - [x] The canonical schema defines `effort` and its range and meaning.
    - [x] `cf validate frontmatter` accepts the new design frontmatter.
  - **Files:** `file-naming-conventions.md`
  - **Commit**: `docs: add design effort to canonical schema`

- [x] **Task 2: Add the effort field to the slice-design template**
  - **Objective:** Ensure new slice designs include the design-stage estimate.
  - [x] Add an integer example for `effort` to `project-guides/templates/slice-design.md`.
  - [x] Tell authors to replace the example with their own estimate; do not imply a default.
  - **Success Criteria:**
    - [x] The template contains `effort` in its frontmatter.
    - [x] The template explains that the example must be replaced with an estimate from 1 to 5.
  - **Files:** `project-guides/templates/slice-design.md`
  - **Commit**: `docs: add effort to slice design template`

- [ ] **Task 3: Document effort updates when scope changes**
  - **Objective:** Define how authors set and maintain `effort` in `project-guides/guide.ai-project.004-slice-design.md`.
  - [ ] Explain that authors set the initial estimate when writing the design.
  - [ ] Explain that revisions during design review, task breakdown, or code review update the design estimate only when planned work changes materially.
  - [ ] State that scope-neutral clarifications leave `effort` unchanged and the slice-plan `Effort:` estimate is never revised by this rule.
  - [ ] State that existing designs are not bulk-updated; add `effort` when a scope-changing revision is made.
  - **Success Criteria:**
    - [ ] The guide covers the initial estimate, scope-changing revisions, scope-neutral edits, and existing designs.
    - [ ] The canonical schema, template, and guide describe one consistent 1-5 estimate contract.
    - [ ] `cf validate frontmatter` passes for the new design, slice plan, and initiative plan.
    - [ ] `cf validate design` passes for the new design using the checked-in guide template. If needed, create the ignored local guide alias at `project-documents/ai-project-guide/project-guides` temporarily, then remove it.
    - [ ] `git diff --check` passes, and no existing slice-plan `Effort:` values are changed.
  - **Files:** `project-guides/guide.ai-project.004-slice-design.md`
  - **Commit**: `docs: define design effort scope update rules`
