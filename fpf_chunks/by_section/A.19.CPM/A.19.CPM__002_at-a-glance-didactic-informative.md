---
chunk_kind: "child"
pattern_id: "A.19.CPM"
pattern_title: "Compare Admitted Profiles under a Declared Comparator"
section_id: "A.19.CPM:0"
section_title: "At a glance (didactic, informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.CPM/A.19.CPM__002_at-a-glance-didactic-informative.md"
commit_sha: "166b04736f760725f4d95c82e80434f0702da4b2"
heading_path:
  - "A.19.CPM — Compare Admitted Profiles under a Declared Comparator"
  - "A.19.CPM:0 — At a glance (didactic, informative)"
line_start: 41829
line_end: 41840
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

### A.19.CPM:0 - At a glance (didactic, informative)

**Use this when** you have two admitted profiles and need to know how the options compare. Did they tie? Does each have an advantage the other lacks? If evidence is missing, which comparison can you still make?

* What did we measure and under what conditions? Use C.16 for measurement, UNM for normalization and USCM for scores when required.
* Who chose the comparison rule? Recover its ComparatorSpecRef and check admission in CG-Spec.ComparatorSet. Which numeric operations do the scales and SCP permit? What does the effective MinimalEvidence policy require?
* Check the pair with `CompareEligibility`. On `pass`, apply the comparator. On `degrade`, make only the supported narrower comparison permitted by policy. On `abstain`, withhold the comparison result. Missing evidence earns no pass.

**First output.** Read the relation or poset tokens returned in `ComparisonResultSlot`. Preserve ties and incomparability. Read comparator, comparison scope, predicate when used, plane, window, eligibility value, and evidence use from the operation application and their neighboring relations; they are not fields hidden inside the output.

Stop if this answers the question. To choose which options to retain, use A.19.SelectorMechanism. Authority to act needs separate grounds. For replay, recover the actual pair, bindings and evidence under §4.1. Use G.9 for parity and benchmark runs that require a stable run package and report.

