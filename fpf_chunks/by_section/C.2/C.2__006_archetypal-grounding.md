---
chunk_kind: "child"
pattern_id: "C.2"
pattern_title: "Epistemic holon composition (KD-CAL)"
section_id: "C.2:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2/C.2__006_archetypal-grounding.md"
commit_sha: "0ddb71c2e35f03633dfeccb6be32635bbc7c81ad"
heading_path:
  - "C.2 — Epistemic holon composition (KD-CAL)"
  - "C.2:5 — Archetypal Grounding"
line_start: 53566
line_end: 53573
dependencies:
  - "A.1"
  - "A.10"
  - "A.6.3.RT"
  - "A.6.3.RT.OE"
  - "B.3"
  - "C.2.1"
  - "C.29"
  - "E.17"
  - "E.17.0"
  - "E.24.PUB"
  - "U.Episteme"
  - "U.View"
keywords:
  - "ClaimScope"
  - "Congruence Level"
  - "F-G-R"
  - "Formality"
  - "KD-CAL"
  - "Reliability"
  - "assurance"
  - "epistemic holon composition"
  - "evidence"
  - "knowledge"
  - "provenance"
  - "trust"
---

### C.2:5 - Archetypal Grounding

**Composition rule.** *Compose knowledge by Γ_epist with explicit support roles, dependence, scope, input meanings and any scales used. Use the receiving model for any R calculation; where no common model is justified, retain a bounded synthesis with its separate support and limitations. Identify the episteme by claim content, EntityOfConcern, and effective reference scheme; keep empirical grounding, edition, viewpoint selection, view conformance, representation, publication form, publication occurrence, and carrier in their own direct relations.*

**System case.** In a battery pack the pumps, sensors and controller form a thermal subsystem. The design team uses a heat-flow model and a fast-charge operating envelope to decide whether the subsystem can keep the cells within the specified temperature range. “This pump, as a component of the cooling loop, delivered the required flow on the bench. To accept cooling of the pack, I still need the flow through the installed loop and the heat it removes under the specified charge conditions.” To combine the sources for that decision, trace each premise. The bench report establishes a test result for the pump. The installed flow path and operating conditions govern how much of that flow reaches the cells, and the heat-flow model connects the resulting heat removal to the cells’ temperature under fast charge. A validated bound on that temperature under the specified conditions could also settle the decision directly. The model describes the pack. When the installed loop operates, coolant carries heat away from the cells. A.1, A.14, A.22 and A.3.4 govern the system account, B.1.6 its resource balance and C.16 its measurements.

**Episteme case.** A water authority asks about mean summer air temperature in its river basin in 2041–2060 under a specified forcing scenario. In this climate projection the basin’s climate is the EntityOfConcern. The equations and parameterisations supply claims about it. The reference scheme fixes the basin boundary, aggregation period and meaning of the reported temperature. A separate `U.ClaimScope` names historical forcings, resolution, and assumptions. Any empirical-grounding occurrence names the grounding holon and covered claim subgraph separately. Its representation may include domain equations and a tabular schema; reasoning between them uses their correspondence and any preservation limits. When composing radiation, cloud, and ocean-mixing contributions, identify which assumptions the projection requires and what each hindcast tests. Shared models or data do not establish independent confirmation. An aggregate R needs the domain quantity and dependency model; otherwise retain the separate tests, assumptions, scope limits, and any disagreements. F describes the required expression properties of the essential constituents and their connections, including the interpretation of the coupled equations.

