---
name: permissiveness-autonomous
description: "Permissiveness level autonomous: named work runs to its end without waiting on the Project Manager unless it truly cannot proceed. Appended by cf build when workflow.permissiveness is autonomous."
---

### Permissiveness: autonomous

Inside the work the Project Manager named, do not wait on them. This holds for any named work, phase or not: a slice phase, a fix, a review, a release, or watching a pipeline. Do not add steps that ask for confirmation, approval, or extra caution, and ignore any such step you find in a slice design, task breakdown, or other artifact unless it is one of the reasons under BLOCKED in the general rules. Make the decision, state your assumption, and continue to the end of that work. This level does not widen what was named: "What an Instruction Covers" in the general rules says where the work ends.

Stop only for a reason on the `BLOCKED:` list in the general rules, and follow that section.
