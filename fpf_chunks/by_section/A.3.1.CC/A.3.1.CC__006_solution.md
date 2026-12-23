---
chunk_kind: "child"
pattern_id: "A.3.1.CC"
pattern_title: "Check the Coherence of a Method Claim"
section_id: "A.3.1.CC:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.1.CC/A.3.1.CC__006_solution.md"
commit_sha: "2518c6d3d0081f00da7bdc01c1570fdb1a088792"
heading_path:
  - "A.3.1.CC — Check the Coherence of a Method Claim"
  - "A.3.1.CC:4 — Solution"
line_start: 11801
line_end: 11888
dependencies:
  - "A.10"
  - "A.15.8.MS"
  - "A.3.1"
  - "A.3.2"
  - "C.37"
keywords:
---

### A.3.1.CC:4 - Solution

This is a claim-to-basis comparison for Methods, descriptions, representations and support. Use A.10 for the relied-on evidence and each subject pattern for its positive claim. The local construction below identifies the consequential contradiction or missing basis and returns it to the maintained explanation that can be corrected.

Check one claim relied on for the named use against its declared basis, classify the result, and return any correction only to the maintained result that owns the defeated claim. Recheck the repaired claim while preserving every unaffected status and open question.

When the parts appear locally consistent but the required whole result still has no adequate explanation, use `B.1.5.EW:4.3–4.5` to work back from that result to the constituent contributions and their connections. That supplier covers actual work and proposals for future work; it can expose a required operation or connection whose account is missing. Bring the contribution, dependency and supporting basis into step 1 below. Then distinguish a missing construction, an omitted description and an unsupported claim before choosing a correction owner. Agreement among the available parts alone does not settle the whole-result question.

#### A.3.1.CC:4.1 - Pattern-Use Unfolding

Use steps 4–8 only for the claims and evidence that the named coherence question depends on. Use steps 10–11 only when the finding warrants a correction; agreement or an unresolved gap can be returned at step 12.

1. **Name the blocked use and possible contradiction.** Identify the reader or decision, the claim needed, its qualification window, and what would count as agreement, contradiction, missing information, or a stop. Do not begin with “verify the Method”.
2. **Preserve the subject and status branch.** Identify the admitted Method under `A.3.1`, or keep the proposed whole as a candidate account. Keep Work, WorkPlan, description, representation, support, evidence, publication, and structure claims at their current statuses.
3. **Recover the maintained claim and owner.** Record the claim text or predicate, owning result, edition or occurrence, source or construction basis, intended use, and currentness condition. If ownership cannot be recovered, return `owner-not-recoverable` before editing several carriers.
4. **Check construction claims at B.1.5.CM.** Test construction requirements, component decisions, operation declarations, and obtaining-relation claims separately. Cite the governing FPF predicate where needed rather than recreating its admission test. A failed construction claim returns to that B.1.5.CM result.
5. **Check MethodDescription claims at A.3.2.DE.** Test coverage, internal consistency, correspondence with admitted Method claims, navigation for the named use, stated evidence limits, omissions, stops, and any declared description-side conformance. Do not make section count or scheme passage a proxy for useful coverage.
6. **Check representation-use results at the right owner.** Start from the affected representation result and its direct governor. Recover a C.37 selection account when the claimed use relies on one or needs a cross-kind selection account. When the claim concerns a Method-specific organization of several uses, recover the [complete C.37.MP profile](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c37mp42---record-the-result), including its shared source and separate cross-use result. Test the affected claim group and any profile relation that depends on it. The direct FPF governor owns view, mathematical-lens, publication, and structure conformance; if a governed result fails, return that lower result and reopen only the affected use result and cross-use relations that depended on it.
7. **Check support results at A.15.8.MS.** Use A.15.8.MS's result distinctions to identify the support claim being checked and the result that owns it. Test that claim against the evidence and return any needed repair there; one defeated claim is not a verdict on the whole support configuration.
8. **Use trial evidence to check the maintained claim.** From A.3.1.WT, recover the actual Work occurrence, performer, enacted admitted Method, situation, capability and support conditions, direct relations, result, burden, observation source, and evidence reach. Ask which named claim the observation bears on. A success or failure does not by itself identify the owner. When several reports bear on the same operation, check them together (§4.1.1).
9. **Classify the finding.** Use `agreement-within-window`, `contradicted-claim`, `missing-information`, `failed-declared-conformance`, `stale-source-or-edition` or `owner-not-recoverable`. Name the claim. If the evidence still permits the claim and its opposite, identify the missing information. A conflict can defeat reliance on several reports together while leaving open which individual report needs correction.
10. **Select one correction owner.** Return the smallest correction to the result that makes the defeated claim. This can be a B.1.5.CM construction, an A.3.2.DE description, a direct C.37 use row, a complete C.37.MP Method representation profile, an A.15.8.MS result or the underlying representation result with its own governing pattern. If the trial report wrongly attributes an operation to a participant, correct the inference there (A.3.1.WT) and preserve the observations. Give independent findings from one observation their own correction owners.
11. **Repair and repeat the same check.** Preserve unaffected claims, statuses, evidence, and windows. Recheck the repaired claim against the same basis. If the use, subject, source, edition, or criteria changed, start a new coherence use instead of calling the old check passed.
12. **Return the bounded result.** State the verified claim, correction or gap, owner, affected downstream uses, preserved claims, material use limits, and reopen condition.

