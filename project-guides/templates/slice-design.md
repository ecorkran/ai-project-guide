---
docType: slice-design
slice: {slice-name}
project: {project}
parent: {path to the slice plan this slice comes from}
dependencies: [list-of-prerequisite-slices]
interfaces: [list-of-slices-that-depend-on-this]
effort: 1
dateCreated: YYYYMMDD
dateUpdated: YYYYMMDD
status: not_started
---

<!--
TEMPLATE for Phase 4 slice designs. Canonical section schema for
`cf validate design`. Guidance: guide.ai-project.004-slice-design.

How to use:
- Copy this file to user/slices/nnn-slice.{slice-name}.md and substitute
  every {placeholder}. Do not copy frontmatter from a sibling design.
- Replace the example `effort` value with the design author's estimate,
  an integer from 1 to 5 on the slice-plan relative-effort scale.
- A heading followed by `<!-- required -->` must appear in the finished
  document, at the same level, with the same text.
- A heading followed by `<!-- optional: ... -->` may be omitted entirely
  when the stated condition applies. Omit; do not fill with boilerplate.
- Level-3 headings without a marker are guidance. Rename, replace, or drop
  them as the design needs.
- Delete these marker comments and the bullet prompts from the finished
  document.
-->

# Slice Design: {slice-name}
<!-- required -->

## Overview
<!-- required -->
Brief description of what this slice delivers and why it matters.

## Value
<!-- required -->
What does this slice deliver? This may be user-facing functionality, developer-facing improvements (testability, reduced complexity), or architectural enablement (unblocking subsequent slices). Describe how the target audience benefits.

## Technical Scope
<!-- required -->
What components, features, and functionality are included in this slice? What is explicitly excluded?

## Dependencies
<!-- required -->
### Prerequisites
- Foundation work or other slices that must be complete
- External services, APIs, or packages required

### Interfaces Required
- What this slice needs from other parts of the system
- Data contracts and API dependencies
- Shared components or utilities needed

## Architecture
<!-- required -->
### Component Structure
- Main components or modules in this slice
- How they interact with each other
- Where they fit in the overall system

### Data Flow
- How data moves through this slice
- Input sources and output destinations
- Data transformations and processing

### State Management
- What state this slice manages
- How state is persisted or shared
- State update patterns and flows

## Technical Decisions
<!-- required -->
Give each decision its own heading with a status line directly under it. Status is `decided` or `pending-pm`. A design with any `pending-pm` line anywhere in the document is not complete and cannot move to Phase 5; take pending decisions to the Project Manager before the phase ends, never to the implementer.

Use `pending-pm` only for a real choice that changes behavior, scope, stored data or another slice's contract. Write it as one plain question that says what changes with each answer. Each question gets its own heading with its own `Status:` line. Do not write catch-all sections such as "Open items" or "Open for the Project Manager": only `Status:` lines are checked, so anything listed there gets past the check. These are never `pending-pm`:
- A change to what the architecture or slice plan says: edit that document to match and commit it with the design. It needs no approval.
- A note with no question in it: delete it.
- A check that cannot run from this machine (another host, an account it is not signed in to): do not make it a precondition. Add one line saying the check happens when the work reaches that environment.

### D1 — {decision title}
Status: decided
- What was decided and why
- Alternatives considered and rejected

### Technology Choices
- Specific libraries, frameworks, or tools
- Rationale for technical choices
- Alternatives considered and rejected

### Patterns and Conventions
- Code organization patterns
- Naming conventions specific to this slice
- Error handling approaches

## Implementation Details
<!-- optional: omit only when no subsection below applies to this slice -->
### Migration Plan
For migration and refactoring slices.
- What is being moved, extracted, or restructured
- Source and destination locations
- Consumers that must be updated
- Data migration strategy (if state/storage is affected)
- Verification that behavior is preserved

### API Contracts
- Endpoints or tool interfaces this slice provides
- Request/response formats
- Authentication and authorization

### Database / Storage Schema
- Tables, collections, or storage structures this slice requires
- Relationships to existing data
- Migration considerations

### UI Specifications
- Component hierarchy and layout
- Interaction patterns and user flows
- Accessibility requirements
- Responsive design considerations

## Integration Points
<!-- required -->
### Provides to Other Slices
- What interfaces this slice exposes
- What functionality other slices can use
- Data or services this slice makes available

### Consumes from Other Slices
- What this slice expects from dependencies
- How failures or changes in dependencies are handled
- Fallback or degraded functionality approaches

## Success Criteria
<!-- required -->
### Functional Requirements
- Specific features or behaviors that must work
- Workflows that must be complete
- For migration slices: the system continues to work identically from a user perspective

### Technical Requirements
- Code quality standards
- Test coverage expectations
- Documentation requirements

### Integration Requirements
- What other slices can successfully integrate after this is complete
- System-wide functionality that works correctly
- End-to-end workflows that function

### Verification Walkthrough
<!-- required -->
This section bridges the gap between abstract success criteria and concrete proof of delivery. It should read like a short tutorial, not a test plan.

- What commands can be run? (with example invocations and expected output)
- What workflows become possible or testable end-to-end?
- The steps that confirm it works, each a command the implementing agent runs and checks (a step-by-step demo script).

If a command doesn't exist yet, say so. A step no agent can run is allowed only for one of the five `BLOCKED:` reasons in the general rules: name the reason next to the step.

### Test Cases
<!-- optional: omit when the slice has no edge case worth listing -->
One line per edge case of behavior this design decides: the case and the expected result. Each becomes a test in the task breakdown. Do not design edge cases in prose.

## Risk Assessment
<!-- optional: omit for low-risk slices with no genuine, non-trivial risks -->
### Technical Risks
- Complex implementations or unknown territory
- External dependencies that might cause issues

### Mitigation Strategies
- How to reduce or manage identified risks
- Fallback plans for high-risk elements

## Implementation Notes
<!-- required -->
### Development Approach
- Suggested implementation order within this slice
- Testing strategy for this slice

### Special Considerations
- Unusual requirements or constraints
- Performance-critical sections
- Security considerations specific to this slice
