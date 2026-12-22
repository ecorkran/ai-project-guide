---
layer: process
phaseName: meta         # meta-guide that defines all phases, not a numbered phase
guideRole: primary
audience: [human, ai]
description: Master process guide describing roles and the slice-based workflow.
dependsOn: []
dateCreated: 20250101
dateUpdated: 20261222
---

#### Overview
This document describes our AI project planning methodology and structure. Projects are organized into architectural initiatives, each broken into vertical slices that can be designed and implemented independently. This reduces complexity, improves context management, and enables AI agents to reliably execute implementation work when given properly structured context.

#### Roles
- **Project Manager & Tech Lead**: Typically a human. Oversees overall project direction, coordinates tasks, and makes key decisions. Approves phases by naming the work (see Phase Approval below).
- **Architect** (Human or AI): Provides high-level strategy, architecture design, and brainstorming support. Typically a frontier model with extended reasoning capabilities, or a senior human engineer.
- **Researcher** (AI): A deep reasoning or research-specialized model used for investigation, analysis, and complex problem exploration.
- **Senior AI (Agents)**: Specialized AI agents or tools (e.g., Claude Code, Cursor, Cline) capable of advanced tasks — code generation, advanced logic, or system design.
- **Junior AI**: Capable general-purpose models operating under agent direction. These can be strong models in their own right, but in this context they do not make product decisions and are managed by the Senior AI or Project Manager.
- **Code Reviewer** (Human or AI): Reviews code and documents findings in accordance with the AI Code Review Guide.

Note: Multiple roles can be combined in a single contributor (human or AI), and there can also be multiple contributors in a given role. The Project Manager will assign roles.

---
#### Project Phases

##### Phase Approval
The Project Manager approves a phase by naming it, or by starting a pipeline that covers it. No separate sign-off is needed, and finishing one phase does not approve the next. `rules/general.md` ("What an Instruction Covers") is the one statement of what an instruction includes, reviews among it.

**Review gates.** When `cf next` or any workflow check reports that a slice, task, or code review is required before proceeding, the review comes before the next phase. If the artifact belongs to the work you were given, run its review and fix the real findings; when a pipeline (for example squadron) is running the work, the pipeline does this. If it belongs to other work, report the gate and leave it. Never edit frontmatter to clear the gate. In particular, `review: none` in a slice-design's frontmatter is a Project Manager declaration that exempts the slice from all slice-scoped reviews; agents must not add it, must not run `cf check --set-review-none`, and must not carry it over from another document used as a template. The one exception is the project's standing fixes slice (see Fixes below), which is `review: none` by definition: an agent creating it sets that field.

**Front-load decisions.** A decision is due at the earliest phase that has the information to make it. Architecture owns any decision that crosses slices or touches process, configuration, or external systems. A phase is not complete while it holds a pending decision: take it to the Project Manager before the phase ends, never pass it down to the implementer. Automated pipelines cannot run work with a decision still embedded in it.

When working on project phases, ensure you have all required information first. If in doubt, request and obtain the required information from the Project Manager before proceeding. Do not guess or make assumptions.

##### Slices
All work is organized as slices under architectural initiatives. **Slices** are vertical cuts through the project architecture — complete units of work that deliver independent value. They include all layers needed for that functionality: UI, business logic, data storage, testing. A slice can be demonstrated and verified on its own.

Slices are grouped under architectural initiatives, each with its own architecture document and slice plan. There is no rule that an initiative cannot have more than one slice plan, but they usually don't.

##### Phases Detail

0. **Phase 0: Concept**
   - Project Manager provides an initial product concept in plain language.
   - Collaborate with the Architect to refine the vision, identify challenges, and define the core product concept.
   - Include initial tech stack identification and key constraints where known.
   - If the project involves multiple capability areas or components, identify them in the Solution Approach section. These are not yet initiatives — just the named pieces that Phase 1 will formalize.
   - Use `guide.ai-project.000-concept` for detailed guidance.
   - **Existing codebase with no planning artifacts (brownfield):** use `guide.ai-project.brownfield-adoption` instead of starting from a blank concept. It recovers the concept, architecture, and an existing-state slice plan from what is built.
   - Outcome: _A short doc describing the problem, target users, overall solution approach (including identified capability areas), and initial technology direction._

