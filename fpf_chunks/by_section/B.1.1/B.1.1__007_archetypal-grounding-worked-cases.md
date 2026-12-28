---
chunk_kind: "child"
pattern_id: "B.1.1"
pattern_title: "Dependency Structure and Relation Grounding"
section_id: "B.1.1:5"
section_title: "Archetypal Grounding (Worked Cases)"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.1/B.1.1__007_archetypal-grounding-worked-cases.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "B.1.1 — Dependency Structure and Relation Grounding"
  - "B.1.1:5 — Archetypal Grounding (Worked Cases)"
line_start: 46727
line_end: 46748
dependencies:
  - "A.1"
  - "A.10"
  - "A.14"
  - "A.15.1"
  - "A.22"
  - "B.1"
  - "B.1.4"
  - "B.3.5"
  - "C.13"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.AD.BA"
keywords:
---

### B.1.1:5 - Archetypal Grounding (Worked Cases)

#### B.1.1:5.1 - Plant Supplier

Source graph: `PowerGrid -> Plant`.

Treating PowerGrid as an electricity supplier to Plant identifies the supply crossing. To include it in the component inventory we also need evidence about this plant’s composition. Test a separate part-whole claim under the chosen whole's identity and parthood rules; an independently admitted internal power subsystem can be both a supplier and a part.

#### B.1.1:5.2 - Digital Twin

Source graph: `DigitalTwin -> Turbine`.

Suppose the edge means “represents.” The maintenance planner can follow it from this model to the turbine it describes. For a list of replaceable turbine parts, follow the installation and assembly records for that turbine. A model of its rotor can help locate the rotor’s item number.

#### B.1.1:5.3 - Work Plan And Work Occurrence

Source graph: `Prep -> Weld -> Paint`.

The shop foreman needs to know whether this bracket can go to paint. In the routing sheet the arrow means that welding must precede painting. Suppose the route releases the bracket to paint on completion of welding and accepts the welder’s entry as confirmation. With that entry for this bracket the foreman can send it on. In an execution view, link the dated entries to the work they report.

**Change the route.** Suppose the welding station also translates the job's colour code into a mixing recipe. A supplier now delivers welded brackets with the code alone. The shop no longer has its welding station. The shop can translate between two recipe formats in either direction. Suppose these conversions are all it has. Can it start mixing? Neither conversion gives it the first recipe. Secure a recipe for this job or a way to derive it from the code. A supplied recipe can cover today's order. A translation from codes can serve new orders throughout its range.

