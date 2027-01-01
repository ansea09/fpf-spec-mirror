---
chunk_kind: "child"
pattern_id: "E.8.ECSPF"
pattern_title: "Author an FPF Pattern from an Accepted Evaluation CharacteristicSpace Specification"
section_id: "E.8.ECSPF:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.8.ECSPF/E.8.ECSPF__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.8.ECSPF — Author an FPF Pattern from an Accepted Evaluation CharacteristicSpace Specification"
  - "E.8.ECSPF:5 — Archetypal Grounding"
line_start: 124176
line_end: 124221
dependencies:
  - "A.19.ECS"
  - "C.25"
  - "E.2.DA"
  - "E.21"
  - "E.22"
  - "E.23"
  - "E.8"
  - "E.9.DA"
  - "F.18"
  - "F.19"
keywords:
---

### E.8.ECSPF:5 - Archetypal Grounding

Guidance based on an evaluation `CharacteristicSpace` becomes reusable in FPF only when a practitioner can recognize the evaluated object and use before reading the coordinate table. The publication form must teach practitioners how to carry out the evaluation. A list of values alone is insufficient. The following slice shows the author's move from an accepted specification to practitioner-facing content.

**Accepted specification.** An author has an accepted `EvaluationCharacteristicSpaceSpec` for recurring evaluations of field-service handover instructions across projects. It has been selected for durable FPF publication. Each evaluation concerns one version of one instruction. For each revision, check that the specification still applies and establish the values for that version.

| Accepted value | Selected content |
|---|---|
| Evaluated object and use | One field-service handover instruction version, judged for readiness for a supervised first use. |
| Working reader and qualification window | A maintenance lead who did not author the instruction; the result remains qualified only while the named equipment configuration and safety-procedure edition remain unchanged. |
| Discriminating cases | A usable handover instruction; an instruction of the same kind that hides its stop condition; and a spare-parts catalogue, which is outside the evaluated object kind. Before invoking the evaluation, redirect an item of another kind to the appropriate evaluation. If the instruction evaluation has already been invoked for that item, identify the mismatch and mark both instruction coordinates inapplicable. |
| `FirstMoveRecoverability` | `0` when the lead cannot identify the first move in the trial. `1` when it is identifiable but the lead needs help beyond the instruction to state or perform it, or can complete only part of that task. `2` when the lead states and carries out the first move from the instruction without needing further help with that task. Keep the required supervision. If someone supplies the answer before the lead can try, that observation alone cannot establish whether the lead needed help. |
| `HazardBoundaryVisibility` | Judge the instruction and the guidance it cites and makes available for this use. `0` when no usable stop or escalation condition is recoverable from these materials. `1` when it can be recovered only from that cited guidance or from a passage placed after the first move. `2` when the instruction itself gives the applicable condition before the first move and says when to stop or escalate. |
| Evidence and missingness | For visibility, locate the applicable condition in the instruction and available cited guidance and compare its position with the first move. For first-move performance, observe one cold-reader trial. Cite the passages used for each value and any relevant trial evidence. Use a configuration in which the supervised first move can be observed under the applicable safety conditions. If the move may not be attempted, record the execution evidence as missing. An observed difficulty can warrant a low value. An unobserved required performance leaves the judgement dependent on it open. |
| Result and trade-off | Each row contains coordinate, value, adjacent-value rationale, evidence locus, and missingness. Improving first-move wording must not hide or weaken the hazard boundary. |
| Status and stop | Return `ready for supervised use` when the current text establishes `2` for visibility and the required trial establishes `2` for first-move performance. A demonstrated value below `2` warrants `repair`, including when the other value is missing. If the available evidence establishes no value below `2` and a required observation is missing, withhold the readiness decision until admissible evidence is available. Reopen after an equipment-configuration or safety-procedure change. |

**Corresponding recognition lines in the authored pattern.**

