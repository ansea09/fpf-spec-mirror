---
chunk_kind: "child"
pattern_id: "D.5"
pattern_title: "Bias Audit and Ethical Assurance"
section_id: "D.5:2"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/D.5/D.5__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "D.5 — Bias Audit and Ethical Assurance"
  - "D.5:2 — Solution"
line_start: 117720
line_end: 117804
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

### D.5:2 - Solution

What is being audited, whose treatment or protection is at issue, and what must the answer support? Give the result warranted by the available basis, with the affected groups and limitations that change that use. A metric comparison can finish at its qualified measurement result; recognizing a value conflict returns to `D.3` or `D.4`.

For a claim about a group, state what the conclusion attributes to whom. An eligibility rule can establish who is entitled to a service under its stated conditions. If you count departures from a reference decision as errors, follow the reference back to the rule and the information used to make it. Could both decisions agree because both omit a claim that the terms protect? Apply those terms to such a case. Where they allow either decision, establish separately why a difference would count against the service. Keep the count of disagreements for the question it answers (§2.1). Whether the eligible recipients actually received the service depends on what happened. For a measured rate, identify the unit counted, the numerator and denominator, the period and which eligible units entered the evidence. An overall rate can meet its target while a subgroup misses it. Rates for two overlapping groups can each meet the target while their intersection falls short. Which combinations of circumstances must the claim cover? Check them under the same criterion (§2.1). When the group and its complement partition the same records, subtract the group’s counts from the totals to recover the counts outside it. For weighted totals the weights must carry over. If the estimates are refitted for each group, return to the records and the estimation method. Use the complement for another group only if it covers exactly those remaining records. If the evidence already establishes the required outcome for every member of the covered population, the same member-by-member finding holds within each subgroup. A verified violation can refute such an all-member claim without establishing how frequent the violation is. Use §2.1 when the number of discrepancies in a group or some of the outcomes are unknown. For a different population or period, establish which conditions of the rule or of the empirical comparison still apply.

An intended audit, fairness, or assurance conclusion must satisfy its evidence conditions. A missing basis leaves that conclusion unsupported. Select further investigation and the record it needs for that claim or decision, using §3.1.

A sound audit can establish grounds for retaining a decision, expose a need for revision or identify a risk still awaiting a decision (§5). Use `BiasAuditAssuranceFrame@Context` to organize an audit whose recipient needs to inspect the connection among claims, evidence, constraints, and residuals. The applicable content may already be present in the result being used:

```text
BiasAuditAssuranceFrame@Context:
  auditedEntityOfConcernRef
  intendedUseRef
  claimScopeRef?: U.ClaimScope
  qualificationWindowRef?
  affectedPopulationRefs?
  affectedSystemRefs?
  affectedHolonRefs?
  metricOrModelRefs?
  policyOrPublicationRefs?
  biasConcernRefs
  ethicalClaimRefs?
  fairnessClaimRef?
  impactClaimRef?
  causalFairnessUseRef?
  causalUseSupportResultRef?: CausalUseSupportResultRef
  evidenceRefs?
  assuranceClaimRefs?
  assuranceUseRef?
  mitigationOrConstraintRefs?
  acceptedResidualRefs?: remaining risks with the basis and scope of their acceptance (§5)
  admissibleUse
  inadmissibleOverread?
  strongerSourceReturnCondition?
```

The frame organizes the audit account. Include relied-on evidence and any stronger-source return needed by the conclusion.

#### D.5:2.1 - Who could be missing from the count?

