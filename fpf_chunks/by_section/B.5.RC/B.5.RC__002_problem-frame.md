---
chunk_kind: "child"
pattern_id: "B.5.RC"
pattern_title: "Recover a Construction from Its Description"
section_id: "B.5.RC:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.RC/B.5.RC__002_problem-frame.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "B.5.RC — Recover a Construction from Its Description"
  - "B.5.RC:1 — Problem frame"
line_start: 54055
line_end: 54064
dependencies:
  - "A.6.3.RT"
  - "B.5"
  - "B.5.RA"
  - "C.29.1"
  - "C.29.2"
  - "C.39"
keywords:
---

### B.5.RC:1 - Problem frame

Use this pattern when a description points to a result you need, but you cannot recover how to obtain it from what is available. You may be reading a mathematical construction, an assembly method or a way to transform data. The difficulty is in the connection between starting material, allowed operations and the required result.

Here, a **construction** is a way of obtaining an object by applying operations to given objects. In a mathematical construction, those operations form mathematical objects. In an assembly method, they may produce a design or a physical assembly; identify which result the description promises. The relevant practice supplies the operations and their application conditions.

**First useful move.** What must the recipient be able to use? Find where the description first takes that result for granted. Go back to the last point where it was missing. What changed between those two points, and which operation could make that change?

This method needs access to the description and enough subject knowledge to interpret its objects and rules. Use an adequate known construction. If you must invent a method, start from the first effect the missing operation must supply ([C.39.INV §4](https://fpf.tools/C.39.INV:4)).

