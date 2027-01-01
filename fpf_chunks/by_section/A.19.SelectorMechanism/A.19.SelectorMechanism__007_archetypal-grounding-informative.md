---
chunk_kind: "child"
pattern_id: "A.19.SelectorMechanism"
pattern_title: "Selection Kernel"
section_id: "A.19.SelectorMechanism:5"
section_title: "Archetypal Grounding — informative"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.SelectorMechanism/A.19.SelectorMechanism__007_archetypal-grounding-informative.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.19.SelectorMechanism — Selection Kernel"
  - "A.19.SelectorMechanism:5 — Archetypal Grounding — informative"
line_start: 45363
line_end: 45421
dependencies:
  - "A.19.CHR"
  - "A.19.CN"
  - "A.19.CPM"
  - "A.19.ULSAM"
  - "A.19.USCM"
  - "A.6.0"
  - "A.6.1"
  - "C.22"
  - "E.18"
  - "G.0"
  - "G.5"
keywords:
  - "ComparisonResultSlot"
  - "SelectEligibility"
  - "SelectorMechanism"
  - "explicit criteria"
  - "finite basis of binary CPM applications"
  - "pass/degrade/abstain"
  - "required comparison coverage"
  - "selected candidate set"
  - "selection kernel"
---

### A.19.SelectorMechanism:5 - Archetypal Grounding — informative

#### A.19.SelectorMechanism:5.1 - Selection under partial comparisons

**Which candidates does the rule tell you to retain?** Start with the intended use. Retaining every nondominated candidate, choosing one and forming a portfolio can call for different comparisons of the same candidates. Use `CriteriaSlot` and the applicable policy to identify the pairs needed and what to do if evidence is missing.

For each required pair recover the eligibility result and the relations established. An abstention by `CompareEligibility` supplies no comparison. Check whether another admitted application already supplies the comparison for that pair. If a required comparison is missing, stop on this basis. Include any replacement in the basis for a new assessment. For `degrade` apply the permitted restriction, even where the candidate set stays the same. Resolve any choice between restrictions with the responsible party and bind it in the criteria or policy.

Trace each exclusion to the rule that warrants it (§4.2). A policy may exclude a candidate for missing evidence even when the comparisons establish no disadvantage (§5.2). For exclusion by dominance, show that a rival dominates in each relevant outcome. The rival can vary (§4.2). See §5.3 for established comparisons.

Use `SelectEligibility` to check admission, acceptance, evidence and coverage under those declarations (§4.1). If selection can proceed, apply the declared criteria to the justified results. Keep the full selected set. Return a single candidate only when the criteria determine one. To replay a selection, keep the criteria, policies and actual comparison results used for it. To put an option into service, establish who can authorize that work and what decision has been made.

**If an option disappears, which exclusions should you revisit?** For a rule retaining every nondominated candidate, use C.18 §4.4.1 to find out what still follows from earlier comparisons. To perform `Select` on the changed universe, establish the required comparison basis and eligibility for that universe (§4.1, Law 6). A proof about the revised front supplies no missing CPM return.

**Can I develop the next method from any winner?** Compare the supplier’s available options with what the developer could access before choosing. To explain what happened, trace the priorities to whoever set them and the selection to whoever ran it, using the instructions, execution records and actual inputs and return. Check what the developer took forward and which version, if any, the next trial used. Try a change of priority. Would the same alternatives even be offered (C.40 §4.8.3)? Check access to parts and permission to change them.

For example, the methods in A.19.CPM §5.1 tie on mean time. Suppose the only permitted edit adjusts a test limit and applies only to the second method. Among these two, either meets an order for one method with the shortest mean time at the old weights. If the supplier sends only the first, look for a copy the developer can retrieve or for available inputs and permitted operations from which to build the second method in time. Without it the developer cannot make that edit. For a general test before dropping tied inputs, see C.18 §4.4.3.

#### A.19.SelectorMechanism:5.2 - Deployment options

**Example of excluding a candidate when evidence is missing.** A platform team is shortlisting deployment options for a subsystem. It compares latency, cost and regulatory risk. Under the declared rule, if one option lacks a risk attestation, exclude it from this shortlist when the evidence policy permits restricted use of the comparisons and all comparisons needed for the rest are covered. Retain every nondominated option among those remaining.

