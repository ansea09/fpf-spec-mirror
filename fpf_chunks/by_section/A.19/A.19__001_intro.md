---
chunk_kind: "child"
pattern_id: "A.19"
pattern_title: "CharacteristicSpace: Coordinates, State Predicates and Dynamics Hook (A.CHR‑SPACE)"
section_id: "A.19:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19/A.19__001_intro.md"
commit_sha: "0ddb71c2e35f03633dfeccb6be32635bbc7c81ad"
heading_path:
  - "A.19 — CharacteristicSpace: Coordinates, State Predicates and Dynamics Hook (A.CHR‑SPACE)"
  - "A.19:intro — Intro"
line_start: 36247
line_end: 36257
dependencies:
  - "A.10"
  - "A.15"
  - "A.17"
  - "A.18"
  - "A.19.CHR"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.19.ULSAM"
  - "A.19.UNM"
  - "A.2.6"
  - "B.1"
  - "C.16"
  - "C.2.1"
  - "E.24"
  - "F.17"
  - "F.9"
  - "G.11"
  - "G.4"
  - "U.ClaimScope"
  - "U.ContextSlice"
keywords:
  - "CharacteristicSpace"
  - "CharacteristicSpacePredicate"
  - "U.Dynamics.stateSpace"
  - "coordinatewise comparability"
  - "declared Characteristics and Scales"
  - "embedding"
  - "product"
  - "reusable state conditions"
  - "state trajectories"
  - "structural overlays"
  - "subspace"
  - "system-role–Method–Work assertions stay outside A.19"
---

## A.19 - CharacteristicSpace: Coordinates, State Predicates and Dynamics Hook (A.CHR‑SPACE)

> **Type:** Kernel characteristic-space and dynamics-typing pattern
> **Status:** Stable

**Use this when.** Use this pattern when you have to decide which characteristics to record together or which combinations of their values satisfy a reusable condition. A `CharacteristicSpace` declares what each coordinate means, its scale and its admissible values. A `CharacteristicSpacePredicate` states a condition on those coordinates. The decision you must support determines which distinctions, shared constraints and qualifications on partial observations the account needs.

**What goes wrong if missed.** Teams compare raw numbers from different scales, treat dashboards or scores as the space, hide thresholds inside state labels, silently change a predicate use's scope or evaluation window, smuggle method sequences into checklists, or give consumer patterns private space and predicate kinds.

**What this buys.** One declared space and one recoverable predicate form that make state, threshold, comparability, normalization, and dynamics-typing claims inspectable while leaving each evaluation, result, evidence use, gate, and selection occurrence with its subject pattern.

