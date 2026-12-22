---
chunk_kind: "child"
pattern_id: "D.5"
pattern_title: "Bias Audit and Ethical Assurance"
section_id: "D.5:6"
section_title: "Archetypal Grounding (Worked Slice)"
source_path: "FPF-Spec.md"
output_path: "by_section/D.5/D.5__009_archetypal-grounding-worked-slice.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "D.5 — Bias Audit and Ethical Assurance"
  - "D.5:6 — Archetypal Grounding (Worked Slice)"
line_start: 102323
line_end: 102334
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
  - "E.13"
  - "E.5.4"
keywords:
---

### D.5:6 - Archetypal Grounding (Worked Slice)

**What can a total for an entire sample establish about one group within it?** Count each decision once as agreement or disagreement (§2). To find the largest possible number of disagreements in the group, put as many of the sample’s disagreements there as the group has room for. To find the smallest, put as many as possible outside the group and count those left over. These bounds are sharp if the known totals and group sizes are the only restrictions on placement. Check any further constraints before claiming either extreme can occur.

**Example of auditing a claim about a subgroup.** A model for screening job applications agreed with a reviewed reference decision on 90 of 100 applications. Each applicant in the comparison submitted one application, and ten of the applicants belong to the group under review. The ten discrepancies would fit among the ten applications in the group. They would also fit among the other ninety. Agreement in the group could range from zero to ten. A reliable subtotal of agreements for those ten applications, or a count from the corresponding decisions, can establish the observed group rate.

If an auditor signed a supplied total, establish what the auditor checked before treating the signature as evidence of an independent examination. If applicants can submit repeatedly, a rate per person also needs a rule for counting their decisions. An estimate for a wider population needs grounds for extending the comparison and an account of its uncertainty. A judgement about fair treatment also needs a criterion for what counts as fair in that use. People unable to submit an application are outside this calculation. A claim about access must account for them.

**Example of checking what a decision covers.** Suppose the project board can authorize trials and allocate review time. It approved a parallel comparison with the model’s suggestions hidden from the screeners. It accepted a possible increase in the review team’s workload to investigate discrepancies. If the model’s output were used to reject applications, a classification error could now cost an applicant the chance to be considered. The auditor can cite the trial decision for the parallel comparison. For use in rejection decisions, the auditor reports the changed exposure and checks what authorization, if any, covers it.

The audit conclusion depends on how the model is used, who is affected and which claim the evidence supports. If the team claims counterfactual fairness, C.28 must expose the causal estimand, additional counterfactual-identifiability assumptions, and an estimate with its consistency result when that estimate is relied on. Missing conditions lower the C.28 support result before D.5 decides its audit use. If the audit exposes a conflict between company efficiency and applicant harm across declared scopes, D.3 describes that conflict and D.4 guides its decision use.

