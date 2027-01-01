---
chunk_kind: "child"
pattern_id: "D.5"
pattern_title: "Bias Audit and Ethical Assurance"
section_id: "D.5:6"
section_title: "Archetypal Grounding (Worked Slice)"
source_path: "FPF-Spec.md"
output_path: "by_section/D.5/D.5__009_archetypal-grounding-worked-slice.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "D.5 — Bias Audit and Ethical Assurance"
  - "D.5:6 — Archetypal Grounding (Worked Slice)"
line_start: 116641
line_end: 116676
dependencies:
  - "A.10"
  - "B.3"
  - "C.11.DUA"
  - "C.16"
  - "C.28"
  - "D.1"
  - "D.2"
  - "D.3"
  - "D.4"
  - "D.7"
  - "E.13"
  - "E.5.4"
keywords:
---

### D.5:6 - Archetypal Grounding (Worked Slice)

**Which applications are missing from the comparison?**

**Example of auditing a claim about a subgroup.** A model for screening job applications agreed with a reviewed reference decision on 90 of 100 applications. Each applicant in the comparison submitted one application, and ten of the applicants belong to the group under review. Apply [§2.1](https://fpf.tools/D.5:2.1). The ten discrepancies would fit among the ten applications in the group. They would also fit among the other ninety. Agreement in the group could range from zero to ten. A reliable subtotal of agreements for those ten applications, or a count from the corresponding decisions, can establish the observed group rate.

If an auditor signed a supplied total, establish what the auditor checked before treating the signature as evidence of an independent examination. Now allow repeat applications. Suppose exactly two refusals were mistaken. If each refusal calls for a separate review, we can order both without knowing whether the same person applied twice. If a wider inquiry begins exactly when at least two people were wrongly refused, we need that distinction to decide whether to open it (§2.1). An estimate for a wider population needs grounds for extending the comparison and an account of its uncertainty. A judgement about fair treatment also needs a criterion for what counts as fair in that use. People unable to submit an application are outside this calculation. A claim about access must account for them.

Return to one application per applicant. Suppose a separate register identifies twelve people in the group who were entitled to apply, ten of whom applied. All ten received decisions. The model disagrees with the reference on one of those ten. Two people could not submit because the office closed early. There is no screening decision to compare for either person. For the promise of access the office has already failed both of them.

Suppose instead that the other two also applied and received decisions, but reviewers have yet to examine them. The one discrepancy in the first ten leaves one to three possible discrepancies in all twelve. If the group triggers an inquiry at four discrepancies, the threshold cannot be reached. At two, the missing comparisons can make the difference. Did at least one of the last two decisions disagree? For that threshold a reliable yes or no suffices.

Now suppose the finding on the first ten might be corrected from one discrepancy to none. The auditor will learn whether the first finding stands. For the last two, any of the three counts can go with either finding. Only the report will tell the auditor about those two decisions. If the first finding stands, we must distinguish zero further discrepancies from either one or two. If it falls, we must distinguish two from either zero or one. One report on the last two cases, made before we know which verdict to calculate, must therefore distinguish all three counts. It need not name either applicant. Yet a count of two would tell anyone who knew the pair that both decisions differed from the reference. Who should receive the report?

**What if the two counts are linked?** Suppose instead that a separate check guarantees one or two discrepancies in all twelve once the first ten are settled. With no discrepancy in the first ten, the last two contribute one or two. With one in the first ten, they contribute zero or one. Suppose all four combinations are possible and only the final verdict is due. Ask whether exactly **one** of the last two decisions disagrees. If the answer is yes, add one to the confirmed count for the first ten. If the answer is no, the confirmed count tells us whether to add two or zero. The same reply serves for zero and two. We still need to distinguish one from two when the first ten add nothing and zero from one when they add one.

What if the board also needs a provisional decision using the original count of one? For the provisional decision alone, asking whether there was **at least one** more discrepancy would suffice. But if we ask whether there was **exactly one**, the answer “no” still allows zero or two more before we learn whether the original finding stands. Assume we have no other information about the last two decisions. The provisional totals would be one and three, on opposite sides of the threshold. For both decisions together the report must again distinguish all three counts.

**Who could learn the count from the two verdicts alone?** A colleague knows the rule for each decision and considers all four combinations of the two counts possible. The provisional verdict calls for an inquiry. That leaves one or two discrepancies in the last pair. The final verdict says no inquiry is due. On its own it would leave zero or one. Together the verdicts establish exactly one discrepancy in the pair. The colleague can also tell that the finding on the first ten was corrected. Before promising to keep either fact private, check what the colleague can see at both stages ([§2.1](https://fpf.tools/D.5:2.1), [D.7 §4.5](https://fpf.tools/D.7:4.5)).

**Can two groups each pass while their intersection fails?** In a second audit the four parts in [§2.1](https://fpf.tools/D.5:2.1) have ten decisions each. There are four errors in total and two in each of A and B. Both meet a ceiling of 10%. The four error counts are `x, 2 − x, 2 − x, x`. For the ten in both groups the rate could be zero, 10% or 20%. For that ceiling it suffices to ask whether both errors in A also occurred in B.

**Could a change of population matter even with known rates?** Two screening teams each check a different group. Among cases meeting the reference condition they flag 90% and 70% respectively. Among the rest they flag 10% and 30%. With half the cases in each group meeting the condition, both flag half. With a quarter in each, the rates are 30% and 40%. With three quarters, they are 70% and 60%. The difference is `0.4p − 0.2` if the conditional rates hold. If reviewers examined only the flagged cases, they could still count the flags. They could miss every case that met the condition and went unflagged. Look for the original intake list before flagging. An independent review including unflagged cases could reveal such omissions. To estimate rates, account for selection into that review and any cases the intake list itself misses (§2.1).

**Which replacement could the auditor support now?** In a separate comparison two disjoint groups have eight cases each, four approved in each. The auditor compares rules specified before the reference review. They use only information available at screening. Six in each group have been reviewed against a fixed binary reference. In each group a proposed rule corrects one mistaken approval and one mistaken refusal, leaving other decisions unchanged. Each approval rate stays at one half. Each group gains two correct decisions whatever the missing labels. Even if the old and new error counts separately admit the same value, the errors on the unreviewed cases cancel in the comparison.

Suppose all combinations of the four missing labels remain possible. A second proposal makes the same corrections but also reverses the two unreviewed decisions in the first group, one approval and one refusal. The approval rates still match. Both old decisions could be correct. The two new errors would then use up the entire gain for that group. The first proposal alone guarantees fewer errors for both groups on these records (§2.1).

Now a reliable audit gives just one more fact. Exactly one of the two old decisions on the unreviewed pair in the first group was wrong. Reversing both corrects one error and introduces one, whichever was wrong. The second proposal now also guarantees a gain of two correct decisions in each group. Knowing which case was wrong would add nothing to that verdict (§2.1).

Now suppose a deterministic replacement can see only the initial decision on each case. For cases initially approved, choose one answer. Do the same for cases initially refused. These two choices give four rules. Keep every decision, reverse every decision, approve everyone or refuse everyone. We cannot change one approval and leave another standing. Neither proposal above is then available. The audit established what the proposed changes would achieve on these cases. It took a separate check to establish whether anyone could make them.

**Example of checking what a decision covers.** Suppose the project board can authorize trials and allocate review time. It approved a parallel comparison with the model’s suggestions hidden from the screeners. It accepted a possible increase in the review team’s workload to investigate discrepancies. If the model’s output were used to reject applications, a classification error could now cost an applicant the chance to be considered. The auditor can cite the trial decision for the parallel comparison. For use in rejection decisions, the auditor reports the changed exposure and checks what authorization, if any, covers it.

The audit conclusion depends on how the model is used, who is affected and which claim the evidence supports. If the team claims counterfactual fairness, C.28 must expose the causal estimand, additional counterfactual-identifiability assumptions, and an estimate with its consistency result when that estimate is relied on. Missing conditions lower the C.28 support result before D.5 decides its audit use. If the audit exposes a conflict between company efficiency and applicant harm across declared scopes, D.3 describes that conflict and D.4 guides its decision use.

