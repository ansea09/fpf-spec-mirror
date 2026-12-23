---
chunk_kind: "child"
pattern_id: "A.21"
pattern_title: "Gate Decisions from Independent Check Results"
section_id: "A.21:7"
section_title: "Check the ordinary gate decision"
source_path: "FPF-Spec.md"
output_path: "by_section/A.21/A.21__009_check-the-ordinary-gate-decision.md"
commit_sha: "2518c6d3d0081f00da7bdc01c1570fdb1a088792"
heading_path:
  - "A.21 — Gate Decisions from Independent Check Results"
  - "A.21:7 — Check the ordinary gate decision"
line_start: 42944
line_end: 42964
dependencies:
  - "A.10"
  - "A.15.5"
  - "A.2"
  - "A.2.1"
  - "A.2.6"
  - "A.20"
  - "B.3"
  - "C.3.2"
  - "E.17"
  - "E.18"
  - "F.17"
  - "F.19"
  - "F.6"
  - "F.9"
  - "G.11"
  - "G.6"
keywords:
---

### A.21:7 - Check the ordinary gate decision

1. **Decision.** Name the gate, the action or transition being decided, its scope, and its time window.
2. **Applicable rule.** Point to the profile rule and edition that apply to this gate and subject. Recover its required checks, mappings, consequences, scope and window, and any authority the rule itself requires.
3. **Checks.** For each check, identify the subject, criterion and edition, case, requirement, mapping rule and any available source result. State the evaluation status on its grounds. Use performer, authority and independence grounds where the profile requires them.
4. **Required set.** Keep each required check visible, including a missing result, a known `notRun`, `unknown`, error or failure.
5. **Worst result wins.** Use §4.5 to decide whether the established mappings already settle the value. A required check with a missing result or a known `notRun` cannot support `pass`. Keep any outstanding work and any separate conditions on action visible.
6. **Next action.** State what `pass`, `degrade`, `block`, or `abstain` means for this action, check the proposed action against all remaining restrictions (§4.5), and state when to decide again. If the conclusion authorizes a wider operation, give the rule and conditions that carry the gate result to it.
7. **Boundary.** Do not turn the decision into work-entry readiness or performed Work, and add no crossing, Bridge, publication, or assurance claim that is absent.

#### A.21:7.1 - Triggered additions

| Current use | Add | Pattern |
| --- | --- | --- |
| Launch decision | Prospective work-entry claim and only the checks selected by the applicable profile | `A.15.5`, `E.18`, and the pattern defining each check |
| Structural crossing | Changed-binding and crossing facts; SquareLaw only when its crossing rule applies | `E.18` |
| Semantic correspondence | Separate Bridge and bounded-use claim; optional evidence or publication apparatus only when used | `F.9`, `F.17`; `E.17` for a source-backed reader face, `E.24.PUB` for publication occurrence, form, carrier, and availability |
| Publication | Form, carrier, publication occurrence, and the minimum decision refs | `E.24.PUB`; `E.17` when a source-backed reader face is needed |
| Evidence, safety, regulation, or assurance | Source result and its evidence or assurance relation | `A.10`, `B.3`, or the applicable domain pattern |
| Reuse or replay | Equivalence witness when claiming reuse, cache, or stability over an interval; optional decision log for audit, history, or replay | §4.10; `G.6` when a citable provenance path is needed, `G.11` when currentness or refresh is at issue, and `E.24.PUB` when published |

