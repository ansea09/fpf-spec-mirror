---
chunk_kind: "child"
pattern_id: "C.30.ILC"
pattern_title: "Cross-Scope Architecture Residual Triage"
section_id: "C.30.ILC:2"
section_title: "Problem"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.ILC/C.30.ILC__003_problem.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.30.ILC — Cross-Scope Architecture Residual Triage"
  - "C.30.ILC:2 — Problem"
line_start: 85869
line_end: 85884
dependencies:
  - "A.10"
  - "A.22"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.MLAO"
  - "C.32.PAD"
  - "D.3"
  - "D.4"
  - "G.5"
  - "G.6"
keywords:
  - "conflict across holon scales"
  - "cross-scope residual"
  - "declared scope"
  - "first architecture move"
  - "frustration"
  - "interlevel conflict"
  - "local repair"
  - "residual-bearing locus"
  - "structure kind"
---

### C.30.ILC:2 - Problem

A local comparison answers which variant improves the chosen property of a part. An architect also needs to know what the change permits the whole to achieve, which other uses it affects and whether a different arrangement is worth considering. The answer depends on how the contributions interact and on which choices are still open.

A loss can arise because the parts no longer work together, because one use precludes another, or because a model hides a combination that would work. Locate the dependence before choosing what to change.

When relating scales in a calculation, match the variables and operations at each scale to the parts, uses or intervals under study and to what happens there. If the calculation groups contributions, trace how each group was formed. Record the rule and the assumptions that let you draw the intended conclusion about them. Use `C.29` to establish or check a mapping or other unresolved mathematical step. For an architecture preference across a stated scale window use `C.31.ASAP`.

Use `C.32.MLAO` and `C.32` for residual-reducing candidate work, and use `G.5` only to declare a selected-set result. If that result is made available to an audience, use `E.17` for a source-backed publication face and return to source and `E.24.PUB` for the publication occurrence, form, carrier, audience, bounded use, and availability.

A conflict across composition scales or ranges of scales may suggest a renormalization group (RG) or frustration model. To use one, identify how its variables and operations represent the arrangements and their interaction, what you can still infer from them and which differences they hide (§4). Check the assumptions of the chosen treatment. A conflict alone supplies none of these grounds. The first C.30.ILC output is the grounded residual account and first warranted move.

Without a pattern, teams either discuss the residual as vague `complexity`, treat it as an ordinary negotiation problem, jump into measurement, use mathematical frustration language as proof, or jump to candidate generation too early. `C.30.ILC` keeps the first move small: identify whether the residual is architecture-shaping and name the first admissible architecture move or subject-pattern application.

Trace the loss to the first point where meeting one demand could interfere with the other. Locate that connection in the parts and wholes or the uses it affects. Identify the kind of structure, constraint, characteristic or bundle of qualities that matters there. If only the evidence for a claim is missing, work back to what the original source can establish before proposing a change to the arrangement.

