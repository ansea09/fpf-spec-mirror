---
chunk_kind: "child"
pattern_id: "A.7.1"
pattern_title: "Consequence-Guided Ontological Problem Solving"
section_id: "A.7.1:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.7.1/A.7.1__007_archetypal-grounding.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "A.7.1 — Consequence-Guided Ontological Problem Solving"
  - "A.7.1:5 — Archetypal Grounding"
line_start: 28393
line_end: 28404
dependencies:
  - "A.11"
  - "A.7"
  - "A.7.1"
  - "A.7.2"
  - "A.7.CP"
  - "A.8"
  - "C.19.2"
  - "E.24"
  - "E.24.UK"
keywords:
  - "actual system performing under an assignment"
  - "bounded unresolved result"
  - "exact subject and direct owner"
  - "one selected analysis apparatus"
  - "smallest defeated claim"
  - "wrong engineering consequence"
---

### A.7.1:5 - Archetypal Grounding

**Support occurrence inquiry.** A maintenance claim says bearing B1 continued supporting shaft S1 after removal and reinstallation. The A.7.1 analysis method is already selected; the bearing/shaft subject and the applicable subject predicate are inputs and constraints, so the work creates no option set.

Check the rule for when support holds and what makes it one occurrence. Suppose removal ends one occurrence and reinstallation begins another. This settles the count if both periods of support are established. For warranty coverage and incident attribution apply their own terms to the history. Would either decision change if support counted as one occurrence? Where it would, identify any missing rule or fact and the claim it blocks.

Use `A7CP-01` and `A7CP-10` only when their claims are load-bearing in this reasoning; neither compact claim defines the subject relation.

**Missing telemetry non-use.** A team cannot determine pump state because telemetry was never collected. State kinds, evidence relations, and candidate actions are already clear. The result is `returnToDirectOwner` for measurement and evidence work with the blocked state claim; no premise-use occurrence or ontology artifact is created.

**Construction-changing case.** A maintenance account uses “part” both for an item belonging to inventory collection R and for a component installed in pump P. Suppose R's membership rule includes exactly items with an active inventory entry. Closing that entry ends belonging to R; it does not by itself remove the installed component. Physical removal changes ComponentOf only under the direct A.14/subject predicate and case facts. If one item participates in both relations, test each separately. Use C.13 when the decision also needs the resulting construction account. Repair the maintenance claim to name the change and preserve any unaffected relation.