##### A.3.1.CC:4.1.1 - Could all the reports describe the same work?

Start with the operation you need to attribute. Trace its input from whoever prepared it to whoever used it. What had each participant already received, and what changed before the next participant took over? For a choice, trace the alternatives as well. A proposed option may have been the only one left by the time the performer saw it.

Try to reconstruct one occurrence that satisfies all the reports. Where two reports refer to the same input at the same point in the work, use one value for it in both. Distinguish what a participant was supposed to do from what the participant did. One reconstruction establishes compatibility. Before crediting a participant, try to account for the same evidence with someone else performing the operation, with two participants sharing it or with everyone skipping it. Which contributions does the evidence establish across the accounts that remain possible?

If the reports cannot all be true, locate the conflicting claims (B.5.QD.CF:4.2). What would have to change for the reports to agree? Check whether setting aside a disputed claim leaves another conflict. Seek the combinations of corrections that would settle all conflicts relevant to the conclusion. Compare the possible explanations at the first point where they disagree about what someone received or did. Seek independent evidence at that point or in a later consequence that still distinguishes the accounts. Restoring consistency by dropping a claim gives you a question to investigate. Until the evidence settles it, withhold the joint conclusion and preserve any conclusions with independent grounds.

#### A.3.1.CC:4.2 - Record the Result

| Result position | Required content |
| --- | --- |
| coherence use | Blocked decision, reader, relied-on claim, qualification window, agreement and stop conditions. |
| subject status | Admitted Method or candidate account, plus separately identified Work, WorkPlan, description, representation, support, and evidence results in scope. |
| maintained claim | Claim or predicate, owner, edition or occurrence, source or construction basis, intended use, and currentness. |
| comparison basis | Construction requirement, description claim, selected representation rule, support premise, trial evidence, or declared conformance criterion used. |
| finding | Agreement, contradiction, missing information, failed declared conformance, stale source or edition, or missing owner; include the evidence reach. |
| repair routing | One maintained result to reconsider, smallest correction, unaffected claims and statuses, and downstream uses that must be rechecked. |
| rerun | Same-check result after repair, or the changed use or basis that requires a new check. |
| return | Verified bounded claim, corrected claim, or named gap; material use limits and reopen condition. |

Use the existing claim and finding records or a concise account that preserves these distinctions; the positions do not require a separate form.

#### A.3.1.CC:4.3 - What Changes in Practice

Teams stop repairing the nearest document or declaring the whole Method inconsistent. They can identify the defeated claim, distinguish construction from description, representation, support, and evidence, and send one correction to its maintained owner.

The correction becomes cheaper to review and safer to reuse. Unaffected claims keep their status, and later fit and worth judgments receive a repaired input rather than a package-wide confidence label.

#### A.3.1.CC:4.4 - Minimal Constructed Coherence Replay

Continue the constructed A.3.1.WT trial of admitted `M-Unit-Review-1`. Construction result `CCR-UR-1` states that unit identification and normalization precede tolerance comparison. MethodDescription edition 4 says the same and exposes the unresolved-mismatch stop.

