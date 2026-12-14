---
chunk_kind: "child"
pattern_id: "A.19.SelectorMechanism"
pattern_title: "Selection Kernel"
section_id: "A.19.SelectorMechanism:0"
section_title: "At a glance — didactic, informative"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.SelectorMechanism/A.19.SelectorMechanism__002_at-a-glance-didactic-informative.md"
commit_sha: "c99c545ccf1c7bf3533be1189b6a61bf9458befa"
heading_path:
  - "A.19.SelectorMechanism — Selection Kernel"
  - "A.19.SelectorMechanism:0 — At a glance — didactic, informative"
line_start: 40969
line_end: 40986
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

* **What it is.** The selection kernel checks whether the available comparisons support selection under a declared rule. When they do, it returns a **selected set**.
* **Why it exists:** to prevent three recurring failure modes: **hidden thresholds**, **silent scalarization**, and **winner‑take‑all defaults** under partial orders and uncertain evidence.
* **Use this when:** the commission calls for selection from a declared comparison basis. Identify the candidates and the rule for retaining them. Establish which comparisons the rule needs and whether each is available for this use. For a question about which candidates meet the criteria, an applicable prior selection or an argument covering the candidate set can suffice. Establish a new selection operation when the commission calls for that performance. Report a comparison directly when it answers the question. Authority to act requires its own grounds.
* **What this buys.** The team can explain each inclusion or exclusion and identify when the evidence leaves selection open. Reconstruct the choice from the criteria, finite set of upstream binary CPM applications, coverage of required pairs, source of the comparison tokens, claim scope, any governing A.19 predicate, reference plane, evaluation window and policies.
* **First output.** Read the result of `SelectEligibility`. On `abstain` there is no selected set. On `degrade` recover the permitted restrictions. When `Select` runs, read the candidate set bound to `SelectionSlot`. To explain it, recover the candidate universe, upstream comparisons, required coverage, union of their tokens, criteria, scope and context slices, plane, window, eligibility and evidence use from the application and the relations in §4.1.
* **How it evolves:** method semantics and SoTA algorithm families connect via `G.2` packs and wiring modules; the kernel signature stays stable and teachable.
* **Suite stage:** `select` (ordering lives only in `A.19.CHR:4.5` and `suite_protocols`; suite membership is a set in `A.19.CHR:4.2`).
* **Inputs (conceptual):** admitted candidates; a finite by-value basis of upstream binary CPM applications, each with its pair, realized `GuardDecision`, and own `ComparisonResultSlot` binding when produced; the union of justified relation or poset tokens from those bindings; explicit `CriteriaSlot`, `CNSpecSlot`, `CGSpecSlot`; one `U.ClaimScope` with selected A.2.6 `U.ContextSlice` members; the same A.19 predicate basis when one governs the comparisons or selection criteria; effective reference plane; explicit evaluation window; and optional TaskSignature and MinimalEvidence policy refs.
* **Output (conceptual):** the by-value `SelectionSlot` candidate set. A singleton is allowed when the explicit criteria determine one candidate; a total order supplies comparison information but needs a choice rule. The output is not a decision log, guard value, result episteme, generic result relation, publication, or replay record.
* **Planned use:** on a P2W path, an A.15.2 baseline selects editions and policies. A.15.3 and SlotFillingsPlanItem apply only to independently declared receiving positions under A.19.CHR:4.7.2. The Select application carries its effective arguments and SelectionSlot binding under §4.1. Dated selection Work and an A.10 provenance account retain their independent grounds.
* **Transformation-flow use:** when selection is represented by an E.18 node, that node cites this declaration. Planned refs use A.15.3 typed filling only for independently declared receiving positions; Select bindings remain governed by §4.1.
* **Failure mode:** tri‑state guard (`pass|degrade|abstain`); missing or unknown evidence never coerces to `pass`.
* **How to read a result.** `SelectEligibility` governs whether `Select` can proceed. `Select` applies the declared criteria to the comparison outcomes. It can select a single winner when those criteria determine one. Eligibility values belong to the check on selection.

---

