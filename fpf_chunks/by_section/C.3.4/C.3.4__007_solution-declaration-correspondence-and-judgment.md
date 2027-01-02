---
chunk_kind: "child"
pattern_id: "C.3.4"
pattern_title: "KindUseAdaptationDeclaration — Tailor the Use of an Existing Kind"
section_id: "C.3.4:5"
section_title: "Solution — Declaration, Correspondence, and Judgment"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.4/C.3.4__007_solution-declaration-correspondence-and-judgment.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.3.4 — KindUseAdaptationDeclaration — Tailor the Use of an Existing Kind"
  - "C.3.4:5 — Solution — Declaration, Correspondence, and Judgment"
line_start: 64004
line_end: 64046
dependencies:
  - "A.2.6"
  - "C.2.1"
  - "C.3.1"
  - "C.3.2"
  - "C.3.3"
  - "C.3.A"
  - "F.9"
keywords:
---

### C.3.4:5 - Solution — Declaration, Correspondence, and Judgment

A `KindUseAdaptationDeclaration` is a named, versioned C.2.1 declaration episteme about one local use. The base kind is its `EntityOfConcern`; its effective scheme gives meaning to declaration names and predicates. If you need to devise a restriction, try the intended use with members of the base kind. Where could it fail? Trace that failure to a property the procedure can check in time (C.3 §5). See whether requiring it would prevent the failure and which suitable candidates it could exclude. To assess a proposed restriction, look for a case where a member of the base kind lacks the extra property. If the case is possible, trace what the recipient could still do and where the use would fail, if at all. Where a rule already restricts use, recover its exact test and scope. Assessing a proposed revision does not enact it. The declaration’s claim content states:

1. the exact base kind and pinned base `KindSignature` edition;
2. the receiving use and adaptation type: constraint, vocabulary, or composite;
3. additional directly governed candidate conditions, when any;
4. vocabulary or notation bindings;
5. exact candidate and slice applicability plus dependencies;
6. scope expectations routed separately through A.2.6; and
7. intended guard use and this declaration episteme's formality, when the receiving use requires that assessment.

First check the candidate against the base `ValueKind`. Check whether both declarations apply to this candidate and slice before testing the additional properties. Outside applicability return `not-applicable` without judgment. If admissibility remains open, withhold judgement. Only for an admissible candidate and slice use

`J_kindUse(candidate, kind, kindSignatureEdition, adaptationDeclarationEdition, slice) ∈ {true, false, unknown}`

The judgment concerns the conjunction of the base C.3.2 criterion and every added candidate condition. A known false condition settles the conjunction as `false`. Relations between the conditions can also decide it: if both inspectors must have signed and exactly one signed, the conjunction is `false` even while the signer's identity is unknown. Return `true` when the facts establish all required conditions and `unknown` when they leave satisfaction unsettled. A vocabulary-only declaration adds no predicate and preserves the base judgment. A guard may decline use on `not-applicable` or `unknown` without rewriting either.

An optional pinned-edition representation may list admissible candidates judged `true`. It is not `U.EntitySet`, A.14 membership, another kind, or a direct classification relation. Scope conditions stay under A.2.6 rather than becoming kind identity.

**Can a rejected candidate come back?** Consider an admissible candidate with established base membership. Only the extra conditions can be dropped. Their meanings, evidence and applicability stay fixed. For example, when exactly one inspector signed but we cannot tell which, dropping one of the two requirements changes `false` to `unknown`. If a form records only a refusal, ask first whether anyone checked the signatures at all.

For one proposed revision, first check that at least one combination fits the evidence. If so, ask whether the remaining conditions can all hold together and whether any could fail. Only success gives `true`. Only failure gives `false`. If both are possible return `unknown`. [C.29.PO §4.2.4](https://fpf.tools/C.29.PO:4.2.4) gives a direct test for implications and forbidden combinations.

**What if another team chooses the revision later?** Suppose you have a nonempty table covering exactly the possible combinations of outcomes. Write the set of failed conditions in each row, including the empty set for a complete pass. For a choice of at most `k` conditions to drop, save two things in this order.

1. Take the **union** of the failure sets. If larger than `k`, just say so. The result is `true` exactly when the waivers cover the union. If it exceeds the limit, no allowed revision gives `true`.
2. From the original rows keep only failure sets of size at most `k` that contain no smaller failure set from the table. Dropping everything in **any one** of these sets lets that row pass. If the waivers cover none, return `false`. A possible pass short of certainty gives `unknown`.

Each row passes exactly when all its failures are dropped. If every such revision is allowed, the answers themselves identify the saved distinctions. Look for the inclusion-minimal sets of waivers yielding `true` and, separately, those allowing a pass. No `true` means the union exceeds the limit.

For a single query scan the rows once. For repeated use, compare the short rows for inclusion only if the saving warrants up to one comparison per pair. If all you need to know is whether up to `k` waivers could clear a single fixed set of outcomes, stop at `k + 1` distinct failures ([C.29.1 §4.4.2](https://fpf.tools/C.29.1:4.4.2)). Do not expand a short rule into a table that may double with each new condition.

When exactly `r` conditions fail and **any** set of that size is possible, fewer than `r` waivers leave a failure in every case. With at least `r`, a pass is possible. If `r > 0` and even one condition remains, it could fail. Only dropping all the additional conditions guarantees a pass then. With `r = 0` the candidate already passes.

**What could a skipped check settle?** For a proposed revision still giving `unknown`, find a possible pass and a possible failure. Which condition differs? Look for evidence that could distinguish them at the relevant time. Find out what the examiner can obtain and what can reach the decision maker in time. If the check can change the outcome, trace each possible starting case through the check to what could be reported. For each possible combination of the report and the other information the decision maker could use in time, keep every compatible case. Include silence when a reply may be late. Apply the test to the original or the resulting conditions as the question requires. To settle the answer in every case, no such combination can leave both a pass and a failure. If several checks are available, test what the recipient could learn from them together in time.

The two summaries above suffice for changing waivers **on the same evidence**. When further evidence rules out a row, a discarded larger failure set may become minimal. Keep access to the underlying possibilities or a way to reconstruct them if this matters. If the supplier never sent the candidate, revisit the earlier selection (C.3.3 §7.2). A check now may establish present membership while leaving earlier membership open.

**When the use moves**, compare base kinds first (KUA-09). Even for the same kind, constraints or bindings can differ. A separate `KindUseAdaptationCorrespondenceDeclaration` may record what carries over (§6.3). Establish the receiving classification on its own grounds. Only distinct kinds can call for a `KindBridge`.

A recurring test may distinguish a narrower kind. Identify it by its criterion and use C.3.1 to establish inclusion.

