---
chunk_kind: "child"
pattern_id: "A.19.CHR"
pattern_title: "Shared Rules for Characterization and Selection"
section_id: "A.19.CHR:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.CHR/A.19.CHR__001_intro.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.19.CHR — Shared Rules for Characterization and Selection"
  - "A.19.CHR:intro — Intro"
line_start: 43111
line_end: 43123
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

## A.19.CHR - Shared Rules for Characterization and Selection

> **Type:** Architectural (A)
> **Status:** Stable

**Use this when.** A characterization or selection task combines normalization, indicator choice, scoring and comparison, and the stages must agree on admissibility, uncertainty and the meaning of their results. A locally reasonable calculation can still be unusable downstream if it changes a scale, hides a default or discards a distinction needed for comparison.

**Start here.** Work back from the requested result. Identify what could change it under the chosen rule. Trace each distinction the rule needs to the inputs of the operation that supplies it, then check that the preceding operations preserve it (§§4.3, 4.5.1). For a set of unbeaten offers, this means finding the comparisons that can rule an offer out and the readings needed on both sides (§4.8.1). Select the declaration edition for each of the six CHR roles in §4.2. For the intended protocol, resolve each stage to its operation and governing specifications before choosing input values. The first useful result is a chain whose arguments, results and stop conditions agree. Use §4.5.1 to find a distinction lost on the way. §4.8.1 works through the protocol from a baseline to a selected set.

**Ordinary boundary.** For one operation, use its A.19 member pattern. For a different set of jointly used contracts, use A.6.7. For an edition/reference plan without shared CHR conditions, use A.15.2. A CHR suite describes the shared contract; applications, gate decisions and publication retain their own rules.

`CHRMechanismSuiteDescription` is the canonical `MechSuiteDescription` instance for the six CHR roles. Its selected edition can be cited through `MechSuiteDescriptionRef`. On a P2W path, an ordinary A.15.2 WorkPlan records the chosen baseline; `CHRMechanismSuiteSlotFillingsPlanItem` is used only when A.15.3 typed filling is needed for an independently declared position.

