---
chunk_kind: "child"
pattern_id: "A.19.CPM"
pattern_title: "Compare Admitted Profiles under a Declared Comparator"
section_id: "A.19.CPM:5"
section_title: "Archetypal Grounding — informative"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.CPM/A.19.CPM__007_archetypal-grounding-informative.md"
commit_sha: "4d7650afcd350a22dce87d42393b9429ebf96001"
heading_path:
  - "A.19.CPM — Compare Admitted Profiles under a Declared Comparator"
  - "A.19.CPM:5 — Archetypal Grounding — informative"
line_start: 42266
line_end: 42298
dependencies:
keywords:
  - "ComparatorSet"
  - "ComparatorSpecRef"
  - "comparator"
  - "comparison"
  - "partial order"
  - "set-valued comparison outcome"
  - "tri-state admissibility (pass\\"
---

### A.19.CPM:5 - Archetypal Grounding — informative

#### A.19.CPM:5.1 - Tell

**What can the team conclude about two options?** Identify the characteristics that could decide the comparison, how they were measured and which rule relates the two profiles. Then check whether the evidence supports that comparison. For example, under Pareto dominance one option dominates another if it is at least as good on every characteristic under comparison and better on at least one. If each option has a confirmed advantage on a different characteristic, neither dominates. Missing data alone cannot establish incomparability. Check what the declared rule permits you to infer from the comparisons you have.

* For a comparison the evidence supports, apply the comparator specified in `ComparatorSpecSlot` to the two admitted profiles. Keep the grounds for comparability and the evidence policy with the application.
* Where evidence is missing, find out whether the policy permits a narrower comparison that the available evidence supports. If so, record the limited use (`degrade`) and return only the relations justified for it. Where no permitted comparison can be made, return `abstain` from `CompareEligibility`. There is then no `Compare` result for the pair.

The `Compare` result is a set of relation tokens. It can express a tie, an ordering, incomparability or the partial result allowed by the rule under uncertainty. Preserve its connection to the application so another team can repeat the comparison. To decide which options to retain, use the selection rule. To act on that choice, establish the applicable authority.

#### A.19.CPM:5.2 - Show (U.System) — comparing two supplier options without faking a total order

**Example of distinguishing incomparability from missing grounds for comparison.** A program manager compares Supplier‑A vs Supplier‑B for a safety‑critical component. The team tracks a profile of measures (cost, lead time, defect rate, assurance, sustainability), but not all measures are comparable across regions (different reporting regimes, different units).

* The project has a declared `CN‑Spec` (admission and comparability declarations) and a declared `CG‑Spec` that lists admissible comparators in `ComparatorSet` and evidence rules in `MinimalEvidence`.
* The comparator is `ParetoDominanceComparatorSpecRef@edition`, declared in `CG-Spec.ComparatorSet`.
* The application binds the two supplier profiles; the claim scope `supplier options for the named component and procurement decision`; its selected regulatory and reporting `U.ContextSlice` members under A.2.6; `ComparisonPredicate = none` because Pareto dominance is supplied by the comparator; the stated procurement reference plane; and the explicit comparison interval.
* Check `CompareEligibility` before relying on `Compare`. A change to the component, scope member, comparator, plane or interval calls for a new comparison.

  * Suppose the comparable figures show that A costs less and B has a lower defect rate. Both advantages count under the Pareto comparator. The team lacks assurance evidence.
  * For a preliminary comparison, suppose the evidence policy admits the cost and defect figures for that limited use. `CompareEligibility` returns `degrade`. A cannot dominate B because B has the lower defect rate. B cannot dominate A because A costs less. `ComparisonResultSlot` can record incomparability on these grounds. For a comparison that needs the missing evidence and permits no narrower use, the answer from `CompareEligibility` is `abstain`.
* Consider a shortlist for further investigation. Suppose the selection policy accepts the restricted comparison for that purpose, excludes neither supplier and retains all nondominated candidates. With the pair covered and the other checks satisfied, `Select` retains both suppliers. If `CompareEligibility` returns `abstain` for this required pair, `SelectEligibility` also returns `abstain`. There is then no shortlist from this selection. The buyer still needs a purchasing decision under the rules for placing an order.

#### A.19.CPM:5.3 - Show (U.Episteme) — uncertainty‑aware comparison with set‑valued outcomes

**Example of choosing which claim about performance to compare.** A research lead compares two proposed methods for a system component. Both methods have performance estimates with uncertainty bounds (e.g., distributions or prediction intervals). What aspect of performance should decide the comparison? To compare mean latency on a common workload, look for grounds that bound the difference between the two means. A prediction interval for one future run answers a different question. If the claim is that A takes less time than B for every allowed pair, an upper bound for A below a lower bound for B suffices. Overlapping bounds alone leave that ordering open. Select the uncertainty quantification method, such as a conformal prediction method for a suitable prediction task, for the quantity actually needed.

* `USCM` produces score profiles that are interval‑valued (or otherwise uncertainty‑annotated) rather than point estimates.
* The chosen comparator is uncertainty‑aware and declared as a `ComparatorSpec` (edition‑pinned) in `CG‑Spec.ComparatorSet`.
* Check `CompareEligibility`. If it returns `abstain`, there is no `Compare` result. When comparison proceeds, `Compare` returns the supported relations, such as `not worse` or `incomparable`, in `ComparisonResultSlot`.
* The comparison or eligibility application, its effective comparator and evidence policy, and its returned value or explicit absence make the outcome recoverable. Use A.10 when the bounded source-to-use account must remain replayable. A dated Work account is additional only when asserted and independently grounded under §4.1.

