---
chunk_kind: "child"
pattern_id: "E.10.D1"
pattern_title: "Recovering What “Context” Means in Use"
section_id: "E.10.D1:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.10.D1/E.10.D1__006_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "E.10.D1 — Recovering What “Context” Means in Use"
  - "E.10.D1:5 — Archetypal Grounding"
line_start: 127238
line_end: 127251
dependencies:
  - "A.1.1"
  - "A.2.6"
  - "C.30"
  - "E.10"
  - "E.10.ARCH"
  - "E.17.0"
  - "F.0.1"
  - "F.17"
  - "F.19"
  - "F.9"
keywords:
  - "architecture"
  - "claim scope"
  - "context wording"
  - "environment"
  - "model use"
  - "positive wording repair"
  - "source-local meaning"
  - "viewpoint"
  - "working situation"
---

### E.10.D1:5 - Archetypal Grounding

**Source-local meaning.** A draft says, “In the maintenance context, *service* includes scheduled inspection.” The author finds an existing `F.0.1` result for the current `MaintenanceGuide-2026` edition: its exact F.17 cell says that *service* includes scheduled inspection, and its `LocalSenseBasisRelation` names the supporting claim episteme. That result is adequate for this sentence, so the author reuses it and writes, “In `MaintenanceGuide-2026`, *service* includes scheduled inspection,” with a citation to the cell.

If the source-local meaning were still unclear, the author would apply `F.0.1` first. `F.1`, `F.9`, and `F.0.2` remain closed unless source selection, a cross-local relation, or comparison of several source ontologies becomes a live question.

**Model-use decision.** A note says, “The controller change stays inside the press-control context.” Does `PressControlModel-5` still apply to `Press-3`? For a proposed change, check the design. For a claim about the installed press, check the actual configuration and settings on the equipment or in records that cover the period at issue. Compare them and the proposed use with the model’s conditions across the required scope. Violation of any required limit defeats applicability for that scope. If one setting could fall on either side of its limit, leave the decision open unless other evidence settles it. State the supported `ModelApplicabilityRelation` where the conditions hold.

If release review depends jointly on model applicability, actual assigned-Work use, fixed-content coherence, applied constraints, and one selection-use frame, the engineer selects their A.1.1 `BoundedModelUseStructure`. The word *context* does not decide between those branches.

**Claim boundary.** A review says, “The comparison is valid in this context.” Name the compared bearers, comparison basis, applicability conditions, evidence basis, and intended use. When those conditions and the calculation settle the question, stop. If the receiving rule requires A.2.6 scope membership, identify the required scope and slice and apply its guard; retain any qualification window required by that use. Suppose the model above applies to the proposed controller change in the design for Press-3. What warrants using it for the same comparison on the installed press? Trace the settings on which it depends to the actual configuration for the period in question. An unchanged design alone leaves that use open.

**Ordinary non-use.** A source quotation says, “Context mapping is collaborative.” If the current claim is only that the source uses this phrase, keep the quotation and cite the source. Open A.1.1, F.9, or another branch only when the receiving text relies on a model-use structure, semantic relation, or other recovered content.

