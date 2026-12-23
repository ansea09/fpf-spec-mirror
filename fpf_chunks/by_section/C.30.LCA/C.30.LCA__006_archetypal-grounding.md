---
chunk_kind: "child"
pattern_id: "C.30.LCA"
pattern_title: "Control Structure View Adequacy (LCA)"
section_id: "C.30.LCA:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.LCA/C.30.LCA__006_archetypal-grounding.md"
commit_sha: "760d0c01aff92ffc95d8926d197f55f120b5b4d2"
heading_path:
  - "C.30.LCA — Control Structure View Adequacy (LCA)"
  - "C.30.LCA:5 — Archetypal Grounding"
line_start: 79623
line_end: 79629
dependencies:
  - "A.10"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.3.3"
  - "B.2.5"
  - "B.3"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.LCA"
  - "C.30.STRAT"
  - "C.30.TFS-REL"
  - "C.32.LCA"
  - "E.17.0"
  - "E.18"
  - "E.18.2"
  - "G.6"
keywords:
  - "control-structure view"
  - "controller"
  - "feedback closure"
  - "layered control architecture"
  - "observer"
  - "plant"
  - "rate band"
  - "supervisor"
---

### C.30.LCA:5 - Archetypal Grounding

| Archetype | Without C.30.LCA | With C.30.LCA |
|---|---|---|
| System | A plant, controller, or supervisor diagram is treated as if the drawing itself established the controlled system's behavior. | The controlled system, controller, observer, planner, supervisor, boundaries, rate bands, control relations, and selected control structure remain separately recoverable. For a tank with a level sensor, “the shutdown controller samples once a second” states a timing condition. To establish shutdown before overflow, start from a reliable level reading and its uncertainty. Establish that the shutdown threshold will trigger action on the rising trajectories of concern and that the valve will stop inflow within the assumed interval, including sampling, command delay and valve travel. Compare the least free volume consistent with the reading with an upper bound on the increase in stored volume at any time from that reading through shutdown. The final volume alone can hide an earlier peak. Free volume strictly above the bound rules out overflow throughout that interval. |
| Episteme | A control-description publication is read as structure, `U.View`, or proof because it uses familiar control labels. | The description episteme has one selected-structure EntityOfConcern; it is a view only through E.17.0 conformance. Representation, publication, and proof-like claims stay separate. |

