---
chunk_kind: "child"
pattern_id: "A.19.SelectorMechanism"
pattern_title: "Selection Kernel"
section_id: "A.19.SelectorMechanism:0"
section_title: "At a glance — didactic, informative"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.SelectorMechanism/A.19.SelectorMechanism__002_at-a-glance-didactic-informative.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "A.19.SelectorMechanism — Selection Kernel"
  - "A.19.SelectorMechanism:0 — At a glance — didactic, informative"
line_start: 42082
line_end: 42094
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

### A.19.SelectorMechanism:0 - At a glance — didactic, informative

**Use this when** the team needs to select candidates from comparisons already made. Identify the candidates and the rule for retaining them. Establish which comparisons the rule needs and whether each is available for this use. For a question about which candidates meet the criteria, an applicable prior selection or an argument covering the candidate set can suffice. Establish a new selection operation when the commission calls for that performance. Report a comparison directly when it answers the question. Authority to act requires its own grounds.

**First output.** On `abstain` from `SelectEligibility` there is no selected set. On `degrade` recover the permitted restrictions. When `Select` returns, read the candidate set in `SelectionSlot`. A singleton requires criteria that determine one candidate. Even a total order needs a choice rule.

**For each inclusion and exclusion**, recover the candidates, criteria and effective policy. Which pairs had to be compared? Identify their binary CPM applications, eligibility and returned relations. Do the relations settle the choice (§4.2)? Check evidence, scope and context slices, predicate, plane and evaluation window under §4.1. If the supplier already chose which candidates to offer, whose choice can you still explain (§5.1)?

* **Planned use:** on a P2W path, an A.15.2 baseline selects editions and policies. A.15.3 and SlotFillingsPlanItem apply only to independently declared receiving positions under A.19.CHR:4.7.2. The Select application carries its effective arguments and SelectionSlot binding under §4.1. Dated selection Work and an A.10 provenance account retain their independent grounds.
* **Transformation-flow use:** when selection is represented by an E.18 node, that node cites this declaration. Planned refs use A.15.3 typed filling only for independently declared receiving positions; Select bindings remain governed by §4.1.

---

