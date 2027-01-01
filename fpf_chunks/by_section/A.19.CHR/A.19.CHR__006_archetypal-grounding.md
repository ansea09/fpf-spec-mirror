---
chunk_kind: "child"
pattern_id: "A.19.CHR"
pattern_title: "Shared Rules for Characterization and Selection"
section_id: "A.19.CHR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.CHR/A.19.CHR__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.19.CHR — Shared Rules for Characterization and Selection"
  - "A.19.CHR:5 — Archetypal Grounding"
line_start: 43324
line_end: 43341
dependencies:
  - "A.15.2"
  - "A.15.3"
  - "A.19"
  - "A.19.CHR"
  - "A.21"
  - "A.6.1"
  - "A.6.7"
  - "A.6.RCD"
  - "C.23"
  - "E.10"
  - "E.18"
  - "E.19"
  - "G.0"
  - "G.10"
  - "G.5"
keywords:
  - "CG-Spec"
  - "CHR suite"
  - "CN-Spec"
  - "P2W seam"
  - "SlotFillingsPlanItem"
  - "admissibility conditions"
  - "applicable correspondence and crossing conditions"
  - "characterization core"
  - "crossing visibility"
  - "model-bound assurance penalties"
  - "no hidden scalarization"
  - "no hidden thresholds"
  - "planned baseline"
  - "set-return selection"
  - "suite conditions"
  - "tri-state guard decision"
---

### A.19.CHR:5 - Archetypal Grounding

#### A.19.CHR:5.1 - `U.System` vignette

A decision about a system must select a declared set of options when measurable evidence comes from multiple slices (test rigs, simulations, field trials). Measurements are multi-scale and not always comparable without explicit normalization, and some evidence is missing or stale. The team needs lawful comparison and selection without forcing a single scalar “fitness”.

Build the comparison for the systems in question. Use §4.8.1 to see how the contracts, scales, methods, time rule and policies work together. Select the versions and evidence rules that apply to these systems (§§4.3–4.5). For each input identify the configuration and conditions it describes. For a simulated result establish which comparison of the systems the model supports under those conditions. Check the evidence for each input against the applicable CN-Spec and CG-Spec, including data from tests or field trials. Apply the declared failure rule where evidence is incomplete. A claimed dated Work and any launch witness require their independent enactment basis. Any semantic/kind/plane relation or flow/gate crossing retains its own required anchors.

If a required UNM operation is hidden inside scoring, or an undeclared weighted sum replaces the selected partial-order comparison, the protocol no longer identifies the operations and comparison rule used. Make each required operation explicit and select a lawful scoring or comparison rule. Keep `Fold_Γ` optional unless the chosen method uses it.

#### A.19.CHR:5.2 - `U.Episteme` vignette

A research group compares methodological claims across traditions where some evaluation scales are ordinal (rank-based) and others are interval or ratio. In its report the group explains which comparisons support selecting a method family for a task and what remains uncertain.

The comparison cites `CNSpecRef` (comparability mode and indicator policy) and `CGSpecRef` (SCP, ComparatorSet, MinimalEvidence and Γ_fold when used). On a P2W path these references belong to the planned baseline. The application uses the selected `UINDM` operation to choose indicators, `USCM` to compute scale-lawful scores, `ULSAM` only for a selected fold, and `CPM` to preserve the comparison distinctions. The selector returns a selected set rather than forcing a single winner.

If an evaluation calls for the mean rank, first check which arithmetic the Scale allows. A mean needs a justified quantitative model even for reporting. For ordinal data consider the rank distribution or a median where applicable. For Pareto dominance require at least as good a rank on every required test and a better one on at least one. Opposite advantages can rule out both directions. Leave unresolved comparisons open. Declare the comparator in CG-Spec.

