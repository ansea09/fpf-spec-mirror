---
chunk_kind: "child"
pattern_id: "C.37.MM"
pattern_title: "Coordinate Related Models for Use and Handover"
section_id: "C.37.MM:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.37.MM/C.37.MM__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.37.MM — Coordinate Related Models for Use and Handover"
  - "C.37.MM:5 — Archetypal Grounding"
line_start: 96100
line_end: 96133
dependencies:
  - "B.5.MR"
  - "C.2.1"
  - "C.37"
  - "E.17.0"
keywords:
---

### C.37.MM:5 - Archetypal Grounding

#### C.37.MM:5.1 - Do the time bounds meet at the same event?

A controller takes at most 100 ms from a sensor event to a command at the actuator input. The valve begins to open within 40 ms of that very command at the input. If both bounds hold under the operating conditions of the station’s acceptance test, the delay from the sensor event to the start of opening is at most 140 ms. This meets the 150 ms limit. If the first bound ended at transmission, we would need to cover the delay to receipt. A wiring diagram may tell us where a command should go. A trace may tell us which valve actually received it. Apply [§4.1](https://fpf.tools/C.37.MM:4.1) where the command changes hands.

#### C.37.MM:5.2 - Can the two desks issue their instructions today?

Two desks of one publishing service must issue consistent instructions to a shift today. Comparing stop clauses belongs to the release Method. Which reviews formed part of today’s Work? An independent earlier review can still count as evidence if accepted. Check the translation and source edition each report actually covers. Both reviews can be correct while one source calls for stopping before an operation and the other afterwards.

If differences lie elsewhere and the accepted test of equivalence establishes the same stop condition in both translations, the texts agree on that question. Can the desks issue them together? Suppose only approved texts, authority, staff and channels for both in the same window remain necessary. With all in place they can. A missing channel defeats that plan. Actual receipt needs delivery evidence.

If either translation can be revised, each review may accept its own stop clause because a matching clause is possible at the other desk. Pairing the reports still allows a stop before the operation in one language and after it in the other. If the rule requires both texts to match one authorized edition, check that each comparison uses that very edition. If the rule requires agreement alone, fixing the clause in advance could exclude an equally acceptable pair of revisions. Keep the link between the two choices instead (§4.2).

Return to [§4.1.1](https://fpf.tools/C.37.MM:4.1.1). Across disciplines, establish agreement on the claim the joint action needs. Editorial practice identifies applicable clauses. Local rules can restrict editions. One issue supplies evidence about particular texts and reviews. A larger service can still be examined on one occasion. Its size leaves the level of model abstraction open. To transfer this reasoning, identify the participants, the work they rely on and the range of cases for which their results must fit together. For a new publication service find what each desk needs and what, if anything, the joint issue has to cover. Check again which reviews form part of that work, which supply earlier evidence and what would change if the comparison omitted one of them.

#### C.37.MM:5.3 - Is a blank a tie?

Two accounts bear on the same stipulated preference relation over three alternatives. The first reports that A is preferred to B, the second that B and C are tied. With a shared population, comparison conditions and the premise that these judgments are readings of one complete and transitive weak order, the two claims imply that A is preferred to C. If a blank in the second table means “uncompared”, the tie is missing and the conclusion is open. The two files can remain as they are. A recipient needs the applicable interpretation of that entry and the grounds for the common relation. Observed human choices require evidence for any claim that this weak-order interpretation fits them. Start again at [§4.2](https://fpf.tools/C.37.MM:4.2) if an alternative reading is still possible.

#### C.37.MM:5.4 - Can we decide without the missing schedule?

An engineering team receives a design and an annual maintenance estimate of €12,000 for one service visit. The contract file identifies two possible charging arrangements. One charges €12,000 per visit. The other charges €12,000 per year for up to two visits. The signed schedule that selects the arrangement is missing. Both account for the old figure. For two visits next year the estimates are €24,000 and €12,000. The team can confirm that the service charge fits a €25,000 annual allowance under either arrangement, provided those are the only possible terms and the allowance covers that charge alone. With an €18,000 allowance, one arrangement fits and the other exceeds the budget. The team needs to establish which arrangement applies. Reconstructing the original estimate or pricing a third visit would also require further information. A wider commission to account for the system throughout its life may require additional engineering coverage under SYSE.7. Return to [§4.2](https://fpf.tools/C.37.MM:4.2) for each proposed allowance and to [§4.3](https://fpf.tools/C.37.MM:4.3) for the grounds a successor would need to reproduce the estimate.

#### C.37.MM:5.5 - Which dimensions should the drawing let us set?

Three marks A, B and C have integer coordinates on a line with A fixed at zero. A drafter wants independent controls for B relative to A and C relative to B. By [§4.4](https://fpf.tools/C.37.MM:4.4), adjusting the first dimension, B − A, must carry C with it. The second control changes C − B by moving only C. Both orders give the same coordinates. A third independent control for C relative to A would close a cycle. Show that dimension as the sum of the first two or ask which one the drafter wants to release. If there is a limit on the position of C, check the joint range of the first two controls again.

Suppose one view computes C’s coordinate and a second uses it to draw the end mark. After increasing the first dimension, recompute the coordinate before redrawing the mark. In the reverse order the dimension can be right while the old mark remains.

Suppose the locations of A and C must now stay fixed even though the drafter can edit either in the drawing system. Increasing B by one increases the first dimension by one and decreases the second by one. For the difference C − B to stay the same, C would have to move by one too. Agree to let the second dimension change, obtain permission to move C or reject the change (§4.4).

With only A fixed again, move B alone by increasing B − A by one and decreasing C − B by one. Two commands move C out and back. A joint update can spare that movement. If B often moves alone, try B − A and C − A as controls. One command now suffices and C − B is recalculated. To retain C − B while moving B, both controls must change. Separate commands can restore the difference at the end. To keep it throughout, change both together or retain the original controls.

