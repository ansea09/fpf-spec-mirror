---
chunk_kind: "child"
pattern_id: "C.3.1"
pattern_title: "Kind Identity and Subkind Relations (U.Kind and U.SubkindOf)"
section_id: "C.3.1:5"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.1/C.3.1__007_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.3.1 — Kind Identity and Subkind Relations (U.Kind and U.SubkindOf)"
  - "C.3.1:5 — Solution"
line_start: 63156
line_end: 63176
dependencies:
  - "A.1"
  - "A.11"
  - "A.2"
  - "A.2.6"
  - "A.6.0"
  - "A.6.5"
  - "A.6.REL"
  - "A.8"
  - "C.2.1"
  - "C.2.3"
  - "C.29"
  - "C.3"
  - "C.3.2"
  - "C.3.3"
  - "E.24.UK"
  - "F.5"
  - "F.8"
keywords:
  - "U.SubkindOf direct relation"
  - "classification equivalence"
  - "closed finite domain"
  - "continuity"
  - "criterion entailment"
  - "kind identity"
  - "membership criterion"
  - "participant-determined occurrence"
  - "preorder"
---

### C.3.1:5 - Solution

1. **Recover each kind before comparing it.** For each kind, state the candidate domain, membership condition, intended member/non-member contrast, and continuity rule. Use practice/source provenance to locate the declaration, not to decide identity.
2. **Check admissibility first.** Compare only candidates admissible under both aligned declarations and the stated applicability. `not-applicable` forms no C.3.2 judgment.
3. **Select a branch (§4.1).** For rule entailment try to satisfy the first criterion while violating the second. For membership criteria built from properties with implications and forbidden combinations see [C.29.PO §4.2.4](https://fpf.tools/C.29.PO:4.2.4). Check that a proposed exception can occur. Failure to find one proves nothing by itself. Use exhaustive evaluation only for a deliberately closed finite domain. State the branch and where it applies.
4. **Keep observations in their proper role.** Compare the classifications for the same candidate under the aligned declarations. For inclusion alone you can set a candidate aside once you know it fails the narrower criterion or meets the broader one. A confirmed narrower member that fails the broader criterion refutes inclusion. If none was found, which candidates could still be exceptions? Rule those out from the criteria or cover the remaining candidates on the declared closed inventory. Otherwise report the cases examined and leave wider inclusion open.
5. **Use transitivity within one alignment.** If A implies B at one plant and B implies C at another, where do both implications hold together? Within common applicability inclusion is reflexive and transitive. Mutual inclusion gives classification equivalence. Order the groups if useful, retaining kind identities.
6. **Separate relation, predicate, and assertion.** Use the readable relation sentence first. Add `R_sub`, a C.2.1 assertion, evidence, or publication only when a named receiver consumes that object.
7. **Diagnose counterexamples at the rule.** Repair a false relation proposal, incompatible declaration alignment, or missing distinct-kind bridge. Do not edit an extension row to make the order appear true.
8. **Decide kind continuity independently.** Apply the before/after test in section 6 whenever criterion, candidate domain, assumptions, dependencies, effective scheme, or locality changes. Another `KindSignature` edition neither proves nor denies kind continuity.
9. **Keep scope and Work outside the kind.** A kind carries no claim scope. A `W : U.Work` remains a dated work occurrence under its direct pattern; keep it distinct from a plan, log, label, classification record, or episteme about W.

**What must we recheck?** Suppose every A was a B. Now both criteria change. Work where the old inclusion held, matching the same candidates. A new exception belongs to the new A and falls outside the new B. Where could one arise?

* Did it join A? Check entrants against the new B.
* Was it already in A? Then it had to be in B. Check departures from B for membership in the new A.

These two searches suffice. If A can only shrink and B can only grow, both are empty. Cover newly applicable cases separately. Include changes of state as well as changes of rules. Use change lists that cover every possible exception, counting what it takes to obtain them. An item missing from both lists of confirmed members might have qualified for the first time without anyone checking (C.3.2 §7).

If establishing the change lists would cost more than checking every member of the new A against the new B, use that exhaustive check. See the two changes in §7.