**Start before selection.** Identify the affected parties, decisions or occasions the claim covers independently of who could apply, get a decision or report a loss. For a promise of service, start with the terms of eligibility and look for an independent source covering those entitled. Compare who could reach each step with who would leave a record there. If that source also needs an application, it too may miss those whose entitlement you need to check. Follow each party or case as far as the evidence allows and identify where their outcomes could first go unrecorded. Repeat for each proposed procedure. The same recorded total can describe different populations. For a claim about people, trace both their own dealings with the service and [what others did that affected them](https://fpf.tools/D.2:2). One event can affect several people. For each person, which of the events affecting them, alone or together, count as a loss? Before seeking identifying details, check whether [different matches between records and people](https://fpf.tools/SIE.5:4.1) would change the verdict. A complaint establishes that someone complained. To count losses, find out what connects a loss to its discovery and report. An established failure to provide access can itself count against a promise of access even when the later outcome is unknown.

**Who chose what to audit?** One case with adequate evidence can establish a violation, even if it came from a supplied list. To credit the auditor with detecting it, establish what the selection disclosed and what the auditor still had to notice. If the conclusion depends on which losses the selection could miss, trace how decisions, exceptions and refusals entered the records. Could the party under review also keep a loss out of view? What could expose such a loss independently of that selection? To judge the service’s ability to detect violations, include those that might never reach the auditor. Which other part of the service could catch them in time?

**How many of the known discrepancies could fall in this group?** Among `N` decisions counted once each, `d` disagree with the reference. We know that `n` decisions concern the group but not how many of those `n` disagree. Put as many discrepancies as possible outside the group. Only `N − n` fit there, so at least `max(0, d − (N − n))` must be inside. At most `min(d, n)` fit inside. For any integer `k` between those limits, place `k` discrepancies inside and `d − k` outside. Both fit. This proves attainability when those totals and binary outcomes are the only restrictions. Divide by `n` for the group rate only when `n > 0`.

**Do the subtotals settle the result for people in both groups?** Count the units in both groups, in A alone, in B alone and in neither. Let `a` and `b` count the discrepancies in A and B respectively, including the overlap. If `x` discrepancies lie in both, the four counts in that order must be

`x, a − x, b − x, d − a − b + x`.

Require each count to lie between zero and the number of units in its part. Intersect these bounds on the integer `x`. No common value means the records or assumptions conflict. Otherwise every remaining value works if there are no further restrictions. Place the required number in each part separately. The same argument works for any binary event counted on the same units. With more groups, divide the units by all the memberships that matter and keep the allocations satisfying all the totals together. [Try the two extremes with the same group rates](https://fpf.tools/D.5:6).

**What if some outcomes are missing?** The claim concerns a group of `M` units. Binary outcomes are recorded for `n` of them. If we know that `h` of those outcomes disagree with the reference, the full group can have from `h` to `h + (M − n)` discrepancies. Each additional discrepancy requires one missing outcome. With no other restrictions we can assign any number of the missing outcomes to disagree and the rest to agree. If `h` itself is known only through the totals above, take its lowest possible value for the lower limit and add `M − n` to its highest possible value for the upper limit. Both limits are attainable if the missing outcomes can vary freely with either allocation. Divide by `M` for a rate only when `M > 0`.

**Is there an outcome to count?** When someone never received a decision, a discrepancy between two actual decisions may be undefined. Ask about access or justify a hypothetical comparison separately. If membership or size is uncertain, vary it with the counts under the available evidence.

**Do we need another observation?** Check that at least one allocation fits all the evidence. Subtotals, overlapping groups or a common unknown outcome under two comparisons may rule out a placement. Keep shared facts together. To compare designs, derive the difference under each consistent account. Combining convenient endpoints from separate ranges can describe an impossible difference.

If every value in a valid bound gives the same verdict against the threshold, the exact count is unnecessary for that verdict. A wider bound crossing the threshold leaves work to do. Show two feasible allocations that give different verdicts, or narrow the bound. When two allocations lead to different verdicts, find a case or subtotal on which they differ. Try to establish that fact from a permitted source. To judge whether the observation would suffice, take each reply the source could give, including no reply by the deadline, and check the verdicts still possible then. A test that separates one pair can leave others unresolved.

**How much should the auditor ask for?** Suppose an inquiry is due at `T` discrepancies or more. We have found `c` so far. For that verdict it suffices to establish whether the unexamined cases add at least `T − c`. If the bounds already settle that question, this verdict alone calls for no further count. Obtain a separate count if the audit requires one. Otherwise, where the verdict is still open, look for a reviewer with access to those cases. Check that they can establish the answer, may disclose it and can deliver it in time. See [§6](https://fpf.tools/D.5:6) for how a decision about access changes what we count.

What if [an earlier finding could change](https://fpf.tools/SIE.13:4.7)? Suppose the number of discrepancies in the remaining cases stays fixed. We must obtain one report now, based only on that count. Choose a rule that gives the same reply whenever the count is the same. We will learn the revised `c` but have only that report to go on for the rest. List the possible counts for the remaining cases in increasing order. For each possible `c`, mark where the verdict changes along the list. Cut the list at all these marks. Within each part, every possible `c` gives a constant verdict across the counts. Reporting which part contains the count therefore suffices. If every remaining count can occur with every `c`, counts on opposite sides of any cut must give different reports. Otherwise, at the `c` that required the cut, we could receive the same report and need opposite decisions.

**Can we ask for less if the counts depend on one another?** Keep the other sources and what they can tell the auditor fixed while choosing the report. Keep only combinations of findings that can occur together. Could the auditor still need opposite verdicts even with the exact count and the accompanying evidence? If so, no report of the count alone can supply the missing distinction. Otherwise compare two possible counts for the remaining cases. Could the same evidence accompany either count, yet require different verdicts? If so, the report must distinguish them. Repeat for every pair. Divide the counts into groups with no such pair inside a group. Report which group contains the count. This suffices. Two different verdicts on the same evidence would require a pair we kept apart. Check every pair in a group. Even if either count could share a reply with a third, the two may need different replies from each other.

If several verdicts or findings are due, separate a pair whenever **any** of them requires different answers on otherwise identical evidence. Include any answer due before a correction. Use only the evidence available at each deadline. If a required finding depends on more than the count and the accompanying evidence, identify what else is needed.

To find the fewest possible replies that establish the required answers for a finite list of counts, put the first count in a group of its own. Put each successive count in any group it can join or start a new one. Try every such choice, then keep a grouping with the fewest groups. This covers every possible division because each group can start when we reach its first count. Several divisions can use equally few replies and reveal different facts. If the report must also protect information, compare all the divisions that establish those answers against those terms before choosing among them.

Could we ask again in time? Check [what the request itself would reveal](https://fpf.tools/D.7:4.3). Who could see both the earlier verdict and a later correction? [What could they learn from the two together](https://fpf.tools/D.7:4.5)? For each observer start with the possibilities their prior knowledge allows. After each visible step keep only those that could give the whole sequence so far. Has a protected fact become certain? Apply the agreed protection even if several answers remain possible. Could someone authorised to examine the cases [provide the verdict without disclosing the count](https://fpf.tools/D.7:4.4)? Check who can use that answer in time and what each observer could still infer from it ([§6](https://fpf.tools/D.5:6)). If duties conflict, [compare the ways of protecting those affected](https://fpf.tools/D.4:2.1.1).

**Could the order reverse in use?** If we know all the decisions in each group, we can count the positive ones without reference labels. To ask how the rate might change, split each group into cases with and without the reference condition. If the rule gives a positive decision at rates `u` and `v` respectively, and the condition holds for a fraction `p`, the positive decision rate is `p u + (1 − p) v`. Each term counts its part of the positives per unit of the whole group. To transfer the comparison, establish which conditional rates still apply and what shares are possible in use. A missing reference outcome can leave even the original split unknown. An empty part contributes zero now and supplies no rate for a later population.

If the prevalence `p` is the same for both groups in each comparison and the conditional rates are fixed, subtract the two expressions. The gap varies linearly with `p`. Check the ends of its allowed interval for the extreme gaps. Opposite signs at attainable ends mean the ordering can reverse. At an excluded endpoint the value is a limit. If the endpoint values or limits have opposite signs, find where the gap vanishes by equating the two rates. For a full interval take the midpoint between that share and each end. The two attainable shares give opposite orders. If only some shares are possible, check that an attainable one lies on each side. If the shares or rates can vary together in other ways, compare the groups under each jointly possible combination. Test a claim about the effect of changing a rule against the previous rule on that same population ([§6](https://fpf.tools/D.5:6)).

**Could one replacement improve both groups despite missing reference decisions?** Take two nonempty groups. Fix the cases and their memberships. Count each case once in each group it belongs to. Compare the current binary rule with each proposed binary rule on the same cases against a common binary reference. Use only rules that can act on the evidence available when the decision falls due. To devise candidates, look for an observable feature shared by mistaken decisions. Find the other decisions, including correct ones, that a proposed change based on that feature would also affect. For a finite comparison of deterministic rules, group cases that look alike on all the information the rule may use. Within each set of indistinguishable cases try one decision for all, even when they belong to different groups under audit. A deterministic rule has to give the same answer on the same information. To cover all the possibilities on these records, test every combination the design permits, including any restrictions connecting the choices. A pattern of corrected mistakes picked out by reading the later findings may be impossible to implement. Suppose the audit requires fewer errors in each group and no increase in the absolute difference between the groups’ positive decision rates. Check the latter directly from the decisions. It uses no reference labels.

For each group subtract newly introduced errors from corrected errors on the cases with known reference decisions. From this gain subtract one for each case with a missing reference decision in that group on which the two rules differ. Where the rules agree, their errors cancel. Where they differ, the replacement can lose at most one. And all these losses occur together if every missing reference decision agrees with the current rule. If this assignment is possible, the resulting lower bounds are exact for every candidate at once. Keep candidates passing the rate test with a positive lower bound in each group. To maximise the guaranteed reduction in error **rate** over a finite list, first check that the bounds are exact and that some candidate passes both tests. Divide each bound by its group size and take the smaller of the two rates of improvement. Both groups gain at least that much. No larger gain is guaranteed for both, since an allowed completion attains the smaller bound. Choose the surviving candidate with the largest such guarantee. [Which changes cost us the guarantee?](https://fpf.tools/D.5:6)

If that assignment is excluded, a positive bound still suffices but a failed test can miss an improvement. What if we know only the number `e` of errors the current rule made on the `n` cases in this group with missing reference decisions? Suppose the replacement reverses `m` of those decisions. At most `n − m` errors can be on cases left unchanged. At least `x = max(0, e − (n − m))` errors must therefore be among the reversals. Correcting `x` and spoiling the other `m − x` gives a lower bound of `2x − m` on the gain from these cases. Add this to the gain on reviewed cases (§6).

The bound is attained if we can place as many errors as possible among the unchanged cases and the rest among the reversals. With only that total to respect, this works for each candidate, possibly with different placements. Where other totals or overlapping groups restrict the placements, compare each candidate over the joint completions that remain possible. If the decision itself can change the outcome being judged, establish what outcomes the two rules would produce (§4). For a change of service, [what else must the recommendation protect?](https://fpf.tools/D.4:2.1.1)