1. **Phase 1: Initiative Plan**
   - Decompose the concept into named initiatives, each representing a cohesive body of work that will produce an architecture document and slice plan.
   - PM and Architect collaborate to create a single living document per project at `user/project-guides/001-initiative-plan.{project}.md`.
   - Assign base indices to each initiative. Index gap is a project-level decision: default gap of 20 (100, 120, 140) works for most projects; broad initiatives may use wider gaps (100, 200, 300). The choice is recorded in the initiative plan and can be adjusted via re-indexing.
   - Declare cross-initiative dependencies.
   - Use `guide.ai-project.001-initiative-plan` for detailed guidance.
   - Outcome: _An ordered list of initiatives with base indices, scope descriptions, and dependency declarations._

   **Small projects** with a single initiative may combine Phase 0 and Phase 1 — the concept identifies one capability area, and Phase 1 simply assigns it a base index and proceeds to architecture.

2. **Phase 2: Architecture**
   - Establish the structural foundation that will inform slice planning. Create one architecture document per initiative identified in the initiative plan.

   **Single-initiative project**:
   - Create a project-level High-Level Design (HLD) at `user/architecture/nnn-arch.hld-{project}.md` using the 050-099 range per `file-naming-conventions.md`.
   - The HLD serves as both the architectural blueprint and the basis for slice planning.
   - Include: system architecture overview, major subsystems, technology stack rationale, data flow, integration points, infrastructure/deployment (if applicable).
   - Avoid: implementation specifics, slice-level breakdown, code examples.
   - Proceed directly to Phase 3 (Slice Planning) from the HLD.

   **Multi-initiative project**:
   - For each initiative in the initiative plan, create an architecture document at `user/architecture/nnn-arch.{component-name}.md` using the base index assigned in the initiative plan.
   - Each architecture document functions as the HLD for its initiative's scope.
   - Each initiative then gets its own slice plan in Phase 3.

   **New initiative on existing project**:
   - Add the initiative to the initiative plan (or create one if it doesn't exist).
   - Create the architecture document directly.
   - Proceed to Phase 3 (Slice Planning) for that initiative.

   The Architect role leads this phase. If we are applying technologies for which we do not have knowledge, indicate this — search in `tool-guides/` for available knowledge. Project Manager gathers missing knowledge and adds to project.

   - Outcome: _Architectural blueprint(s) that guide slice planning. One HLD for small projects, or component architecture documents for larger projects._

3. **Phase 3: Slice Planning**
   - Break the work described in the parent architecture document into manageable vertical slices.
   - Use `guide.ai-project.003-slice-planning` for detailed guidance.
   - **Parent document** (one of the following):
     - Project-level HLD (`user/architecture/nnn-arch.hld-{project}.md`)
     - Component architecture document (`user/architecture/nnn-arch.{component}.md`)
   - Categorize work into four types:
     - **Foundation work** (must be done first, hard to slice — e.g., project setup, core architecture)
     - **Functional slices** (deliver new functionality — e.g., user auth, dashboard, MCP tools, CLI commands)
     - **Migration / refactoring slices** (extract, move, or restructure existing code — e.g., monorepo extraction, storage migration)
     - **Integration work** (happens after functional or migration slices — e.g., performance optimization, deployment, documentation)
   - Each slice should be as independent as possible and deliver meaningful value (user-facing, developer-facing, or architectural enablement).
   - Strive for early testability. Build core capabilities then expand.
   - Identify dependencies between slices and create implementation order.
   - For complex initiatives, create lightweight "slice sketches" to identify potential conflicts.
   - Output location per `file-naming-conventions.md`:
     - Project-level: `user/project-guides/003-slices.{project}.md`
     - Architecture-level: `user/architecture/nnn-slices.{name}.md` (sharing the parent architecture document's base index)
   - Outcome: _Ordered list of slices with dependencies and rough effort estimates._

**For each slice, execute the following phases:**

4. **Phase 4: Slice Design (Low-Level Design)**
   - Create detailed design for the specific slice.
   - Use `guide.ai-project.004-slice-design` for detailed guidance.
   - Include specific technical decisions, data flows, and component interactions.
   - Identify any cross-slice dependencies or conflicts.
   - Create mockups or detailed specifications for UI components (if applicable).
   - Save as `user/slices/nnn-slice.{slice-name}.md` where `nnn` follows initiative-based indexing per `file-naming-conventions.md`.
   - Write from `project-guides/templates/slice-design.md` and confirm `cf validate design` passes before the phase is complete.
   - Outcome: _Detailed design document for implementing this slice._

5. **Phase 5: Slice Task Breakdown**
   - Convert slice design into granular, actionable tasks.
   - Use `guide.ai-project.005-task-breakdown` for detailed guidance.
   - For each {tool} in use described in the design, ensure that you consult knowledge in `ai-project-guide/tool-guides/{tool}/`. If not present, search web if possible and alert Project Manager.
   - Only include tasks that can reasonably be completed by an AI. Do not include open-ended human-centric tasks such as SEO optimization.
   - If insufficient information is available to fully convert an item into tasks, _stop_ and request clarifying information before continuing.
   - Save as `user/tasks/nnn-tasks.{slice-name}.md` where `nnn` matches the parent slice's index per `file-naming-conventions.md`.
   - Include YAML front matter and context header:
     ```yaml
     ---
     slice: {slice-name}
     project: {project-name}
     lld: user/slices/nnn-slice.{slice-name}.md
     dependencies: [list-of-prerequisite-slices]
     projectState: brief description of current state
     dateCreated: YYYYMMDD
     dateUpdated: YYYYMMDD
     status: not_started | in_progress | complete | deferred | deprecated
     ---
     
     ## Context Summary
     - Working on {slice-name} slice
     - Current project state and key assumptions
     - Dependencies and prerequisites
     - What this slice delivers
     - Next planned slice
     ```
   - Each task must have:
     - Clearly defined scope (precise and narrow)
     - Actionable, unambiguous instructions for junior AI or human developer
     - Success criteria clearly defined (what done looks like)
   - Common Task Considerations:
	   - If this project contains package.json, ensure a project setup task is created and add the scripts contained in `snippets/npm-scripts.ai-support.json` to its scripts block. This also applies when creating package.json.
   - **Optional: Task Enhancement and Expansion** — If tasks are unusually complex or the implementing agent has demonstrated difficulty with similar work, enhance or subdivide tasks to improve the chances that junior AI workers can complete them independently. Skip when the task breakdown is already sufficiently detailed, which is the common case.
   - Outcome: _A detailed task list that can be executed in a single context session._

6. **Phase 6: Slice Execution (AI/Human Collaboration)**
   - Tasks are assigned to the Senior AI or human developers. They will delegate tasks to Junior AIs or junior human developers.
   - Work is committed on the slice branch. Phase 6 ends when every task is complete, and the code review (Phase 7, step 1) follows as part of the same named work. Merging does not.
   - An orchestrating pipeline may run Phases 6 and 7 as a single run, provided the pipeline engine (not the agent it dispatched) starts each review, decides from defined thresholds when review has passed, and performs the merge only after it has passed.
   - Outcome: _Working software increment for the slice, tested and committed on the slice branch._

7. **Phase 7: Slice Integration (review, revise, merge)**
   Every slice goes through this phase once its tasks are complete.
   1. **Review and revise.** The slice gets one or more rounds of code review, each followed by revisions. Reviews may be manual or automated (for example, squadron pipelines).
      - Each code-review round gets one commit on the slice branch: the review file, the response, and the fixes from that round. Do not commit fixes one finding at a time.
      - When a pipeline is running the slice, the pipeline starts each review and decides when review is done. Otherwise the agent that implemented the slice runs the review with the project's established review command and repeats rounds until the review passes.
      - When no pipeline is running, the Project Manager may instead authorize a review in the current Copilot session, including by the implementing agent. Record the actual reviewer, review method, scope, findings and limitations in the review artifact; do not describe an implementing agent's review as independent. Repeat review after fixes until it passes before integration.
   2. **Merge.** The merge and close-out are done when the Project Manager names them (the integration, a merge or a release) or a pipeline they started covers them. After the code review has passed, merge the slice branch into the target per the Git Rules. The merge may be done directly or as part of a release step (for example, a `/release` skill). Merging is never a Phase 6 task.
   3. **Close out.**
      - Verify that slice dependencies and interfaces work as expected.
      - Update project documentation and architecture understanding where applicable.
      - Check off the completed slice in the parent slice plan.
      - Ensure that any relevant completed files (task, slice) have status: complete.
   - Outcome: _Reviewed, merged functionality ready for the next development cycle._

##### DEVLOG
DEVLOG updates are a standing practice across all phases, not specific to any single phase. At the end of each work session — whether a slice is complete, partially complete, or work was interrupted — write a Session State Summary to `DEVLOG.md` in the project root. Use the Session State Summary prompt in `prompt.ai-project.system` for formatting guidance. DEVLOG entries should record what was accomplished and the current state; they do not determine what to work on next (that is the responsibility of workflow navigation or orchestration).

---

#### Project Scale and Entry Points

Projects use the same phases but differ in scope and entry point:

**Single-initiative project** (new, small-to-medium):
- Phase 0 (Concept) → Phase 1 (Initiative Plan: single initiative) → Phase 2 (Architecture: single HLD) → Phase 3 (Slice Planning) → execute slices

**Multi-initiative project** (new, large):
- Phase 0 (Concept) → Phase 1 (Initiative Plan: decompose into initiatives) → Phase 2 (Architecture per initiative) → Phase 3 (Slice Planning per initiative) → execute slices

**New initiative on existing project**:
- Phase 1 (Update initiative plan) → Phase 2 (Architecture: component doc) → Phase 3 (Slice Planning) → execute slices

**Fixes** (any work committed as `fix:`):
- Follow `rules/fixes.md`. A small fix is made and committed straight to the target branch, with no slice, task file or review. A fix that needs several steps becomes a task group in the project's standing fixes slice, committed at the group's `**Commit**:` markers, or once per group if it has none.
- **Creating the standing fixes slice** (once per project, the first time a fix needs tasks): use index 990 (reserved for standing slices; see `file-naming-conventions`), then add
  - `user/slices/990-slice.standing-fixes.md`: slice-design frontmatter with `status: in_progress` and `review: none`. Body: it is a permanent container for fixes and is never complete; unrelated fixes belong together; closed items may be reopened.
  - `user/tasks/990-tasks.standing-fixes.md`: tasks frontmatter, then one `## #{issue} {title}` checklist group per fix.
  - A line for it in the project's 900 slice plan, if there is one.

---

### Resource Structure
The following structure should be present in every project. Assume files are in markdown format (.md) unless otherwise specified. Tool documentation may also be present as .pdf.

```
{project-root}/
└── project-documents/
    ├── ai-project-guide/  # the guide, installed and updated by cf
    │   ├── project-guides/    # process & methodology (start here)
    │   ├── framework-guides/  # app-level platforms (Next.js, Astro …)
    │   ├── tool-guides/       # importable libs (SciChart, Three.js …)
    │   ├── api-guides/        # external data endpoints (USGS, ArcGIS …)
    │   ├── domain-guides/     # cross-cutting subject matter (hydrology …)
    │   ├── snippets/          # copyable code/config examples
    └── user/               # Your project-specific work (parent repo)
```

###### private subfolders
```markdown
* user/: information customized to our current project.
* user/analysis/: analysis documents and research findings.
* user/architecture/: architecture documents (project HLD, initiative architecture docs, slice plans).
* user/project-guides/: project-specific guide customizations.
* user/reviews/: code review findings, task lists, and resolutions.
* user/slices/: slice-specific low-level designs (nnn-slice.{slice-name}.md).
* user/tasks/: all task breakdown files (nnn-tasks.{slice-name}.md or legacy files).
```

> Each folder has its own `README.md` or `introduction.md` with deeper context.
> Images live in an `images/` folder next to the document that uses them, linked by relative path.

---

### Living Document Pattern

When creating concept, spec, or architecture documents, use the **living document pattern** where human and AI collaborate on a single evolving file rather than creating fragmented documents:

#### Document Structure
```markdown
---
# YAML frontmatter as appropriate
---

# Overview
[One-sentence description of what this document is]

## User-Provided Concept
[Human's initial concept, goals, requirements, design ideas]
[This section is SACRED - AI must preserve it during all edits]

## {AI-Enhanced Sections}
[AI adds structured content: Design, Specification, Technical Details, etc.]
```

#### How It Works
1. **Human creates file**: Add file with numbered prefix (e.g., `000-concept.{project}.md`, `120-arch.{component}.md`)
2. **Human provides concept**: Fill in User-Provided Concept section (can be simple or detailed)
3. **AI enhances**: AI reads user concept and adds structured technical sections
4. **Iterative refinement**: Both human and AI continue to evolve the document
5. **Concept preserved**: AI never overwrites or removes User-Provided Concept section

#### Benefits
- **Single source of truth**: No fragmentation across multiple files
- **User intent preserved**: Human's original vision always accessible
- **Collaborative evolution**: Document grows with the project
- **Clear ownership**: User Concept vs AI Technical sections are distinct

#### Applies To
- Concept documents (`000-concept.{project}.md`)
- Initiative plans (`001-initiative-plan.{project}.md`)
- Architecture documents (`nnn-arch.{component}.md`)
- Slice designs (`nnn-slice.{slice}.md`)

This replaces the older pattern where human creates one file and AI creates a separate elaboration file.

---

###### Project Guide Files
```markdown
These files, shared by all of our projects, are contained in {project-root}/project-documents/ai-project-guide/project-guides/.  Synonyms (syn, aka (for also known as)) are provided as some older documentation may still reference by these names.

* guide.ai-project.process (aka: AI Project Guide): this document.  Describes
  roles and project phases.  Always start here.
* guide.ai-project.000-concept (aka: AI Project Concept Guide): details on creating
  Phase 0 Concept documents.
* guide.ai-project.brownfield-adoption: adopting an existing codebase that has no
  planning artifacts; recovers the concept, architecture, and an existing-state slice plan.
* guide.ai-project.001-initiative-plan: guidance on creating the Phase 1 Initiative
  Plan, which decomposes a concept into named initiatives with index assignments.
* guide.ai-project.003-slice-planning: guidance on breaking architectural components
  into vertical slices.
* guide.ai-project.004-slice-design: detailed guidance on creating low-level designs
  for individual slices.
* guide.ai-project.005-task-breakdown: guidance on converting slice designs
  into granular task lists.  
* guide.ui-development.ai (aka: AI Development Guide - UI): specific guidance 
  pertaining to UI/UX tasks.
* prompt.ai-project.system (aka: AI Project Prompt Templates): parameterized 
  prompts to assist in creating and completing projects using the AI Project 
  Guide. Usable by humans or AIs.
* notes.ai-project.onboarding: onboarding notes primarily for human developers.
* rules/: modular code rules organized by platform/technology.  Copy to 
  IDE-specific directories (.cursor/rules/, etc) as needed.  

Additional Relevant in `project-documents/` Directory:
* directory-structure: defines our `project-documents` directory structure
* file-naming-conventions: describes our file-naming conventions
```

###### Tool Guide Files
```markdown
These files provide knowledge on use of 3rd party tools, both in general and in specific {tool} subdirectories.  All documents for {tool} will be in the `ai-project-guide/tool-guides/{tool}/` subdirectory.  Always start with tool's introduction, which should be located at `ai-project-guide/tool-guides/{tool}/introduction.md`.  If you cannot locate this, confirm usage of the tool and presence of its documentation with the Project Manager before starting work.

* introduction (aka: AI Tool Overview - {tool}): Overall guidance for 
  {tool}.  Always start here.
* setup: Information on installing and configuring {tool}.
* guide.{descriptions}: our specific guides and indices.  If `documentation` 
  subdirectory is present, these guides may be built from review of 
  documentation files.
* {tool}/documentation: documentation by tool authors, from web or download.  
  May be in alternate formats such as PDF.
* {tool}/notes: specific knowledge items and reference notes for {tool}.
  Often used to provide additional detail for complex {tool} tasks.
```

##### Task Files
```markdown
Task files are created in several places as the output of various prompts.  All such files should be created using checklist format.  For any such file, important sub-items and all success criteria should have checkboxes.  Do not include time estimates, though you may include relative effort levels (1-n not 15 min, 2 hours, etc).

The following provides an example of a well-created task file item:

### Task 3.4: Migrate BlogIndexCard
**Owner**: Junior AI
**Dependencies**: Task 3.3
**Objective**: Migrate complex BlogIndexCard that loads and displays multiple posts.

**Migration Steps**:
- [x] **Create ui-core component**:
- File: `packages/ui-core/src/components/cards/BlogIndexCard.tsx`
- Remove getAllContent dependency
- Add ContentProvider for multiple content loading
- Abstract content fetching logic

- [x] **Handle complex content loading**:
- Support for loading multiple posts
- Filtering and limiting functionality
- Sorting by date

- [x] **Framework integration**:
- Next.js adapter with server-side content loading
- Preserve async functionality for server components

**Success Criteria**:
- [x] Multiple post loading works
- [x] Filtering and limiting functional
- [x] Date sorting preserved
- [x] Server component compatibility maintained

**Files to Create**:
- `packages/ui-core/src/components/cards/BlogIndexCard.tsx`
- `packages/ui-adapters/nextjs/src/components/BlogIndexCardWithContent.tsx`
```
