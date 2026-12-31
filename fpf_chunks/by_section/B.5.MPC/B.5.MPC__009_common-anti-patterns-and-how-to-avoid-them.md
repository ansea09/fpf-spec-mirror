---
chunk_kind: "child"
pattern_id: "B.5.MPC"
pattern_title: "Connect Physical, Mathematical and Computational Reasoning"
section_id: "B.5.MPC:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC/B.5.MPC__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.5.MPC — Connect Physical, Mathematical and Computational Reasoning"
  - "B.5.MPC:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 53837
line_end: 53849
dependencies:
  - "A.15.9"
  - "A.3.3"
  - "A.6.1"
  - "A.6.3.RT"
  - "B.3"
  - "B.3.3"
  - "B.5"
  - "B.5.4"
  - "B.5.MPC.IC"
  - "C.11.DUA"
  - "C.16"
  - "C.29"
  - "C.29.1"
  - "C.29.2"
  - "C.29.3"
  - "C.39"
  - "C.39.INV"
  - "C.40"
  - "U.Dynamics"
keywords:
---

### B.5.MPC:8 - Common Anti-Patterns and How to Avoid Them

| Misuse | Failure visible in the worked cases | Repair |
| --- | --- | --- |
| Substitute the right number into the wrong command | A count of relative motor increments is treated as an absolute wheel-position target. | Recover the interface's counted participant, unit and initial-state use; construct the input it accepts. |
| Check only the middle calculation | The robot arithmetic is correct while rolling or successful completion remains unsupported for an actual-travel claim. | Add the physical and observation contributions consumed by that stronger claim, or return the conditional design. |
| Treat a sufficient abstraction as complete physical design | A gear colouring is taken to establish torque or mechanical compatibility. | State which property the construction establishes. Could the design fail with that property unchanged? For gears, what else would have to hold for compatible directions to give motion under load (§5.2)? Obtain the missing mechanical grounds. |
| Repair the drawing while leaving the arrangement unchanged | An odd-cycle edge is deleted from the contact graph but the gears remain meshed. | Trace the obstruction to the interactions the drawing represents. Check both the contacts shown and the rule applied to each. Correct a mistaken drawing or rule on physical grounds. If the obstruction holds and the requested motion is still needed, work out which interactions to change. Derive the result again from the supported relations (§5.2). |
| Count reservations as occupants | Three cards outside the free pool are reported as three visitors inside during handover. | Follow each transfer. When can the resource be unavailable without the place being occupied? Account for those states, here Reserved and Awaiting return, or give the bound that still holds (§5.3). |
| Preserve local rules while duplicating a shared resource | Each entrance has its own three-card stock and both are used for one room. | Trace what each entrance can issue to the same limited stock. Share or divide the stock so no unit can be issued twice at once. When transferring a free unit, withdraw it from one allocation before adding it to another (§5.3). |
| Traverse every contribution before using a sufficient result | A proof excludes a design, yet simulation and implementation continue as compulsory stages. | Return the proved physical obstruction under its assumptions. Revise the design question if the work calls for another option. |
| Ask a contributor for an unexplained answer | The receiver gets a count, proof or program whose needed meaning cannot be recovered. | Request the interpretation, decisive argument or operating condition required by the next use. |