* `CandidateSetSlot = {OptionA, OptionB, OptionC}`.
* `CriteriaSlot` calls for Pareto selection over the three unordered pairs `{A,B}`, `{A,C}` and `{B,C}`. Keep all nondominated admissible candidates. Any instruction to return just one candidate would need an explicit criterion to determine which one.
* The finite upstream comparison-application basis covers all three required pairs:

  * For `{A,B}`, `CompareEligibility` returns `pass`. `Compare` returns two relations in `ComparisonResultSlot`. OptionB has lower latency and OptionA costs less. Each has a strict advantage under the comparator, so neither dominates the other.
  * For `{A,C}`, `CompareEligibility` returns `degrade` because OptionC lacks the risk attestation. In this example the comparator and evidence policy specify that `Compare` returns the empty set of tokens for this restricted use.
  * For `{B,C}`, the same evidence rule applies. `CompareEligibility` returns `degrade` and `Compare` again returns the empty set.

  The Selector's `ComparisonResultSlot` argument is the union of those justified member outputs, so its two tokens both trace to the `{A,B}` CPM application. No equality, worse-than, or `abstain` token is fabricated for OptionC.
* `MinimalEvidenceSlot?` is absent, so evidence is evaluated against `CGSpecSlot.MinimalEvidence`.
* The selection application binds the three CPM applications and their pair, eligibility, and output bindings; the required-pair coverage and token trace; the deployment-option claim scope and selected regulatory `U.ContextSlice` members; the same predicate basis or explicit `none`; the reference plane and evaluation interval; and the `degrade` policy that excludes an option lacking this attestation when the remaining comparisons are complete.

**Outcome.**

* `SelectEligibility` returns `degrade`. The attestation rule excludes OptionC from this shortlist. The comparison of A with B covers the remaining pair. Neither dominates the other, so `Select` returns `{OptionA, OptionB}` in `SelectionSlot`. The team can explain the exclusion without claiming that C has higher regulatory risk.
* Suppose `CompareEligibility` instead returns `abstain` for either required pair involving OptionC. With no other comparison available for that pair, the basis has a gap. `SelectEligibility` returns `abstain` and there is no selected set. The two eligibility judgments remain separate from the comparison and selection results.
* The selection or eligibility application, finite CPM application basis, policies and returned value or explicit absence preserve the branch taken. An A.10 provenance account is added for the bounded reliance at issue; any dated Work claim requires the independent grounds in §4.1. Before deploying a shortlisted option, identify who can authorize deployment and check the decision for that option.

#### A.19.SelectorMechanism:5.3 - Analysis-method families

**Example of distinguishing a diversity report from a portfolio choice.** A methods group has four eligible analysis-method families. It wants the complete nondominated set for the agreed comparison, with diversity reported for that set. An order for a portfolio that actually covers different approaches would require a condition on the selected set.

* `CandidateSetSlot` = `{Family1, Family2, Family3, Family4}`
* The upstream CPM applications cover all six distinct pairs with `pass`, under the stated task, comparator and common use conditions. Their bound outputs establish that Family1 dominates Family3 and Family2 dominates Family4. Each of the other four pairs is incomparable. The Selector takes the union of the justified tokens from those applications.
* `TaskSignatureSlot` is present and is the single policy-default slot or ref:

  * `PortfolioMode` and dominance regime,
  * budgeting and telemetry hooks (when used).
* `CriteriaSlot` retains all nondominated families. The policy uses diversity as report-only telemetry.

**Outcome.**

* `Select` returns `{Family1, Family2}` in `SelectionSlot`. Each omitted family has a dominator, and none of the complete comparison results gives a dominator for either retained family. This set settles the selection. To deliver the requested diversity report, establish the relevant characteristics of both families under the declared diversity measure and report the result. If both use the same approach, retain the set and report that finding. If their approaches are unknown, the report is still open. If instead the group orders two complementary approaches, establish which families can supply each and which combinations are admissible, then select under the portfolio rule. The pairwise dominance results alone do not establish that coverage.
* The `Select` application retains its `TaskSignatureRef.edition`, effective criteria and `SelectionSlot` bindings for later explanation. Add provenance and dated Work only under their independent grounds in §4.1.

---