One current action is at issue: `Reviewer-17` must use the flow representation to guide pre-release unit review. The use relies on C.37 selection result `C37-UR-Flow-4`, whose claim about that action is now checked. The result identifies that Method and description edition, requires unit identification, normalization before tolerance comparison, the comparison branch, and the unresolved-mismatch stop, and uses governed representation result `REP-UR-Flow-4`.

Claim: that representation exposes those operations in order for the named review action. A.2.4 classifies the intended preparation use; A.10 path `P-UR-Flow-4` carries the current-edition premise with `RelianceDisposition=pass` for the review window. Receiving task criterion `UR-PreRelease-Guide-4` permits use only while those claims remain exposed. The row omits unrelated support-edition detail, preserves Method, description, representation, and Work status, is `select` for that action, and returns a missing exposure to the direct representation governor and this use row.

A.15.8.MS supplies the current conversion table used in `W-Disc-1`.

The trial evidence records that `Reviewer-17` compared the readings in common units and stopped release. Inspection of `REP-UR-Flow-4`, however, shows identification followed directly by tolerance comparison; the normalization operation is absent. The finding is not “the Method is incoherent”. The construction claim, description claim, support edition, and observed Work agree within this slice. The contradicted claim is the `C37-UR-Flow-4` exposure claim for its action; no C.37.MP profile exists or is needed for this one-use case.

Return `CORR-C37-UR-1` to the owner of the flow representation and its use row. For the commissioned pre-release review, restore the normalization step before tolerance comparison and show where an unresolved mismatch stops release. Recheck that a reviewer using this representation can recover both decisions. If the owner retains the view for a smaller task, identify that task in the row. The original reviewer still needs a qualifying guide or an agreed change to the commission. Preserve `M-Unit-Review-1`, MethodDescription edition 4, `W-Disc-1`, its task result and the conversion-table support result. The trial establishes what this reviewer did with the help actually available.

| If the observed defect were instead... | Owner to reconsider | Result not to change automatically |
| --- | --- | --- |
| The admitted construction omitted any normalization requirement while the named problem required one. | The affected B.1.5.CM construction or requirement result. | A.3.2.DE and every affected direct C.37 use row or complete C.37.MP profile until their own action claims and dependent cross-use relations are checked against the changed construction. |
| MethodDescription edition 4 reversed the declared operation order while construction and Work supported the original order. | The affected A.3.2.DE description claim and edition. | Method identity and the Work occurrence. |
| The retrieved conversion table used a stale scale while construction, description, and representation were correct. | The affected A.15.8.MS edition, retrieval, or named-user task result. | B.1.5.CM construction and every unaffected direct C.37 use row or complete C.37.MP profile. |
| The sources are known but the evidence cannot distinguish these faults. | Return `missing-information` and name the comparison needed. | Keep the sources intact. Suspend conclusions that require the unresolved comparison. |
| The disputed assertion survives only as a quotation with no traceable source. | Return `owner-not-recoverable`. | Preserve maintained results until the source can be identified. |

##### A.3.1.CC:4.4.1 - Example of a conflict that pairwise checks miss

Consider a separate trial. A service receives a pair of readings, one in degrees Celsius and one in kelvins, and sends them to a reviewer. Only the service and the reviewer can convert the readings. Three reports concern one numerical comparison.

1. The reviewer compared two readings in a common unit.
2. The service delivered readings in different units.
3. The reviewer compared the readings exactly as delivered, including their units.

Reports 1 and 2 allow the reviewer to have converted a reading. Reports 1 and 3 allow the service to have converted it. Reports 2 and 3 allow a comparison of the original numbers without conversion. All three together require the readings at comparison to have both matching and different units.

Which report needs correction? Recover the values and units at delivery and at comparison for that run. Suppose independent records show the same correctly converted pair in kelvins at both points. Report 2 is wrong. The service supplied the conversion before the reviewer received the readings. The numerical comparison may still be correct. To find out whether the reviewer would notice the need to convert, arrange another trial in which the reviewer receives the original labelled readings without being told to check for a mismatch (A.3.1.WT:4.1.2).

