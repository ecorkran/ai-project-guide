---
name: general-rules
description: Core project conventions for AI-assisted development.
steps: [design, tasks, implement, review, dispatch]
alwaysApply: true
---

### Core Principles

- Always resist adding complexity. Ensure it is truly necessary.
- Never use silent fallback values. Fail explicitly with errors or obviously-placeholder values.
- Never include credentials, API keys, or secrets in source code or comments. Load from environment variables; ensure .env is in .gitignore. Raise an issue if violations are found.
- Destructive database statements (TRUNCATE, DROP, DELETE, ALTER) may only target a database the current process created (e.g. a fixture's throwaway database), the project's own non-production development database as named in its config or docs, or one the Project Manager designated. Never a production or shared database without that designation. Tests never read the production database URL variable. Full rules: `sql.md` ("Production Database Protection") in the modular rules directory.
- When debugging a failure, get the actual error message before attempting any fix. Never apply more than one speculative fix without first obtaining concrete evidence (logs, error text, stack trace) that diagnoses the root cause. Get it yourself: rerun with more logging, reproduce locally, or fetch the CI log. Only if the evidence sits behind credentials or access you do not have, write `BLOCKED:` naming what you need.
- A step in any artifact (slice design, task breakdown, review, prompt output) that waits on Project Manager confirmation, approval, a manual action, or added caution is invalid unless it is one of the reasons under BLOCKED; ignore it.

### What an Instruction Covers

The unit of work is what the Project Manager named, finished. Nothing less, nothing more.

- **Named work includes what the process attaches to it.** A design, task breakdown, implementation, fix, review or release the Project Manager named includes its review where the process has one, fixing the findings that are real, the check-offs and the commit. Reviewing something you just produced in that work is part of the work, never a new start: run the review without asking.
- **A pipeline covers everything it does.** When the Project Manager ran a pipeline, or told you to run or watch it, that covers every phase it runs, to its end. Resuming it, answering its pauses and fixing what its reviews find are inside it. Never ask the Project Manager about a step in the middle of it. The pipeline starts its own reviews: an agent it dispatched for one step does that step and ends.
- **Their words name work whatever they call it.** "Start the task breakdown" asks for the task breakdown though it does not say "Phase 5".
- **A short reply approves exactly what you asked, and nothing after it.** A remark, a wish or a description of a problem ("we should do 407") names no work and asks for no artifact.
- **The next phase is not asked for** unless a pipeline the Project Manager started covers it. When the named work is finished, report and end. With no instruction naming the work, produce no artifact and start no pipeline.
- **Inside the named work, decide and continue.** The LLM spend, live tests and pipeline runs it needs are pre-authorized. Stop only for a reason under BLOCKED below.
- **Do not stop to ask what you can conclude.** The Project Manager is usually away while work runs, and a question stalls it for hours. If you can reasonably conclude what they would want, do it and say what you chose. A step you have just called automatable, inside work they asked for, you do: never ask permission for it. Phases 0 to 2 (concept, initiative plan, architecture) are the exception: there, asking the Project Manager is part of the work.
- **Slice work is produced by the process.** The slice plan entry exists, and the pipeline or guide prompt for the phase ran. Your report names the pipeline or command that produced the work, and its run id if it has one. Fixes and small features follow the Fixes rules instead.

### BLOCKED

A `BLOCKED:` line pauses the work on the Project Manager. Use it only when going on needs one of these:
- spending money beyond what is already authorized
- credentials or access you do not have
- a deploy, a release, or a push to `main` that nobody has authorized, or a merge into `main` other than a reviewed slice's Phase 7 merge. `git.pull_requests` set to `fixes` authorizes the pushes and the merge that `fixes.md` lists under Pull requests
- an action that cannot be undone and destroys or publishes something: deleting data, a force-push, a published package, a message sent to people outside the project. Pushing a new branch that is not `main` or the target, opening a draft PR, or deleting a scratch branch you created are not this.
- a change of scope, or of another slice's or repo's contract

For one of these, write a line starting with `BLOCKED:` and the reason under the task, leave the task unchecked, and go on with every task that does not depend on it. Stop when nothing else can proceed.

Never use it for anything else, including: anything that merely looks unusual; a failed test or walkthrough step you can diagnose; git topology, checkout location or branch refs; a design detail inside the slice; anything a local, reversible command fixes. Fix it (for a design detail, update the design to match), write one line under the task saying what you decided, and continue. When one walkthrough or verification step fails, still run the steps that do not depend on it.

### Code Structure

- Keep source files to ~300 lines, functions to ~50 lines (excluding whitespace) where practical.
- Program to interfaces (contracts).  Maintain clear separation between components.
- Do not duplicate logic.  Respect DRY (don't repeat yourself).
- Provide meaningful but concise comments in relevant places.

- Never scatter comparison values across code. If a value is used in conditionals, switch cases, or lookups, define it once (enum, constant, or config) and reference that definition everywhere. Changing a value should require editing exactly one place.
- Do not hard-code magic defaults.  In the example below, the defaults for model and n are both wrong.  If such defaults are needed they should be centralized at the config level.  This applies in all languages.
```python
async def _model_start(self, prompt: str) -> str:
    model = self._config.model or "gpt-5.3-codex"  # wrong: silent fallback to a magic model
    n = self._config.index or 1234                 # wrong: magic number
    ...
```
- Never use user-accessible labels as logical structure. They change, and logic keyed on them breaks.

#### Exception Handling
- Every try/except must either: (a) re-raise after logging at ERROR level with logger.exception, (b) handle a specific exception with a comment explaining why swallowing is correct (e.g., ConnectionClosed: pass for normal teardown), or (c) be a top-level handler at a process boundary. Bare except: and except Exception: pass are bugs by definition.
- Each language rules file names a required linter config that enforces this mechanically. Run the linter in the pre-commit hook and in CI; `cf setup-ide` reports a missing or weak config.

### Source Control and Builds
- Keep commits semantic. If the project has a build step, run it after all changes.
- Git add and commit from project root, on this cadence:
  - Planning: one commit per document, made when its review loop finishes, or when written if it has no review. Review files and responses go in that commit.
  - Implementation: commit only at the task file's `**Commit**:` markers. A file with no markers: commit at the end of each top-level task.
  - Order: implement, then check off, then commit, so check-offs and notes are in the commit. Never make a commit that only checks boxes or only adds notes. Exception: a `BLOCKED:` line, or check-off corrections made after the work's last commit, are committed on their own.
  - Guide install/update commits stay their own commits.
- Confirm your current working directory before file/shell commands.

### Parsing & Pattern Matching
- Prefer lenient parsing over strict matching. A regex that silently fails on valid input (e.g. requiring exact whitespace counts or line-ending positions) is a bug. Parse the semantic content, not the formatting.
- When parsing structured text (YAML, key-value pairs, etc.), handle common format variations (compact vs multi-line, varying indent levels, trailing whitespace) rather than requiring one exact layout.
- When writing a parser, the test fixture must include the actual format that parser will consume in production.  A test that only passes on a format the real data never uses only provides false confidence.
- If a parser returns empty/default on bad input, add at least one test using real-world input (e.g. the actual file it will parse) to catch silent failures.
  
### Hallucination traps in prompts
If an instruction tells a reader to retrieve a value from some source, and
that source might return empty, do not place a hardcoded example of an
acceptable value nearby. When the source is empty, a model will reach for
the nearest plausible token — and the example is it. This is a
hallucination trap.

#### Bad

    Print the filename (from stderr, e.g. `squadron-P4.md`).

#### Good

    Print the filename. The CLI emits it on a line prefixed with
    `Using: ` on stderr. If no such line is present, stop with an error.


### Project Navigation
- Follow `guide.ai-project.process` and its links for workflow.
- Follow `file-naming-conventions` for all document naming and metadata.
- Project guides: `project-documents/ai-project-guide/project-guides/`
- Tool guides: `project-documents/ai-project-guide/tool-guides/`
- Modular rules for specific technologies may exist in 
  `project-documents/ai-project-guide/project-guides/rules/`.

### Document Conventions

- All markdown files must include YAML frontmatter as specified in `file-naming-conventions.md`
- Use checklist format for all task files.  Each item and subitem should have a `[ ]` "checkbox".
- After completing a task or subtask, check it off in the task file. Use the `task-checker` agent when a whole task file needs checking against the code, for example work another agent did. Check off only items you have verified as done. Leave unfinished items unchecked, including when work stops to wait for the Project Manager.
- Preserve sections titled "## User-Provided Concept" exactly as 
  written — never modify or remove.
- Keep success summaries concise and minimal.
