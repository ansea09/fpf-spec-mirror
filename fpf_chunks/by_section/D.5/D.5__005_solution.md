---
chunk_kind: "child"
pattern_id: "D.5"
pattern_title: "Bias Audit and Ethical Assurance"
section_id: "D.5:2"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/D.5/D.5__005_solution.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "D.5 — Bias Audit and Ethical Assurance"
  - "D.5:2 — Solution"
line_start: 103683
line_end: 103735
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

### D.5:2 - Solution

Identify the object, the bias or fairness concern, and the use the answer must support. Give the result warranted by the available basis, with the affected groups and limitations that change that use. A metric comparison can finish at its qualified measurement result; recognizing a value conflict returns to `D.3` or `D.4`.

For a claim about a group, state what the conclusion attributes to whom. An eligibility rule can establish who is entitled to a service under its stated conditions. Whether the eligible recipients actually received the service depends on what happened. For a measured rate, identify the unit counted, the numerator and denominator, the period and which eligible units entered the evidence. An overall rate can meet its target while a subgroup misses it. Rates for two overlapping groups can each meet the target while their intersection falls short. When the group and its complement partition the same records, subtract the group’s counts from the totals to recover the counts outside it. For weighted totals the weights must carry over. If the estimates are refitted for each group, return to the records and the estimation method. Use the complement for another group only if it covers exactly those remaining records. If the evidence already establishes the required outcome for every member of the covered population, the same member-by-member finding holds within each subgroup. A verified violation can refute such an all-member claim without establishing how frequent the violation is. Use §2.1 when the number of discrepancies in a group or some of the outcomes are unknown. For a different population or period, establish which conditions of the rule or of the empirical comparison still apply.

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

**Start before selection.** Identify the people, decisions or occasions the claim covers independently of who could submit a request, get a decision or report a loss. Follow them to the outcome at issue. At which step could they disappear from the records? If the procedure changes, ask this again for each alternative. The same recorded total can describe different populations. A complaint establishes that someone complained. To count losses, find out what connects a loss to its discovery and report. An established failure to provide access can itself count against a promise of access even when the later outcome is unknown.

**How many of the known discrepancies could fall in this group?** Among `N` decisions counted once each, `d` disagree with the reference. We know that `n` decisions concern the group but not how many of those `n` disagree. Put as many discrepancies as possible outside the group. Only `N − n` fit there, so at least `max(0, d − (N − n))` must be inside. At most `min(d, n)` fit inside. For any integer `k` between those limits, place `k` discrepancies inside and `d − k` outside. Both fit. This proves attainability when those totals and binary outcomes are the only restrictions. Divide by `n` for the group rate only when `n > 0`.

**What if some outcomes are missing?** The claim concerns a group of `M` units. Binary outcomes are recorded for `n` of them. If we know that `h` of those outcomes disagree with the reference, the full group can have from `h` to `h + (M − n)` discrepancies. Each additional discrepancy requires one missing outcome. With no other restrictions we can assign any number of the missing outcomes to disagree and the rest to agree. If `h` itself is known only through the totals above, take its lowest possible value for the lower limit and add `M − n` to its highest possible value for the upper limit. Both limits are attainable if the missing outcomes can vary freely with either allocation. Divide by `M` for a rate only when `M > 0`.

**Is there an outcome to count?** When someone never received a decision, a discrepancy between two actual decisions may be undefined. Ask about access or justify a hypothetical comparison separately. If membership or size is uncertain, vary it with the counts under the available evidence.

**Do we need another observation?** Check that at least one allocation fits all the evidence. Subtotals, overlapping groups or a common unknown outcome under two comparisons may rule out a placement. Keep shared facts together. To compare designs, derive the difference under each consistent account. Combining convenient endpoints from separate ranges can describe an impossible difference.

If every value in a valid bound gives the same verdict against the threshold, the exact count is unnecessary for that verdict. A wider bound crossing the threshold leaves work to do. Show two feasible allocations that give different verdicts, or narrow the bound. In the first case, ask what observation would distinguish the allocations and whether it could settle the choice across the remaining cases. A reliable subtotal may suffice without identifying individuals. If obtaining it would itself expose someone to harm, [reconsider the means of protection](https://fpf.tools/D.4:2.1.1).

