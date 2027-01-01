---
chunk_kind: "child"
pattern_id: "A.19.UNM"
pattern_title: "Normalize Coordinate Values under Declared Invariants"
section_id: "A.19.UNM:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.UNM/A.19.UNM__001_intro.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.19.UNM — Normalize Coordinate Values under Declared Invariants"
  - "A.19.UNM:intro — Intro"
line_start: 43509
line_end: 43524
dependencies:
keywords:
  - "CV→NCV"
  - "NormalizationFixSpec"
  - "NormalizationInvariant[*]"
  - "NormalizationMethodId"
  - "NormalizationMethodInstanceId"
  - "fail-closed tri-state guard (pass\\"
  - "normalization"
  - "validity window (no implicit “latest”)"
  - "≡_UNM"
---

## A.19.UNM - Normalize Coordinate Values under Declared Invariants

> **Type:** Architectural (A)
> **Status:** Stable
> **Normativity:** Normative (unless marked informative)
> **Boundary:** A.19.CN defines the CN-Spec fields that select normalization and comparability. This pattern defines the normalization operation and how it uses those fields.

**Use this when** a coordinate value must be re-expressed for a declared comparison or characterization use. Identify the inputs and what the recipient needs to compare or describe. Try using the original readings in their stated units. Look for a mismatch in units, bearers, populations, observation periods or methods. Use §4 to choose or check a transformation. If a common basis already supports direct comparison and the applicable protocol allows it, compare directly. Check separately whether you owe a converted value or the transformation itself (§§4.2, 4.5).

**For a claimed normalization**, trace the output to the calculation that produced it. Match the actual inputs and settings to the applicable CN-Spec (§4.1, Audit). Recalculate where needed. Matching the output tests a candidate explanation. To identify the method actually used, check the configuration and execution records. Recover:
1) Which **`UNM_id`** (if applicable) and which **`NormalizationMethodInstanceId`** (and its validity window) was used?
2) Which properties and relations must the conversion preserve, and over what range (**`NormalizationInvariant[*]`**)? Check the declaration for the comparisons it protects and for any separate constraints on units, direction or reference plane (§4.0). A conversion can leave lengths in the same order even if you can no longer tell which ones were twice as long as others.
3) Which **bearer, reference or comparison basis, evidence and intended use** qualify the value, including any scope or data window? Does the receiving use rely on an obtaining F.9 Bridge, kind relation or plane relation?

**Mental model.** UNM applies a declared directed transformation from an input coordinate value (`CV`) to an output (`NCV`). State its domain, target and preserved or lost distinctions. An inverse, an equality-of-output class or an operation on those classes is a narrower result requiring its own conditions.

