---
docType: devlog
project: ai-project-guide
dateCreated: 20260121
dateUpdated: 20261224
---

# Development Log

Internal work log for ai-project-guide development. See `CHANGELOG.md` for release notes.

---

## 20261224

**Session**: First run of the fix pull request flow (v0.22.33)

### Completed
- context-forge#156 ran the `fixes` flow end to end. It showed two gaps, now covered in `fixes.md`: junk bodies from `sq pr create`, and merges refused by a branch ruleset.
- Phase 7: the slice plan wins over a contradicting review finding (requested by squadron).
- v0.22.34 (PR #56): the process guide states that `fixes` is the default in `cf` newer than 0.19.35. The approval, code owner and resolved-thread requirements on `main` are off. `sq review pr` refuses Markdown-only pull requests, so a separate agent reviewed this one.

### Pending
- `all` mode (#55) still waits on squadron.

---

## 20261223

**Session**: Fix pull requests (v0.22.32, #55)

### Completed
- Rules for `git.pull_requests: fixes`: work outside slices goes through a reviewed pull request that the agent merges. PM decision this session: the setting also authorizes pushing the target, `main` included, before branching and after committing the review file.
- #51 needed no change: f3a9001 already has the `pr-{number}` naming, and it matches squadron's code.

### Pending
- `all` mode waits on squadron, whose pipelines merge locally. The key itself is context-forge#155.

---

## 20261222

**Session**: PM hand-off rules (v0.22.31)

### Completed
- v0.22.31: agents pick release versions without asking. Applied the guide-side findings of squadron's PM-gates audit (audits/pm-gates-20261222). The BLOCKED list is closed, push and merge bans name the slice branch and the target, and the outlets that turned forbidden steps into PM chores are gone, along with the old stop-and-ask lines in Phases 3-7.
- PM decisions (hub records 156, 158): reviewed slices merge automatically, `main` included, and pushing `main` still waits. The branch-deletion rule is removed. Worktree-to-integration merges are not PM-only. Phases 0-2 still gate. This supersedes the 20261018 scope note ("concepts and above may still wait").

---

## 20261209

**Session**: Prompt-audit fixes (v0.22.30)

### Completed
- v0.22.30: fixes from a prompt audit run in squadron. Check-offs are done inline and `task-checker` is kept for checking a whole task file against the code, reversing v0.20.5. Removed the `task-analyzer` reference, the "cheap hacks" line and the Python 20-line function limit. `setup-ci` pushes only the release tag.

---

## 20261207

**Session**: What an instruction covers (v0.22.29)

### Completed
- v0.22.29: one rule in `rules/general.md` for what a Project Manager instruction covers, and every passage that contradicted it changed or pointed at it. Sessions were refusing to review their own work, and others were starting phases nobody named. Requested by amoeba on the PM's behalf; amoeba drops its own copy of the rule once this ships.

---

## 20261201

**Session**: Failed release tag cleanup (v0.22.28)

### Completed
- v0.22.28: release skill template deletes a failed, unpublished release's tag before tagging the next version, because amoeba's v0.2.15 tag sat on GitHub until the PM removed it by hand. Requested by amoeba on the PM's behalf.

---

## 20261130

**Session**: Narrow `pending-pm` in slice designs (v0.22.24)

### Completed
- v0.22.27: relayed Project Manager decisions on policy no longer go back to the Project Manager, because agents were asking for approval they already had.
- v0.22.26: `BLOCKED:` limited to a closed list of five reasons, because agents were pausing runs on anything unusual. Removed the "if in doubt, STOP" git step. Squadron and amoeba use the same list.
- v0.22.25: one heading and `Status:` line per pending question, no catch-all "open items" sections, because Context Forge's design gate reads only `Status:` lines.
- v0.22.24: slice-design template limits `pending-pm` to real choices, each written as one question, and says what to do instead with parent-document changes, notes and checks this machine cannot run. Requested by amoeba on the PM's behalf, after a design parked already-decided amendments and an unrunnable check as pending.

---

## 20261129

**Session**: Test Cases section in slice designs (v0.22.23)

### Completed
- v0.22.23: slice-design template gains an optional `### Test Cases` section, the slice-design guide tells the writer to list edge cases there instead of designing them in prose, and the task-breakdown guide maps each line to a test. Requested by squadron, whose review loops were growing designs to 500 lines.

---

## 20261124

**Session**: Task-breakdown writer checks (v0.22.22)

### Completed
- v0.22.22: task-breakdown guide and prompt tell the writer to check the plan against existing code (dependents, claims, leftover states, commit-marker tree health) and to state a rule for existing tests instead of a closed list. Requested by squadron from issue #402 (51 FAIL findings across nine stuck review loops). Also added `steps` to `agent-facing-surfaces.md` per the PM decision relayed by squadron.

---

## 20261121

**Session**: Task-breakdown guide rules (v0.22.20), rule `steps` release (v0.22.21)

### Completed
- v0.22.21: released b6cfc6f (made by the squadron session), which adds a `steps` frontmatter line to the four always-apply rule files so squadron 0.24.36 reviews receive `general.md`. It had been committed on main but never tagged or pushed.
- v0.22.20: `guide.ai-project.005-task-breakdown` "What to Avoid" gains two rules: fallbacks are plain text not checkboxes, and no task depends on a later step's outcome. Requested by the trading-data session from slice 174.

---

## 20261114

**Session**: Agent-facing surfaces rule (v0.22.19)

### Completed
- v0.22.19: new always-on `rules/agent-facing-surfaces.md` (MCP servers ship `instructions`; public sites ship `llms.txt`). Pointers in tool-guides/mcp/01-overview.md and the Astro and Next.js intro guides. Requested by cf for squadron initiative 480; closes #50.

---

## 20261106

**Session**: Devlog frontmatter and archive convention (v0.22.17, v0.22.18)

### Completed
- v0.22.18: devlog-format.md gains cf-confirmed archive details (target_bytes
  keeps the newest section, month-only and undated headings).
- v0.22.17: devlog-format.md requires frontmatter (`docType: devlog`,
  `project`, `dateCreated`, `dateUpdated`) on DEVLOG.md and archive files;
  both heading styles accepted; documents cf slice 936 size-triggered archives.
  Added `devlog` docType and schema to file-naming-conventions. Requested by
  cf (squadron's devlog step hard-fails without frontmatter, cf#141).

---

## 20261103

**Session**: Issue-filing threshold (v0.22.16)

### Completed
- v0.22.16: fixes rule files issues during slice work only for real breakage
  or high-severity, likely defects. Committed the Codex import output
  (AGENTS.md, .codex/agents, .agents/skills); setup-ci's release path set to
  `.agents/skills/release/SKILL.md` (the import had written `.Codex/...`).

---

## 20261101

**Session**: Marker-based commit cadence (v0.22.13)

### Completed
- v0.22.15: agent-communication rule no longer makes the PM re-approve
  already-decided peer requests (cf request, PM confirmed directly).
- v0.22.14: Phase 6 completion step 2 passes cf's no-commit option so check
  fixes reach the closing commit; requires cf 0.19.24 (published on npm).
- v0.22.13: commit cadence moved to `**Commit**:` markers (rules/general.md,
  005 Commit Strategy, P5 and Phase 6 prompts, Phase 7 per-round commit,
  fixes). Proposed by sq, approved by the PM. cf's task parser reads only
  checkboxes, so no heading or marker format dependency.
- Removed dangling references to the deleted task-expansion guide.

---

## 20261029

**Session**: P5 existing-task-file guard (v0.22.12)

### Completed
- v0.22.12: Task Breakdown (Phase 5) prompt now stops and reports when the
  task file already exists, instead of asking whether to regenerate or review.
  Failsafe for a re-dispatched `sq run p56` create step (cf #134); PM decision.

---

## 20261028

**Session**: Codebase reference in later phases (v0.22.11)

### Completed
- v0.22.11: added `fileComprehension` and `fileDocsMap` to the
  `architecture-phase-2`, `slice-planning-phase-3` and `slice-design-phase-4`
  context profiles, at cf's request (slice 274). The profile rows are the
  on-switch for cf's Codebase Reference section; no prompt text changed.

---

## 20261027

**Session**: Small features skip slice ceremony (v0.22.9)

### Completed
- v0.22.10: added `fileArch` to the `slice-design-phase-4` context profile.
  cf's live adoption run (slice 273) showed the Phase 4 context omitted the
  derived architecture. cf resolves whatever the profile lists, so no cf
  change was needed.
- v0.22.9: rewrote the "Feature, not fix" rule in `rules/fixes.md`. cf's
  agents read the old rule as "a tiny behavior change must become a slice",
  and full slice ceremony on small features is counterproductive. Only a
  vertical slice of functionality gets a slice; smaller features follow the
  small-fix path and commit as `feat:`. PM directed the change.

---

## 20261026

**Session**: Brownfield adoption for sq onboard (v0.22.8)

### Completed
- v0.22.8 (#47): the Brownfield Adoption prompt now matches cf slice 272.
  `sq onboard` fetches it with `cf prompt get` and cf appends Adoption
  Inputs. Removed Adoption Facts, the probe and path choice, the squadron
  steps, `cf build`, and concept drafting. Rule files come from
  `cf detect --json`. The cf release that requires this guide version also
  ships `cf detect`.

---

## 20261025

**Session**: Conventions reconciliation and docs map (v0.22.6)

### Completed
- cf 0.19.18 shipped initiative 260, including slice 263 (retroactive marker).
- Added the Conventions Reconciliation prompt that cf's `cf rules` commands
  fetch by key; `cf prompt get conventions-reconciliation` resolves it.
- Documented `050-docs-map.{project}.md` (generated by `cf docs map`).
- Brownfield adoption now runs `cf docs map`, links it from the derived
  architecture, and offers reconciliation when rule files exist.

- v0.22.7 (#123): cf 0.19.19 honors the `agents:` rule marker. Documented
  the marker in `readme.setup-ide`, added the Claude-only
  `rules/agent-communication.md`, and taught reconciliation to skip pairs a
  rule's audience never reaches. Released only after cf 0.19.19 reached npm,
  since older cf ignores the marker and would leak the rule into AGENTS.md.

---

## 20261021

**Session**: Retroactive marker (v0.22.3)

### Completed
- cf slice 263 specified the retroactive marker: a backticked `retroactive`
  token after the entry title. Wrote it into
  `guide.ai-project.brownfield-adoption`; the Brownfield Adoption prompt now
  points there and sets `provenance: derived` on the derived architecture.
  The spec is not yet implemented in cf.
- Checked the brownfield prompt against squadron's probe contract (squadron
  0.23.6); no change needed.
- #123 (Claude-only rule marker): PM agreed `agents: [claude]`, inline, with the
  Cursor unknown-key risk accepted. Guide work waits on cf honoring the marker.

---

**Session**: TypeScript skeleton and pnpm (v0.22.4)

### Completed
- setup-ci step 0 now has a TypeScript skeleton recipe (ESM, NodeNext, Vitest,
  the guide's ESLint config). Ran it in a scratch dir with npm and pnpm; found
  TypeScript 6 needs an explicit `rootDir` in `tsconfig.build.json`.
- PM almost always uses pnpm: the recipe asks npm or pnpm, the skill detects it
  from the lockfile, and the pnpm CI changes are spelled out in step 2.

---

**Session**: No push in Phase 6 (v0.22.5)

### Completed
- An agent had put a push in a task list before Phase 7. The guide already
  forbade a merge there but said nothing about push. Extended the same rule to
  push in the task-breakdown guide, the Phase 6 prompt, the Git rules, and this
  repo's CLAUDE.md.

---

## 20261020

**Session**: Brownfield adoption for cf 260 (v0.22.0)

### Completed
- cf initiative 260 needs guide-owned adoption content. Added the
  `brownfield-adoption` profile, the Brownfield Adoption prompt, and
  `guide.ai-project.brownfield-adoption`; the concept prompt now opens by
  asking what to build. Removed the stale `analyze-codebase` profile.
- The prompt reads cf's appended "Adoption Facts" section and squadron's probe
  (`surfaces.<s>.entry` / `graph_build`); it names no surfaces or commands.
  A missing section stops the run instead of falling back to CF-only.
- Open: retroactive-slice marker format (cf to specify), and how squadron's
  concept step is invoked (asked sq-cf).

---

**Session**: Concept step via probe field (v0.22.1)

### Completed
- sq-cf answered: `entry` does not write the concept; the probe carries
  `surfaces.<s>.concept`. The brownfield prompt now invokes that value and skips
  the step when a concept exists unless the PM confirms an overwrite.

---

**Session**: Probe null handling and cleanup (v0.22.2)

### Completed
- sq-brownfield reported `understand_plugin_installed` can be null and the old
  rule required the plugin even with a current graph. The squadron path now
  gates on `analysis_skill_installed` only; the plugin matters only when the
  graph must be built.
- Removed the `scripts/setup-ide` stub (cf 0.19.6+ no longer calls it).
- 091-legacy-task-migration was deleted in v0.13.0 but the process guide and
  project-guides readme still linked it. Links removed. The 090-099 example in
  file-naming-conventions still names it; left as an example.

### Open
- cf #123 (Claude-only rule marker): needs PM sign-off on the marker design.

---

## 20261019

**Session**: Permissiveness fragments for cf (v0.21.9)

### Completed
- cf slice 246 needs guide-owned wording for `workflow.permissiveness` (#46).
  Wrote `rules/permissiveness/{cautious,autonomous}.md`. `standard` stays the
  general.md baseline. Cautious explicitly overrides the no-invented-gates rule.

---

**Session**: Allow syncing from main (v0.21.8)

### Completed
- PM questioned why syncing the integration branch from `main` was PM-only. No
  good reason on record (v0.15.11 paired it with the upward merge by
  symmetry). Downward syncs and worktree refreshes are now allowed when clean,
  abort and ask on conflict. Upward merges stay PM-only.

---

## 20261018

**Session**: No invented PM gates, BLOCKED marker (v0.21.7)

### Completed
- squadron asked for a rule so unattended pipelines stop stalling on invented
  confirmation gates. Added to rules/general.md, scoped to slice designs and
  task breakdowns (PM decision: concepts and above may still wait on the PM).
  Squadron's vendored copy is wider; a permissiveness config in context-forge
  is expected to replace this.

---

## 20261017

**Session**: Frontmatter quoting fix (v0.21.6)

### Completed
- trading-engine found task-checker and setup-ci descriptions unparseable
  (unquoted colons). Quoted both, plus rules/fixes.md, where "Fixes #n" was
  read as a comment. Scanned all other agents, skills and rules: clean.
- Told trading-engine the rules files had no descriptions; wrong, corrected.

---

**Session**: setup-ci feedback from trading-engine (v0.21.5)

### Completed
- First real setup-ci run (trading-engine, relayed by cf): skeleton offer when
  there is no manifest, .gitignore offer, publish target always asked,
  installed interpreters offered for the version matrix.
- ruff baseline excludes markdown. cf handles the --write-lint case where
  [tool.ruff] lives in pyproject.toml.

---

**Session**: Standing-slice index range (v0.21.4)

### Completed
- Reserved 990-999 for standing slices at squadron's request; 900-989 stays
  sequential. Standing fixes moves to 990 in examples and the process guide.
- cf confirmed it never allocates slice indexes, so no cf change is needed.

---

## 20261017

**Session**: Front-load decisions (v0.21.3, #44)

### Completed
- Decision-status format agreed with PM via cf: `Status: decided|pending-pm`
  under each decision heading in slice designs. cf will parse it
  (context-forge#121); squadron side is squadron#223.
- Process guide front-load rule, slice-design template status lines, and the
  no-PM-gated-tasks rule in the task breakdown guide.

---

## 20261016

**Session**: CI baselines and setup-ci skill (v0.21.0)

### Completed
- `ci/python` and `ci/typescript` CI baselines, plus `skills/setup-ci`, which
  writes a project's `ci.yml` and offers to generate its own `/release` skill.
  Brief from cf, Python seed from squadron, reviewed by sq.
- Renamed from setup-ci-release to setup-ci to pair with setup-ide (PM).
- Squadron dry-ran it on a throwaway clone; 11 findings fixed in v0.21.1
  (probes for OPTIONAL blocks, cf init in the frontmatter block, versions
  from the project, release template slots). Release stays check-only.
- v0.21.2: setup-ci uses only the root DEVLOG.md (PM). Squadron's second
  devlog is its own retired stub, not from the guide install.

---

## 20261014

**Session**: branch target in prompts (v0.20.12)

### Completed
- cf 0.19.9 exposes `targetBranch` (context-forge #70). Phase 6 and 7 prompts
  show it inside `{{#if targetBranch}}`; older cf renders nothing. `rules/git.md`
  is untouched (rules files are not template-processed). Minimum cf is 0.19.9.
- #39 closed (fixed by the cf port). Guide #15 was already closed.

---

## 20261013

**Session**: guide is docs only (v0.20.11)

### Completed
- cf 0.19.6 ships `cf setup-ide` natively (cf slice 215) and `cf validate design`
  (cf slice 214). Removed `scripts/`, `tests/`, `ruff.toml` and `.githooks/`;
  docs, guides and the system prompt use the cf commands. Minimum cf is 0.19.6.
- Slices 121/122 retired in the slice plan so `cf next` skips them.
- Architecture 120 complete; #32 closed.

---

## 20261011 (5)

**Session**: setup-ide moves to cf; guide heads to docs only (v0.20.10)

### Completed
- Slice 120 merged. Slice 121 (Python rewrite) designed, reviewed, then
  cancelled: setup-ide moves into context-forge as a native port (cf slice
  215), and `validate-slice-design` becomes `cf validate design` (cf slice 214).
- Port findings from reading the bash saved as
  `user/analysis/120-analysis.setup-ide-port-findings.md` for cf.
- Removed `bootstrap.sh`, `template-stubs/` and the private-to-user migration
  scripts. No cf version uses them. README install path is cf only.
- Rule files point at `cf setup-ide`. #38/#40 closed (fixed in cf 215).

### Next
- When cf ships `cf validate design`: repoint the Phase 4 prompt, slice-design
  guide and template, then remove `scripts/validate-slice-design`.
- When cf stops calling `scripts/setup-ide`: remove it, `setup-ide-lint.sh`,
  `tests/setup_ide/` (moved to cf), and probably `ruff.toml`/`.githooks`.

---

## 20261011 (4)

**Session**: lightweight fix path, 900-999 cleanup (v0.20.9)

### Completed
- Slice 120 (setup-ide behavior tests) built on its branch: 76 tests, quirks
  filed as #37-#40. Not merged yet.
- New always-on `rules/fixes.md`: fixes skip slice ceremony. Small fixes
  commit to the target; multi-step fixes go in a standing fixes slice
  (`9nn-slice.standing-fixes.md`, `review: none`). Adapted from squadron's
  `bug-fixes.md` (squadron 5171a06c).
- 900-999 is one range; only slices claim an index. Analysis uses the
  initiative index or its own 900+ sequence.
- Removed Maintenance Task / Maintenance Routine prompts (unused).

### Notes
- cf has two dead mapping lines for the removed prompts
  (`ContextProfileParser.ts:103-104`); harmless.
- setup-ide's "alwaysApply rules (general, git)" note is stale; left for 121
  since slice 120's snapshot records it.

## 20261011 (3)

**Session**: guide tooling planning, docs move (v0.20.8)

### Completed
- Checklist rules: check off only verified items; leave unfinished items
  unchecked, including when work stops for the PM (squadron #189). The
  task-checker fallback itself already shipped in v0.20.5.
- Added initiative plan (100, 110, 120) and initiative 120 Guide Tooling:
  architecture and slice plan for the setup-ide Python rewrite (#32).
  Slices 120 (behavior tests), 121 (rewrite), 122 (release and cf check).
- Moved `user/` to `project-documents/user/` (export-ignored) so cf can find
  the planning docs. Fixed old frontmatter that cf check flagged.

### Notes
- Arch review for slice 120 skipped by PM; the cf check warning is expected.
- `cf prompt get` still fails here (looks for
  `project-documents/ai-project-guide/`); read prompts from `project-guides/`.

## 20261011 (2)

**Session**: setup-ide ownership fixes (v0.20.7)

### Completed
- #33: legacy marker migration keeps content after a hand-added
  `(context-forge:managed end)` line
- #34: no manifest + differing file now means skip with a warning, never
  back up and replace
- cf confirmed its setup-ide integration: `--root`/`--capabilities` shipped in
  cf 0.19.1; cf runs `bash <guide>/scripts/setup-ide`, trusts `--capabilities`
  output, and only text-searches the script for guides older than v0.20.1

### Key decisions
- #34: chose skip-and-warn over matching a table of every shipped version's
  checksums (95 tagged versions, a release-time generation step). Pre-manifest
  stock installs keep old rule files until removed once
- #32 (Python rewrite) becomes a slice. Constraints from cf: keep a bash
  `scripts/setup-ide` shim at that path that execs the Python, and keep the
  `--capabilities` output identical; otherwise cf needs a change

---

## 20261011

**Session**: Parked-item cleanup (v0.20.6)

### Completed
- #27: magic-defaults example in `general.md`/`CLAUDE.md` is valid Python
- #14: registered `revision_number` in `file-naming-conventions.md`;
  context-forge confirmed no reader rejects unknown keys and its one
  frontmatter writer keeps them (values are read as strings; display-only)
- Dropped tracked `.obsidian/` (unused since 2025) and `z-attachments/`;
  images now go in `images/` next to the document that uses them
- Added `.understand-anything/.understandignore` (skips `.obsidian/`,
  `DEVLOG.md`); untracked analyzer `intermediate/` scratch

### Key decisions
- Understand-anything graph stays tracked but out of tarballs; it is stale
  (built 2026-07-05) and costly to rebuild
- #18 (versioned package distribution) stays parked

---

## 20261010 (2)

**Session**: task-checker rule consistency (v0.20.5)

### Completed
- squadron#189 item 3: `prompt.ai-project.system.md` contradicted itself on
  task checkboxes; the rule is now one everywhere (delegate to `task-checker`,
  check off directly if unavailable, never leave completed tasks unchecked)
- Matters for squadron slice 942, which gates merges on checkbox state

---

## 20261010

**Session**: Phase 6/7 vs squadron pipelines, split task files (v0.20.4)

### Completed
- Asked squadron to check its pipelines against the Phase 6/7 rewrite; it
  merges as the last step of every implement pipeline, and its slice 933
  tasks-review check for merge steps does not exist yet
- Squadron fixing its side: slice 933 backstop (new tasks files only) and
  shell.md rule matching (full-path globs plus shebang sniff for extensionless
  scripts)
- Confirmed from squadron's engine code that review, pass/fail threshold and
  merge are all engine-side; the implementing agent is only the dispatch step
- process.md Phase 6 reworded: one pipeline run may span Phases 6 and 7 when
  the engine controls review and merge (b7c5484)
- P6 prompt uses `{task-files}` (context-forge 0.19.4+) so split task files
  are named correctly (context-forge#114, 377a775)

### Key decisions
- Squadron will not split merge out of its pipelines; review-then-merge inside
  one run is acceptable. The harm was an agent merging before review passes.

### Open
- Squadron caveats: resumed runs reload the pipeline definition (project-level
  YAML edits could affect a resume); slice 942 covers merge on incompletely
  revised work (#200)

---

## 20261006

**Session**: dry-run comm fix (v0.20.3)

### Completed
- #36: `report_dry_run_changes` runs with `LC_ALL=C` so `sort` and `comm`
  collate the same way; reported and verified on Linux by the mt-data session
  (9 warnings before, 0 after); not reproducible on macOS (BSD tools)

---

## 20261005 (3)

**Session**: shell script rules (v0.20.2)

### Completed
- `rules/shell.md` with globs for shell files and CI workflows; extensionless
  scripts are covered by the description, since globs cannot match them
- #32 filed: rewrite `setup-ide` in Python (1,750 lines of bash; 108
  shellcheck findings, 99 of them unquoted expansions)

### Key decisions
- No quoting cleanup of `setup-ide` ahead of the rewrite; fix only if the
  script has to change before then

---

## 20261005 (2)

**Session**: setup-ide/cf decoupling and versioning policy (v0.20.1)

### Completed
- #31: `setup-ide --root <dir>` (guide from the script's own location, output,
  manifest, cleanup and `rules.exclude` in `<dir>`), `--capabilities`, and
  `cf config get --value` with detection via `cf config get --help`
- Dry run no longer copies or lists `.claude/worktrees/`
- Release versioning rule in `rules/git.md`: patch by default, minor only for
  new user-facing features or significant AI capability, PM-confirmed; cf and
  squadron `/release` skills updated to match

### Key decisions
- Keep setup-ide in the guide (it must work without cf); cf stops duplicating
  its logic. cf runs the main checkout's script with `--root` per worktree,
  keeps its copy-and-prune code as a fallback for older guides for a release
  or two, then deletes it
- Feature list over version number for `--capabilities`, so cf needs no
  version-to-feature table

---

## 20261005

**Session**: merge timing, Phase 7, setup-ide safety, lint configs (v0.20.0)

### Completed
- #29: slice merge tied to Phase 7 after code review; git rules, task
  breakdown, Phase 6/7 prompts and process guide updated (from squadron)
- Phase 7 rewritten as review and revise, then merge (direct or via a release
  skill), then close-out; agents never start reviews or decide they are done
- setup-ide: `--dry-run`; refuses to overwrite files it does not own (backs
  up when there is no manifest); keeps edits to installed files
- #30: lint config check per detected language (Python, Dart/Flutter,
  TypeScript, C#), report by default, `--write-lint` to write; baselines in
  `project-guides/lint/`; new `rules/csharp.md` (from squadron)
- Removed unused `tester` agent; tracked `.context-forge.toml` (export-ignored)
- cf passes `--dry-run` through and refuses it for guides that lack support

### Key decisions
- Ruff with an existing `[tool.ruff]`: add a `ruff.toml` that extends
  `pyproject.toml` with `extend-select`; verified with ruff 0.16 that the
  project's settings stay in force and required rules override its `ignore`
- Lint check reads from the real project root and writes to the target root,
  so dry runs check the real project
- setup-ide stays in the guide for now (it must work without cf); next step is
  shrinking what cf duplicates, starting with writing into a given checkout

---

## 20261003

**Session**: attachment image compression (v0.19.4)

### Completed
- Compressed `ui-mockup-example.png` (2.3 MB → 200 KB) and
  `ui-mockup-incorrect-renderings.png` (1.2 MB → 125 KB) with sips resize,
  pngquant, oxipng; closes ai-project-guide#28 (requested by context-forge)

### Key decisions
- Compress upstream rather than rely on cf `guide.exclude`, which only
  helps projects that opt in

---

## 20261002

**Session**: tarball contents cleanup (v0.19.3)

### Completed
- Added `.context-forge/` to `.gitattributes` export-ignore; it is this
  repo's dogfood install manifest, not guide content
- Deleted two orphan `Pasted image` files from `z-attachments/`
- Sent ai-project-guide#25 manifest/prune details to context-forge for
  cf slice 930 (worktree pruning); requested `guide.exclude`, now cf slice 931

### Key decisions
- Tarball update in cf deletes and re-extracts the guide folder, so dev-only
  leftovers in consumer installs clear on the next version update; no
  cleanup tooling needed on the guide side
- Submodule installs still receive every tracked file; accepted, since
  tarball is the preferred strategy

---

## 20260926 (2)

**Session**: task-breakdown merge-step deadlock fix (v0.19.2)

### Completed
- Added a "What to Avoid" bullet to `guide.ai-project.005-task-breakdown.md`
  forbidding a merge step in any task's Success Criteria (#26)
- Filed #26 from a cross-session bug report (amoeba session, slice 103):
  a generated task file's last task included a merge-and-verify item that
  can never be checked off before the Phase 7 review that expects all
  Phase 6 tasks already complete

### Key decisions
- No template literally instructed the merge step — it looks like an
  agent improvising one late in a task breakdown by reaching for the
  git-rules merge guidance out of context. Fix is a guardrail in the
  task-breakdown guide's "What to Avoid" section, the existing mechanism
  for this kind of steer, rather than a change to the git rules or system
  prompt (Phase 7 already owns the merge correctly)

---

## 20260926

**Session**: flutter.md glob over-attachment fix (v0.19.1)

### Completed
- Narrowed `flutter.md`'s `paths:` to `android/**`, `ios/**` only, removing
  the overlap with `dart.md`'s `**/*.dart`, `**/pubspec.yaml`,
  `**/analysis_options.yaml` (#13)
- Updated `flutter.md`'s description to state it supplements `dart.md`
- Fixed the stale scope table entry for `flutter.md` in `readme.setup-ide.md`

### Key decisions (PM-approved)
- Went with the fully deterministic option: platform folders only exist in
  `flutter create` projects, so this has zero false positives on plain Dart.
  Tradeoff accepted: editing a `lib/` widget file alone, without touching
  `android/**`/`ios/**` in the same operation, no longer attaches Flutter
  rules — glob frontmatter can't check `pubspec.yaml` for a `flutter:` key,
  so there's no pattern that's both deterministic and fires on widget-only
  edits
- Did not commit this repo's own `.claude/` install refresh beyond
  `flutter.md` — running `setup-ide claude` also picked up unrelated drift
  in `CLAUDE.md`, `python.md`, `testing.md` that predates this fix and is
  out of scope here

---

## 20260925

**Session**: Install manifest pruning, status value discoverability (v0.19.0)

### Completed
- `setup-ide` writes `.context-forge/<target>.manifest` and prunes stale files
  on the next run (#25)
- Valid status values surfaced at the points where agents write status (#12)
- Split `setup_claude`/`setup_cursor` out of `run_target_setup` so every
  target goes through one manifest begin/finish

### Key decisions (PM-approved)
- Manifest is committed, so clones and worktrees share it
- Delete only when the checksum still matches what we wrote; edited files are
  kept with a warning. `cksum` is used because it is POSIX and identical on
  macOS and Linux
- Exclusions now prune, replacing 0.18.0's skip-only behavior
- Pre-manifest installs: a checksum table of every shipped version of the two
  dropped files (analyze skill, code-review-agent), from git history, rather
  than a warn-only list
- Composites are never in the manifest; they hold user content

### Open
- context-forge#103: cf's worktree propagation still only adds files. It
  needs to copy the manifest and prune worktrees with the same rule

---

**Session**: PR review file naming (v0.18.2)

### Completed
- `file-naming-conventions.md`: PR reviews use `pr-{number}-review.{reviewType}.md`,
  qualified with `.{owner}-{repository}` only in shared review directories

### Key decisions
- Qualify by directory, not always: project `user/reviews/` and squadron's
  per-repo default path already pin the repository, so the long form was noise
- Kept the non-numeric prefix so slice-index globs still can't match a PR review
- Old-form files are left alone rather than migrated

---

**Session**: Copilot skills as Agent Skills, analyze skill removal (v0.18.1)

### Completed
- Copilot target copies skills to `.agents/skills/` instead of emitting
  `.github/prompts/*.prompt.md`; re-runs remove our generated prompt files (#24)
- Removed the obsolete `analyze` skill, the only one the guide shipped
- Filed context-forge#102: cf's copilot worktree propagation needs
  `.agents/skills` added. Either side can land first

### Key decisions
- `.agents/skills/` over `.github/skills/`: both are read by Copilot, but the
  agents target already writes `.agents/skills/`, so one directory covers
  Copilot, Codex and Cursor
- Skill sources were already `<name>/SKILL.md`, so no translation was needed —
  the copilot target now calls the same `copy_skills` as the other targets
- Cleanup keys on the `context-forge:generated` stamp so hand-written prompt
  files survive. The directory is removed only when truly empty (`ls -A`), since
  a `.gitkeep` would otherwise make `rmdir` abort the run under `set -e`

### Known gap (deferred by PM)
- `setup-ide` never removes installed files the guide later drops. Squadron
  carried a v0.11.3 `code-review-agent.md` through to v0.18.0 this way. Fixing
  it needs a record of what was installed; not an issue yet

---

## 20260922

**Session**: Managed-section merge and rule exclusions (v0.18.0)

### Completed
- `setup-ide` merges generated content into `CLAUDE.md`, `AGENTS.md` and
  `.github/copilot-instructions.md` via `<!-- BEGIN:context-forge -->` /
  `<!-- END:context-forge -->` instead of overwriting whole files (#22)
- `rules.exclude` support: comma-separated basename globs, read from
  `CONTEXT_FORGE_RULES_EXCLUDE` then `cf config`, skip-only (#23)
- Filed #24: `.github/prompts/*.prompt.md` is deprecated upstream in favour of
  Agent Skills. No action taken; recorded so it is not rediscovered

### Key decisions
- HTML-comment markers over `[//]: # (...)`. The link-reference form relies on
  renderers discarding unused link reference definitions, which lightweight
  parsers get wrong — it renders as visible text. Next.js already ships the
  same BEGIN/END comment shape for its generated `AGENTS.md`, so this follows
  an existing convention rather than inventing one
- A file with no marker is preserved and the block appended, not overwritten.
  The old behavior destroyed a pre-existing hand-written `CLAUDE.md` on first
  adoption. cf's `.bak` was the only thing standing behind it, and only when
  cf was the entry point — `setup-ide` runs standalone too
- Legacy migration needs no content parsing: generated content always ran from
  the marker to end of file, so that span is known. A duplicate leading H1 is
  dropped only when it is line 1 and exactly matches what the block re-emits —
  absorbing more would risk deleting user content
- Unbalanced markers leave the file untouched and exit non-zero. Guessing at
  the boundary is worse than refusing
- Kept the env-var path alongside `cf config`. cf argued for config-only on the
  grounds that `setup-ide` already shells out to cf; it does not, and never
  has, so config-only would leave direct callers no way to set exclusions
- Always-on rules are unexcludable by construction rather than by
  documentation. Silently dropping `general.md` or `git.md` has no visible
  symptom until something downstream misbehaves

### Notes
- Sequenced behind context-forge#98 (marker recognition) and their
  `rules.exclude` key, both in cf 0.17.0. Held for the merge to main rather
  than the branch commit — the regression window is keyed to what consumers
  actually run
- The AGENTS.md scoped index was being appended after the compile. Left as-is
  it would have landed below `END` and accumulated a duplicate copy on every
  run. Caught by reading the call site, not the function
- Research corrected two widely-repeated claims: Aider does not read
  `AGENTS.md` at all, and Gemini CLI reads it only via opt-in config. Vendor
  docs contradict the aggregator posts
- Root `CLAUDE.md` (generated copy of these rules) not regenerated in this
  release

---

## 20260919

**Session**: Worktree handling and branch protection check in git rules (v0.17.9)

### Completed
- `rules/git.md`: added "Worktrees" subsection and explicit merge steps (#15)
- `rules/git.md`: added "Branch Protection" section — agents were reporting
  "no protection on the default branch" after checking only the classic
  endpoint; reproduced on this repo (classic returns 404, `rules/branches/main`
  returns three active ruleset rules)
- Filed #22 (begin/end managed markers + merge in `setup-ide`) and #23 (rules
  exclude list), counterparts to context-forge #94 and #95

### Key decisions
- Worktree target = the worktree's own branch, set per worktree via
  `git.integration_branch`. Replaced an earlier design (planning on the
  worktree branch, merges run from the target's tree via `git -C`) that needed
  cross-tree operations and a "land planning first" sequence
- No resolution logic in the guide. context-forge confirmed the key is
  personal-scope and stored per checkout directory, so registered worktrees
  already resolve their own value; surfacing the resolved target in built
  context stays with context-forge #70
- Branch protection check went into the always-on git rules rather than a
  customizable per-project rules file — it is a correctness fact for any
  GitHub/GHE repo, not an org preference
- Discussed but deferred: a project-owned rules directory (e.g. a `culture.md`
  compiled alongside `general.md`/`git.md`) and a config key for the git host.
  Nothing filed
- Root `CLAUDE.md` (generated copy of these rules) not regenerated in this
  release

**Session**: Keep guide-development files out of tarball installs (v0.17.10)

### Completed
- Added `.gitattributes` with `export-ignore` for `user/`, `.claude/`,
  `.idea/`, `.obsidian/`, `.understand-anything/`, `DEVLOG.md`, `CLAUDE.md`,
  and `.gitattributes` itself
- Verified with `git archive --worktree-attributes HEAD`: the archive contains
  only guide content, scripts, snippets, `z-attachments/`, and the top-level
  docs. Not yet verified against a real GitHub tag tarball

### Key decisions
- Chose `export-ignore` over moving the guide's own project files to another
  repo or branch: the files stay tracked and carried along here, and no
  tooling is involved
- Scope is the tarball (`manual`) strategy only, which is the one producing PR
  clutter and is expected to become the default. Submodule is acceptable as is
- `.claude/` at the repo root is generated output for this repo; `setup-ide`
  builds a consumer's `.claude/` from `project-guides/`, never from the root
  copy, so excluding it breaks nothing
- Left `z-attachments/` in the archive: guides reference it, and whether they
  link the actual images was not checked

## 20260918

**Session**: Remove self-referential submodule (v0.17.8)

### Completed
- Removed the gitlink at `project-documents/ai-project-guide` (pointing at
  this repo's own URL) and `.gitmodules`, both introduced by `4714fbd`
  ("docs: install ai-project-guide v0.15.6") — the result of running
  `cf guides install` inside a checkout of the guide itself
- Source: another Claude session (context-forge) filed #21 after the v0.17.5
  tarball confirmed both artifacts ship to every consumer install (tarball,
  submodule, clone)
- context-forge is adding a defensive extract filter on its own side in
  parallel; this fix is the upstream side so new installs stop carrying it

### Key decisions
- Tagged v0.17.8, not the v0.17.6 the issue suggested — v0.17.7 had already
  shipped (PR review filename convention) since the issue was filed
- Left `.idea/` and `.obsidian/` alone — flagged in the issue as separate,
  non-blocking hygiene, not part of this fix
- Left the emptied `project-documents/` directory in place untracked (git
  doesn't track empty dirs); no further action needed

## 20260916

**Session**: Pull-request review filename convention (v0.17.7)

### Completed
- Added "Pull-Request Reviews" subsection to `file-naming-conventions.md`'s
  Review Files section: `{host}-{owner}-{repository}-{number}-review.{reviewType}.md`,
  the `targetKind`/`rulesSource` optional frontmatter keys, and the `pr:`
  mapping that replaces `slice:` for PR reviews
- Source: another Claude session (sq-issues) flagged an uncommitted,
  orphaned edit to this same file sitting in the ai-project-guide submodule
  checkout inside the squadron-pr worktree (detached HEAD at e11dcd4, never
  committed anywhere) — the convention it documented was already shipped in
  squadron (`383-slice.pr-keyed-review-persistence`, commits `ae334e8b`,
  `b4129c53`). Rewrote it as a proper commit here instead of leaving it
  hand-edited in a consumer's submodule checkout

### Key decisions
- Placed the new subsection under "## Review Files" as a sibling to
  Slice-Lineage and Operational Reviews, not inside the `#### review`
  frontmatter schema block where the orphaned draft had put it — the schema
  block only gets a pointer to the new subsection plus a one-line summary
  of the new keys
- Ground rule going forward (per Erik, relayed via the peer session): the
  ai-project-guide submodule is only ever edited from this repo, never by
  hand inside a consumer repo's submodule checkout

## 20260915

**Session**: Docker/container tool guide (v0.17.6)

### Completed
- Added `tool-guides/docker/` per issue #20: `00-introduction.md` (vocabulary,
  pitfall quick-reference table), `01-image-and-build.md` (build-time vs
  runtime work, pinning by digest/checksum, generated-vs-hand-maintained
  config), `02-entrypoint-and-process-model.md` (multi-mode dispatch that
  rejects unknown modes, PID 1/exec/tini, loopback-vs-0.0.0.0 binds,
  gitignored env files under `set -e`, graceful stop windows),
  `03-compose-and-orchestration.md` (`depends_on` vs `condition:
  service_healthy`, writing meaningful healthchecks), `04-decision-guide.md`
  (porting an existing systemd unit's resource limits/restart policy/env
  into a container without silently reverting to defaults)

### Key decisions
- Followed the `tool-guides/electron/` numbered-file convention (introduction
  + topic guides + decision guide) exactly, per the issue's suggested shape
- Used `layer: tool-guide` / `docType: introduction|guide` frontmatter
  (electron's schema) rather than the numbered-index project-document
  frontmatter — this is tool-guide content, not initiative/slice work

## 20260914

**Session**: Mechanically enforceable slice-design template (v0.17.5); review-gate guidance (v0.17.4)

### Completed
- Extracted the Phase 4 slice-design template out of guide prose into `project-guides/templates/slice-design.md` with `<!-- required -->` / `<!-- optional: ... -->` heading markers; the template is the single source for both the agent-facing skeleton and the section schema
- Added `scripts/validate-slice-design` (bash 3.2): derives required headings from the template markers, checks level-2 sections plus the level-3 Verification Walkthrough, skips fenced code, prefix-matches headings carrying a `{placeholder}`; verified PASS on the template and on amoeba's `101-slice.store-foundation-and-node-model.md`, FAIL on a copy with two headings removed
- Rewired `guide.ai-project.004-slice-design.md`, the P4 system prompt, the process guide, `file-naming-conventions.md`, and both readmes to the template and validator
- v0.17.4 (earlier, same push): `review: none` in slice-design frontmatter documented as a PM-only review-exempt declaration; agents must not add it, run `cf check --set-review-none`, or copy it from a sibling design; "review required" from `cf next` means stop and report

### Key decisions
- Enforce at level 2 only, plus Verification Walkthrough. The conforming reference design renames or replaces most level-3 headings (custom decision titles, "Storage Schema", "API Contract"), so level-3 enforcement would fail good documents
- Markers live in the template rather than a sidecar manifest: one file to edit, grep-parseable in bash, one regex for Context Forge if it reads them natively
- Implementation Details and Risk Assessment are the only optional level-2 sections; everything else the guide's own review checklist already treats as mandatory
- Validator is a guide script (same pattern as `setup-ide`). Invoking it from `cf` is a context-forge change and was flagged, not assumed

### Open Issues
- Context Forge: `cf check` / `cf validate` do not read design bodies. Options flagged to the cf side: exec `scripts/validate-slice-design` (setup-ide precedent) or parse the template markers natively
- Issue #18 (package distribution) evaluated this session; recommendation is to re-scope to "npm as a fetch source" after context-forge slice 925. Not yet posted to the issue

---

## 20260713

**Session**: Replace `git.branch_root` with `git.integration_branch` (v0.15.11)

### Completed
- Replaced `git.branch_root` (pure name-prefix) with `git.integration_branch` in `project-guides/rules/git.md` — the new key changes fork/merge topology (work forks from and merges into the integration branch, not `main`) rather than just prefixing the branch name
- Removed the `{index}-planning.{name}` branch type entirely; planning work (Phases 0–5) now commits directly to the current integration target instead of a dedicated planning branch
- Fixed a bullet that leaked the old prefix-naming behavior into the new rule (branch names never carry the `{integration_branch}/` prefix — only fork/merge targets change) across `project-guides/rules/git.md`, root `CLAUDE.md`, and the submodule's own copies of both
- Synced root `CLAUDE.md` and the submodule's `project-documents/ai-project-guide/{git.md,CLAUDE.md}` to eliminate drift between the four copies

### Key decisions
- `integration_branch` is a full replacement for `branch_root`, not additive — only one config key exists going forward
- Agents must never merge to `main` when `integration_branch` is set; syncing the integration branch from `main`, or merging it into `main`, is PM-only and outside automation scope
- Submodule commits: since this repo is both the standalone project and (via its own submodule reference) the vendored copy consumed by other projects, fixes land as a commit in the submodule first, then a pointer-bump commit in the outer repo — kept as separate commits per PM preference
- A submodule checkout left in detached HEAD (from a prior fetch) was reattached to `main` (`git checkout -B main`) before committing, since `origin/main` was already an ancestor of the detached commit — avoids stranding commits unreachable from any branch

---

## 20260309

**Session**: Slice design and implementation prompt improvements

### Completed
- Added Verification Walkthrough section to Phase 4 guide and prompt — bridges gap between success criteria and concrete proof of delivery (v0.13.8)
- Updated Phase 5 prompt with test-with pattern (tests placed after corresponding implementation tasks)
- Updated Phase 6 prompt: commit at explicit checkpoints, three-attempt retry limit with PM escalation

---

## 20260306

**Session**: Prompt cleanup and obsolete reference removal

### Completed
- Removed obsolete `project-artifacts` monorepo pattern references (v0.13.2)
- Simplified Context Initialization prompt: removed redundant bullet lists, hardcoded HLD path, legacy path note; replaced with `{{#if fileArch}}` / `{{#if fileSlicePlan}}` template variables (v0.13.3)

---

## 20260228

**Session**: v0.13.0 — Process streamlining

### Completed
- Unified architecture → slice plan → slice → task as the single pipeline
- Consolidated project-level vs architecture-level planning (was redundant)
- Simplified Phase 1 (Concept) — spec absorbed into architecture phase
- Removed standalone feature concept, task expansion phase, legacy migration guide, onboarding notes
- Updated 005-task-breakdown to remove feature references, deleted 091-legacy-task-migration

### Key decisions
- "Feature Slices" kept as a slice *type* descriptor (different from removed standalone feature document category)
- Migration guide docType enum left as-is (historical)

---

## 20260228

**Session**: Guide standardization

### Completed
- Standardized all status enum values to underscore format (`not_started`, `in_progress`) across guides and system prompt
- Promoted `dateCreated`/`dateUpdated` from optional to required frontmatter
- Removed standalone feature concept (reduced complexity with no practical benefit)

---

## 20260225

**Session**: Modular rules support (#11)

### Completed
- Refactored `setup-ide claude` to support modular rules: `alwaysApply: true` rules embedded in CLAUDE.md, all others copied to `.claude/rules/`
- Added `paths` → `globs` conversion for Cursor in `setup-ide cursor`
- Stripped unsupported `name` field from frontmatter when copying to `.claude/rules/` and `.cursor/rules/`
- Marked `git.md` as `alwaysApply: true`
- Dropped Windsurf support from `setup-ide`
- Moved `review.md` and `ui-development.md` to `project-guides/skills/` (future skill support)

### Key decisions
- Rules files use `paths` (Claude-native format) as source of truth; Cursor conversion happens at copy time
- `name` field kept in source rules files but stripped on copy (not supported by Claude or Cursor)
- Only `general.md` and `git.md` are `alwaysApply: true`

---

## 20260121

**Session**: Codebase analysis and consistency standardization

### Completed
- Full codebase analysis after 2-month hiatus (see `user/analysis/940-analysis.initial-codebase.md`)
- Added YAML frontmatter to all 70+ markdown files (was ~55% coverage)
- Fixed malformed frontmatter in `tool-guides/shadcn/setup.md`
- Renamed `800-feature/tasks` → `105-slice/tasks` (800 range is reserved)
- Deleted empty files: `900-slice.maintenance.md`, `guide.object-creation.complex.md`, `api-guides/usgs/`
- Standardized all YAML dates to YYYYMMDD format
- Added frontmatter requirement and date format to `file-naming-conventions.md`
- Added `created` field to frontmatter schema
- Documented DEVLOG.md purpose and format

### Decisions
- Keep both agent directories (`.claude/agents/` and `project-guides/agents/`) - former is Claude Code specific
- Missing `guide.ai-project.005-xxx` is intentional - Phase 5 covered in `000-process`
- DEVLOG.md for internal session notes; CHANGELOG.md for external releases
- YYYYMMDD date format standardized across all YAML frontmatter

### Deferred
- Update `directory-structure.md` to remove date from title
- Review open GitHub issues (#1, #3, #4, #6)

---

## 20260121 (continued)

**Session**: Migration guides and file indexing standardization

### Completed
- Created `project-guides/migrations/` directory for version-specific migration docs
- Added `20260121-migration-guide.md` - consistency standards (YAML, dates, indexing)
- Moved `MIGRATION.md` → `project-guides/migrations/20251008-migration-private-to-user.md`
- Marked v0.10.0 migration as obsolete
- Root `MIGRATION.md` now serves as index to migrations folder
- Renamed task files to use proper indexing:
  - `inventory.index-migration.md` → `952-inventory.index-migration.md`
  - `report.index-migration.20250930.md` → `953-report.index-migration.md`
- Updated `950-tasks.maintenance.md` references

### Decisions
- Framework guide files (project-guides/*.md) do not require date fields - stable methodology docs
- Migration guides use YYYYMMDD prefix for chronological sorting
- All files in `user/tasks/` must use nnn- index prefix

---

## 20260121-20260215

**Session**: Expanded architecture support, Phase 3/4 updates, tool guides, version 0.11.0

### Completed
- Added Phase 2.5 (HLD Creation) to process guide and prompt library
- Added Phase 3.5 (Architectural Component Design) prompt
- Updated Phase 3 (Slice Planning) for dual-context support (project-level and architecture-level)
- Updated Phase 4 (Slice Design) to reflect current standards
- Standardized all YAML date fields to `dateCreated`/`dateUpdated` across all files
- Added standalone feature index range (750-799)
- Added Electron tool guides (00-05)
- Added MCP tool guide
- Updated project-guides readme with new phases, resources, and author schema
- Full compliance audit — all files verified against naming conventions
- Released v0.11.0

### Decisions
- YAML date fields use camelCase: `dateCreated`, `dateUpdated`
- Standalone features get dedicated 750-799 range (slices narrowed to 100-749)
- Architecture documents can serve as HLD for their scope (no separate project HLD needed)
- Tool guides may use 2-digit indices (will formalize in future update)
- Phase numbering uses decimals (2.5, 3.5) for now — re-indexing deferred

### Open Issues
- Formalize tool guide indexing conventions
- Review open GitHub issues (#1, #3, #4, #6)
- `setup-ide` script needs verification with current structure
