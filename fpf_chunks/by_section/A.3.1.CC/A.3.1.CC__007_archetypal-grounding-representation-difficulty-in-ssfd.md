---
chunk_kind: "child"
pattern_id: "A.3.1.CC"
pattern_title: "Check the Coherence of a Method Claim"
section_id: "A.3.1.CC:5"
section_title: "Archetypal Grounding - Representation Difficulty in SSFD"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.1.CC/A.3.1.CC__007_archetypal-grounding-representation-difficulty-in-ssfd.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.3.1.CC — Check the Coherence of a Method Claim"
  - "A.3.1.CC:5 — Archetypal Grounding - Representation Difficulty in SSFD"
line_start: 12575
line_end: 12626
dependencies:
  - "A.10"
  - "A.15.8.MS"
  - "A.3.1"
  - "A.3.2"
  - "C.37"
keywords:
---

### A.3.1.CC:5 - Archetypal Grounding - Representation Difficulty in SSFD

In the [industrial study in A.3.1.FT §11](https://fpf.tools/A.3.1.FT:11), practitioners in Project 32 found states and functions useful in analysing possible failures. They also had difficulty showing how a controller responds to a sensor. Both reports can stand. The question for correction is what the System State Flow Diagram (SSFD) was supposed to let them recover.

Take the [constructed timing question](https://fpf.tools/A.3.1.FT:5) separately. If the diagram must tell readers when the pulse is due, follow the same change from low to high under two interpretations. In the constructed trial in A.3.1.FT §5, the current reading calls for a pulse on that step and the preceding low reading does not. If the diagram admits both rules, it leaves the timing open. If readers need only know which signal level calls for a pulse, both rules can tell them that it is the high one. Suppose the source description gives the timing and only the diagram omits it. Restore the link in that view and try reading the two steps again (§4.4). If the diagram was offered only to identify possible failures, the same omission need not contradict its claim.

For Project 32, recover the claim and its intended use before locating any defect (§4.1, steps 3 and 6). Check the selection of the representation at C.37 where the use depends on it. If several uses are meant to work together, recover the complete C.37.MP profile. Which use and which connections depend on the disputed representation? The project report leaves that open.

Correct a defeated claim about what the representation reveals where that claim is made. Revisit the links that relied on it. A defect in the construction belongs at B.1.5.CM, one in the description at A.3.2.DE. If the claim cannot be traced, return `owner-not-recoverable`. If the sources are known but the cause remains open, seek the evidence that could locate it.

Project 11 records a different application and many reported results. It is neither the counterfactual for Project 32 nor proof that the same representation claim was coherent there. The 41-report set and its 95 reported benefit instances concern later evidence use; they do not erase the Project 32 difficulty or establish practical worth inside A.3.1.CC.

#### A.3.1.CC:5.1 - EC-417 Early Stop

The [full EC-417 application](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#fpfreference169---choose-the-method-development-result-needed-for-release-ec-417) supplies the receiving problem, alternatives, calculations and the distinct limits used below.

In the B2 proposal the team may integrate using provisional supplier evidence, while safety closure requires reconciliation with the signed edition. Suppose a summary diagram labels the provisional integration bundle “ready for safety closure.” An engineer can correct that label to “eligible as provisional input to integration under B2”. Safety closure still requires the signed comparison. Recheck the release views that used that label. This repairs a claim about the proposed method before its first trial.

#### A.3.1.CC:5.2 - Which account of the review omits an operation?

Apply §4.4 to the constructed [A.3.1.WT §5.4](https://fpf.tools/A.3.1.WT:5.4) trial of admitted `M-Unit-Review-1`. Construction result `CCR-UR-1` states that unit identification and normalization precede tolerance comparison. MethodDescription edition 4 says the same and exposes the unresolved-mismatch stop.

One current action is at issue: `Reviewer-17` must use the flow representation to guide pre-release unit review. The use relies on C.37 selection result `C37-UR-Flow-4`, whose claim about that action is now checked. The result identifies that Method and description edition, requires unit identification, normalization before tolerance comparison, the comparison branch, and the unresolved-mismatch stop, and uses governed representation result `REP-UR-Flow-4`.

The claim is that the representation exposes those operations in order for the named review action. A.2.4 classifies the intended preparation use; A.10 path `P-UR-Flow-4` carries the current-edition premise with `RelianceDisposition=pass` for the review window. Receiving task criterion `UR-PreRelease-Guide-4` permits use only while those claims remain exposed. The row omits unrelated support-edition detail, preserves Method, description, representation, and Work status, is `select` for that action, and returns a missing exposure to the direct representation governor and this use row.

A.15.8.MS supplies the current conversion table used in `W-Disc-1`.

The trial evidence records that `Reviewer-17` compared the readings in common units and stopped release. Inspection of `REP-UR-Flow-4`, however, shows identification followed directly by tolerance comparison. It omits normalization. The construction claim, description claim, support edition, and observed Work agree within this slice. The contradicted claim is the `C37-UR-Flow-4` exposure claim for its action. This one use needs no C.37.MP profile.

Return `CORR-C37-UR-1` to the owner of the flow representation and its use row. For the commissioned pre-release review, restore the normalization step before tolerance comparison and show where an unresolved mismatch stops release. Follow the permitted paths. Each tolerance comparison must come after normalization, and every unresolved mismatch must lead to a stop before release. If the owner retains the view for a smaller task, identify that task in the row. The original reviewer still needs a qualifying guide or an agreed change to the commission. Preserve `M-Unit-Review-1`, MethodDescription edition 4, `W-Disc-1`, its task result and the conversion-table support result. The trial establishes what this reviewer did with the help actually available.

| If the observed defect were instead... | Owner to reconsider | Result not to change automatically |
| --- | --- | --- |
| The problem called for normalization, but the admitted construction omitted it. | The B.1.5.CM account of what the whole must deliver or of how its parts deliver it, wherever the omission occurred. | A.3.2.DE and every affected direct C.37 use row or complete C.37.MP profile until their own action claims and dependent cross-use relations are checked against the changed construction. |
| MethodDescription edition 4 reversed the declared operation order while construction and Work supported the original order. | The affected A.3.2.DE description claim and edition. | Method identity and the Work occurrence. |
| The reviewer retrieved a superseded table with an incorrect conversion offset, while construction, description and representation were correct. | The affected A.15.8.MS edition, retrieval, or named-user task result. | B.1.5.CM construction and every unaffected direct C.37 use row or complete C.37.MP profile. |
| The sources are known but the evidence cannot distinguish these faults. | Return `missing-information` and name the comparison needed. | Keep the sources intact. Suspend conclusions that require the unresolved comparison. |
| The disputed assertion survives only as a quotation with no traceable source. | Return `owner-not-recoverable`. | Preserve maintained results until the source can be identified. |

#### A.3.1.CC:5.3 - Could the reviewer have compared the readings without converting them?

Consider a separate trial. A service receives a pair of readings, one in degrees Celsius and one in kelvins, and sends them to a reviewer. Only the service and the reviewer can convert the readings. Three reports concern one numerical comparison.

1. The reviewer compared two readings in a common unit.
2. The service delivered readings in different units.
3. The reviewer compared the readings exactly as delivered, including their units.

Reports 1 and 2 allow the reviewer to have converted a reading. Reports 1 and 3 allow the service to have converted it. Reports 2 and 3 allow a comparison of the original numbers without conversion. By §4.4.1, accepting all three would require the readings at comparison to have both matching and different units.

Each pair admits a common history, so removing any one report restores consistency. Which report needs correction? Recover the values and units at delivery and at comparison for that run. Suppose independent records show the same correctly converted pair in kelvins at both points. Report 2 is wrong. The service supplied the conversion before the reviewer received the readings. The numerical comparison may still be correct. This run leaves open whether the reviewer can spot a mismatch unaided. If that matters, look first for a record of the reviewer’s response to readings in different units, with the original labels and no hint. Observe another such attempt only if needed (A.3.1.WT:4.1.2).

