---
docType: slice-design
slice: slice-design-effort-metadata
project: ai-project-guide
parent: user/architecture/110-slices.schema-and-phases-update.md
dependencies: [yaml-schema-standardization]
interfaces: []
effort: 1
dateCreated: 20261221
dateUpdated: 20261221
status: complete
---

# Slice Design: Slice Design Effort Metadata

## Overview
Add a design-stage effort estimate to slice-design frontmatter and define how it is maintained when scope changes. This implements ecorkran/ai-project-guide#43 and provides a stable estimate for downstream consumers such as Squadron.

## Value
Design authors record an estimate for the design's current scope, distinct from the earlier slice-plan estimate. Downstream workflows can use the design-stage value without rewriting historical planning estimates.

## Technical Scope
Add `effort` to the canonical slice-design schema and template, and document how authors set and update it in guide 004. Do not change the `cf` validator, alter slice-plan estimates, or backfill existing designs unless their scope is revised.

## Dependencies
### Prerequisites
- Slice 110's canonical frontmatter schema.
- `cf validate frontmatter` already accepts `effort` on slice designs, as confirmed in ecorkran/ai-project-guide#43.

### Interfaces Required
- The slice-plan relative-effort scale (1-5).
- `cf validate design` for structural validation of the completed design.

## Architecture
### Component Structure
The contract is documented in three places: `file-naming-conventions.md` defines the frontmatter field, `templates/slice-design.md` carries it into new designs, and guide 004 defines authoring and revision behavior.

### Data Flow
A design author replaces the template's example with an integer estimate from 1 to 5. A later revision that materially changes planned work updates the design's value. The slice-plan estimate remains unchanged as the earlier planning-stage estimate.

### State Management
No state is added outside the existing Markdown documents. Existing designs are not bulk-edited; a scope-changing revision to an older design adds the field as part of that revision.

## Technical Decisions
### D1 - Required design-stage estimate
Status: decided
- Require an integer `effort` from 1 to 5 for new slice designs, using the existing slice-plan scale.
- The design author sets it to estimate the design's current scope; the template's numeric value is an example, not a default.
- Keep the slice-plan `Effort:` value unchanged because it represents an earlier estimate.

### D2 - Scope-change rule
Status: decided
- Update design `effort` only when a revision adds, removes, or materially changes planned work.
- Leave it unchanged for clarifications and wording edits that do not change scope.
- Do not backfill existing designs in bulk.

## Integration Points
### Provides to Other Slices
- A consistent design-stage `effort` field for projects and tools that read slice-design frontmatter.

### Consumes from Other Slices
- The 1-5 relative-effort scale established by slice planning.
- No runtime behavior or code from another slice is required.

## Success Criteria
### Functional Requirements
- The canonical slice-design schema and template include `effort`.
- Guide 004 explains the author's initial estimate and the scope-change update rule.
- The plan-stage `Effort:` value is explicitly preserved when design effort changes.

### Technical Requirements
- `effort` is documented as an integer from 1 to 5.
- The template marks its numeric value as an example to replace, not a default.
- Existing designs are not bulk-backfilled.

### Integration Requirements
- A downstream consumer can distinguish the design-stage estimate from the slice-plan estimate.
- `cf validate design` continues to accept the completed design without a validator change.

### Verification Walkthrough
1. Run `cf validate design project-documents/user/slices/114-slice.slice-design-effort-metadata.md`; expect `PASS`.
2. Inspect the canonical schema and template; confirm both include an integer example and explain that authors must replace it.
3. Follow the guide's revision rule: a scope-changing edit changes only the design's `effort`, while a wording-only edit leaves it unchanged.

## Implementation Notes
### Development Approach
Update the canonical schema, template, and guide 004 together. Run `cf validate design` for this design and `git diff --check`; review the wording against the slice-plan estimate convention.

### Special Considerations
Do not silently treat the template's example as a default. Preserve existing plan-stage estimates and avoid unrelated changes to historical designs.
