---
chunk_kind: "child"
pattern_id: "E.17.1"
pattern_title: "Viewpoint Bundle Library - Reusable Viewpoint Reference Bundles"
section_id: "E.17.1:15"
section_title: "Worked family shapes, not shipped catalogue values"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.1/E.17.1__016_worked-family-shapes-not-shipped-catalogue-values.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.17.1 — Viewpoint Bundle Library - Reusable Viewpoint Reference Bundles"
  - "E.17.1:15 — Worked family shapes, not shipped catalogue values"
line_start: 135825
line_end: 135858
dependencies:
  - "A.16.0"
  - "A.22"
  - "A.6.2-A.6.4"
  - "A.6.3.RT"
  - "A.6.3.RT.OE"
  - "A.7"
  - "C.13"
  - "C.2.1"
  - "C.2.2a"
  - "C.29"
  - "E.10"
  - "E.17"
  - "E.17.0"
  - "E.17.2"
  - "E.18"
  - "E.24.PUB"
  - "E.7"
  - "F.9"
  - "F.9.1"
keywords:
---

### E.17.1:15 - Worked family shapes, not shipped catalogue values

#### E.17.1:15.1 - Hypothetical TEVB project binding

E.17.2 supplies an authoring template, not a repository-shipped family. To declare this family in catalogue L, bind all four variables and establish each referenced P. A later import may select just the positions needed.

- `r_functional -> P_functional`,
- `r_procedural -> P_procedural`,
- `r_allocation -> P_allocation`,
- `r_module -> P_module`.

Only after those are `U.ViewpointRef` values resolving to admitted P editions under L's effective scheme can the project's ordinary family designator retrieve a reusable local declaration. Another project with similarly spelled variables or labels has not imported this family unless it resolves the same L and references.

#### E.17.1:15.2 - Hypothetical governance and risk shape

A project may author a governance-oriented declaration with local reference variables such as:

- `r_risk -> P_risk`,
- `r_control -> P_control`,
- `r_compliance -> P_compliance`,
- `r_operations -> P_operations`.

This is an example of a possible declaration shape, not a current family. Each left-hand variable must be bound to a local `U.ViewpointRef`; each right-hand variable must be bound to one P independently admitted under E.17.0. L, `R_L`, and the family designator must exist before reusable import is claimed. Here the project proposes to keep these concerns distinct. Check which combinations the recurring review questions actually call for (§13.2).

#### E.17.1:15.3 - Hypothetical research-method shape

A project may likewise consider local variables `r_theory`, `r_experiment`, `r_inference`, `r_limitations`, and, where appropriate, `r_reproducibility`. This list teaches a candidate family shape only. Once the project has constituted L and declared the family with all positions bound, the inquiry author can import a subset. Resolve the retained references to their P editions. Identify the source and the omissions in the local subset declaration, leaving the source declaration intact (§§14.1–14.2).

#### E.17.1:15.4 - Cross-family description relation positions

A project may use one materialized local TEVB instance for its design family, another local governance family for program oversight, and another local publication-oriented family for publication faces and forms. `E.17.1` keeps these relation positions reviewable by preserving which catalogue and declaration each viewpoint came from and by preventing a final publication face or form from masquerading as the catalogue itself.

Suppose the pump project publishes two views labelled ‘operations’. The design view describes the order in which the pump is brought into service. The governance view identifies which office can authorize a date change under the project rule. Read the sequence in the design account and the rescheduling rule in the governance account or its cited source. Use each catalogue to recover the conventions for that account. To assess a proposed change, match the operation to be moved with the operation covered by the rule. Check which dates that office may change. Place the operation at the proposed time. Could its prerequisites be met by then? Can the participants and equipment still cover the affected work together within the required windows? Can each participant decide and act in time with what they will learn of the change? Check what the accounts establish and seek any missing durations or availability in the schedule and allocations. On a page presenting both views, cite the design declaration beside the sequence and the governance declaration beside the rescheduling rule.