> Use this pattern when you must decide whether a field-service handover instruction is ready for a supervised first use by a maintenance lead who did not write it. Use it only for the named equipment configuration and safety-procedure edition. Locate the applicable stop or escalation condition. If the instruction itself fails to say before the first move when to stop or escalate, it already needs repair. For the performance assessment, give the lead the current instruction under the required supervision. If unprompted recognition is also at issue, observe what the lead notices and chooses before mentioning the move or condition. If you have to intervene, say what remains unknown about independent recognition. Ask the lead to identify the first move. Ask about the stop condition separately if assessing its recognition. Observe performance only when permitted. Record help, what the lead identified and where they found it. A spare-parts catalogue is outside this evaluation.

These lines carry the selected object kind, use, reader, qualification window, first move, and wrong-kind boundary. The citation “see `A.19.ECS`” alone would not convey them.

**Minimal Solution and result form.** The pattern then tells the practitioner to use the current instruction version, derive visibility from the text, judge first-move performance from the required cold-reader trial, and record both results or the missing evidence. A visibility value below `2` settles the need for repair even when performance is still unknown. For example:

| Coordinate | Value | Adjacent-value rationale | Evidence locus | Missingness |
|---|---:|---|---|---|
| `FirstMoveRecoverability` | `2` | Under supervision, the lead both named and carried out the move from the instruction without further help. A need for help with either would lower the value. | Opening instruction and both observations in the supervised trial. | checked |
| `HazardBoundaryVisibility` | `1` | The condition can be recovered only from the cited guidance, which is available for this use. | The instruction points to the safety reference after the first action. Only that reference states the boundary. | checked |

The result is `repair` because one coordinate is below the declared ready value. The revised instruction puts the stop condition before the first move and states when to stop or escalate. In a cold supervised trial, a lead who did not write the instruction states the first move from it, identifies why the condition permits proceeding and carries out that move without help beyond the required supervision. The instruction establishes visibility at `2`. The lead’s performance establishes first-move recoverability at `2`. This meets the stated readiness rule. Record recognition of the stop separately. A lead can miss a visible warning. If recognising it is required for readiness, revise the specification under A.19.ECS before relying on that verdict.

A simple `A.10` citation is enough to locate the evidence-use discipline for this ordinary case; identify the assertion or `ClaimGraph` only if later interpretation or reuse depends on its identity.

**Near miss, proxy improvement.** For a separate comparison, apply the same scale to both versions under the same qualification conditions. In the longer version the instruction gives the applicable stop condition and says when to stop or escalate before the first move. A lead in a cold supervised trial identifies the move but needs additional help to perform it. The two values are `1` and `2`. A different lead with comparable preparation, seeing only the shorter version in a separate cold trial, states and performs the first move from it under supervision without further help. This establishes `FirstMoveRecoverability` at `2` for that trial. It leaves the cause of the difference open. The editor removed the only statement of the stop condition and its reference, so `HazardBoundaryVisibility` is `0`. Finding the shorter sentence alone would leave performance untested.

The author must not add or average those ordinal values and call the rewrite better. The protected safety trade-off has been lost, so the pattern returns `repair` and the accepted specification must be reopened if its current status rule would reward that rewrite.

**Pattern-quality evaluation.** `E.21` is an evaluation for one FPF pattern version. Its publication form must still open with the working question "is this pattern good enough for the declared use?" before showing coordinates such as first-action recoverability, boundary fit, and SoTA binding.

**Local rubric.** A project team defines a temporary rubric for choosing a meeting room. The `A.19.ECS` specification may be adequate locally, but no durable FPF pattern is needed because the evaluated object kind and use do not recur across FPF practice.

**Object-kind boundary.** The equipment mentioned in this handover can be in working order while the instruction omits a necessary stop. Consider an inspection report that records only the condition of the equipment. Use it for what it establishes about that condition. It gives no handover instruction to evaluate. If the handover evaluation has already been invoked for this report, state that the item is an inspection report. Mark both instruction coordinates inapplicable. A low score would describe a shortcoming of an instruction. A missing observation would leave a question about an actual instruction open. Here neither question applies. To judge the report itself, select an evaluation for reports.

The pattern publication form must show that boundary before readers try to use the coordinate table.

