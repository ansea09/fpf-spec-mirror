---
chunk_kind: "child"
pattern_id: "A.19.CPM"
pattern_title: "Compare Admitted Profiles under a Declared Comparator"
section_id: "A.19.CPM:8"
section_title: "Common Anti‑Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.CPM/A.19.CPM__010_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.19.CPM — Compare Admitted Profiles under a Declared Comparator"
  - "A.19.CPM:8 — Common Anti‑Patterns and How to Avoid Them"
line_start: 45271
line_end: 45278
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

### A.19.CPM:8 - Common Anti‑Patterns and How to Avoid Them

* **A score or winner comes back from comparison.** Compare the admitted profiles with CPM. Use USCM if scores are needed and SelectorMechanism if a selection is required. A numeric comparator still returns relation tokens.
* **“We usually compare safety first.”** Recover the actual ComparatorSpecRef from CG-Spec.ComparatorSet. Identify the editions carrying priorities, thresholds, epsilons and tie rules. If missing evidence became zero, equality or a loss by default, return to CompareEligibility.
* **The plan stands in for the invocation.** Resolve the planned baseline under A.15.2 and independent receiving positions under A.15.3. Recover actual bindings under §4.1. Keep scope, predicate, window, comparator and evidence outside ComparisonResultSlot.
* **A specialization repurposes profile, comparator or result slots.** Use the A.19.CHR §4.2.1 lexicon and derive SlotIndex. Keep GateDecision, GateLog and DecisionLog with their own patterns. Use the `…Eligibility` suffix for mechanism predicates. Avoid the reserved `…Guard` suffix.
* **Every difference of scheme or plane is called a Bridge.** Check the semantic endpoints, Bridge predicate and separate bounded use. Check the plane relation and policy independently. Cite both when both apply. See §4.1 for evidence use and reliance. Neither CL nor a penalty follows automatically.

