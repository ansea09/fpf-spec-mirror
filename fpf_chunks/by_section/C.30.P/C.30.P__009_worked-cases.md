---
chunk_kind: "child"
pattern_id: "C.30.P"
pattern_title: "Clarify Architecture and Structure Wording (Precision Restoration)"
section_id: "C.30.P:6"
section_title: "Worked cases"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.P/C.30.P__009_worked-cases.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.30.P — Clarify Architecture and Structure Wording (Precision Restoration)"
  - "C.30.P:6 — Worked cases"
line_start: 84568
line_end: 84585
dependencies:
  - "A.10"
  - "A.15"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.6.F"
  - "A.6.P"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.18"
  - "C.19"
  - "C.2.P"
  - "C.25"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.TFS-REL"
  - "C.32"
  - "C.32.CONWAY"
  - "C.32.FAIL"
  - "C.32.MLAO"
  - "E.10"
  - "E.10.ARCH"
  - "E.11"
  - "E.17"
  - "E.8"
  - "G.5"
keywords:
  - "architecture description"
  - "architecture wording"
  - "diagram"
  - "model"
  - "precision restoration"
  - "structural view"
  - "structure wording"
---

### C.30.P:6 - Worked cases

| Wording | Repair |
| --- | --- |
| "The architecture is the diagram." | Distinguish the arrangement the engineer must change from the drawing used to locate it. On a drawing of the cooling loop, the line from the pump to the header represents a connection. For a design question, match the drawing to the proposal or adopted design, unit and date at issue. To identify the adopted design, check which revision was approved. For a question about the installed plant, obtain a connection record valid at the time in question or inspect the line for a current decision. A change to the installed pipe can leave the drawing out of date. Apply `C.2.P` only while the source-publication distinction remains hidden, then `C.30` or `C.30.ASV` only if the architecture claim or structural view is recovered. |
| "`ArchitectureOf@PlantOps` is defined over structures S1 and S2 under context C." | Use `C.30` for that definition. For this installation, check the scope and whether the relation obtains for each structure separately (C.30 §4.1), unless S1 and S2 together form one selected A.22 structure for the claim. The suffix `@PlantOps` alone settles neither. |
| "This ADR changed the architecture." | Recover what took effect. An authorized decision adopting a design can settle which design the team must follow. To say that equipment or software was reconfigured, identify the changed relations in that installation. An organizational delegation can itself take effect through the decision when the governing rule gives it that force. State the supported change and date. Use `C.2.P` for unresolved publication wording, `C.32.PAD` for the project decision or `C.30` for the architecture relation. |
| "The flow graph proves the architecture is safe." | Take one path in the graph. Establish what passes from each participant to the next in the proposed or actual arrangement. Identify the loss the arrangement is meant to prevent. If a proof is offered, check how the graph represents its assumptions and whether they hold in the arrangement. For example, could two transfers treated as mutually exclusive occur together? Distinguish the graph, those flows, their contribution to the architecture and any proof or safety-assurance claim. Use `E.18.2` for the mathematical expression, `E.18` for the selected flow structure, `C.30.TFS-REL` for its bounded architecture-use record, `B.3` for assurance and the defining pattern for any separate proof, safety, or evidence claim; use `C.30` only for the grounded architecture claim or thin conditional architecture-description bridge, and `C.30.AD` when the full architecture-description mechanism is being used. |
| "The architecture score improved." | Recover whether the sentence means grounded architecture adequacy, selected-structure characteristic and scale score, pattern-quality coordinate, Q-bundle, benchmark result, gate threshold, or ordinary comparison. Use `C.16.P` while that meaning remains unresolved; an already clear score goes directly to its applicable measurement or evaluation rule. |
| "Functional architecture improved maintainability." | Recover hidden function wording through `A.6.F`, structural-view use through `C.30.ASV`, and the maintainability claim through `C.16.P`, `C.16.Q`, `C.25`, or its domain rule as needed. If improvement is attributed causally to the changed arrangement, use `C.28` for that further claim. |
| "The module layer supports the architecture." | Use `C.30.STRAT` if the source meaning of `layer` remains unclear. Use C.30.P only for the architecture or structure portion after recovery; use `A.6.M` only if a module-interface relation is recovered, `C.30.LCA` only if a control-layer relation is recovered, `C.2.P` if a publication-label or view-label distinction remains hidden, or `A.6.P` if a basedness, source-use, evidence, or reliance relation is being made; otherwise retain an ordinary source-label disposition. |

**Worked repair.** A review says, “The new module layer improved maintainability.” The available results report 80 seconds for revision R1 and 50 seconds for R2 on regression fixture F; the word *layer* merely labels the changed source grouping.

For the reported timing, one can write, “On fixture F, the reported regression-test runtime was 80 seconds for R1 and 50 seconds for R2.” For a claim about the contribution of the faster test, find out when the maintainer runs the test and which operation has to wait for it. Suppose both tests start together at the same point in each maintenance job and the other test still takes 90 seconds. If each result is available as soon as its test ends, the wait for both results remains 90 seconds in either revision. Check what else could advance or delay the next step. Check separately whether anyone spends less time on the work. For a claim about total maintenance time, a comparison of complete maintenance work under comparable conditions may already settle the question.

If the receiving task only needs that runtime comparison and its measurement basis is adequate, stop. If it needs a maintainability conclusion, establish how the measured runtime bears on that characteristic under `C.25` and the domain method; if it needs a causal conclusion, recover the additional intervention and comparison basis under `C.28`. If the grouping itself must be changed, recover its constituents and relations before using `A.22` or `C.30`. The stronger question selects the missing work; it does not invalidate the narrower measured result.

