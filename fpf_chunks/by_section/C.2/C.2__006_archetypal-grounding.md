---
chunk_kind: "child"
pattern_id: "C.2"
pattern_title: "Epistemic holon composition (KD-CAL)"
section_id: "C.2:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2/C.2__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.2 — Epistemic holon composition (KD-CAL)"
  - "C.2:5 — Archetypal Grounding"
line_start: 58831
line_end: 58850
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

*What claim must hold here? Which premises do we need together? Which share a source? Where does each apply? Who established the connection, and on what grounds? What can we infer without a common measure of support? Which argument can I still make if a premise changes?*

**System case.** In a battery pack the pumps, sensors and controller form a thermal subsystem. Can it keep the cells within the specified temperature range during fast charge? “This pump, as a component of the cooling loop, delivered the required flow on the bench. To accept cooling of the pack, I still need the flow through the installed loop and the heat it removes under the specified charge conditions.” The installed flow path and operating conditions govern how much of that flow reaches the cells, and the heat-flow model connects heat removal to cell temperature over the fast-charge operating envelope. A validated bound for these conditions could settle the question directly. The model describes the pack. When the installed loop operates, coolant carries heat away from the cells. A.1, A.14, A.22 and A.3.4 govern the system account, B.1.6 its resource totals and C.16 its measurements. Use C.29.BB with the physical law for a heat balance.

**Which reports will the next team need?** Suppose five reports establish the bound directly for particular charging settings. The next team can retrieve only the ones we keep. Initially at most one report can be withdrawn. The team learns of any withdrawal before choosing. They must then present one valid report for whichever setting is requested.

* A covers low and medium. B covers medium and high. C, D and E cover low, high and medium respectively.
* Low forces us to keep A and C. High requires B and D. At medium A and B already give two choices. We can omit E ([C.29.1 §4.4.2](https://fpf.tools/C.29.1:4.4.2)).
* Now allow a calibration fault invalidating A and B together as an alternative to a single withdrawal. The team still learns which reports became invalid. Keep E too. It could be the only valid report for medium. The argument from installed flow could still settle the temperature question. A request for the report still needs the report. If the same fault could hide the loss, first find a report known to hold across the possibilities the team cannot distinguish (C.40.OP §4.4.1).

**Now suppose the next team can still check a calibration.** They have kept A through D. C and D are confirmed. A and B each depend on approval of the same calibration. No further withdrawals are possible. The team must say whether it holds a valid report for a setting to be named later and supply one if so. Low and high are covered. Only medium needs a check. One verdict on that calibration settles both reports. If A and B instead depend on separate calibrations and all outcomes are possible, either approval suffices but one refusal leaves the other decisive. Secure both answers if you have to ask in advance. A confirmed E would save both inquiries (C.29.1 §4.4.2). A new trial could support the temperature claim. Check whether the recipient may accept a new report.

**Episteme case.** A water authority asks about mean summer air temperature in its river basin in 2041–2060 under a specified forcing scenario. In this climate projection the basin’s climate is the EntityOfConcern. The equations and parameterisations supply claims about it. The reference scheme fixes the basin boundary, aggregation period and meaning of the reported temperature. A separate `U.ClaimScope` states the scenario, resolution and assumptions of the projection. Specify the historical forcings for each hindcast. Any empirical-grounding occurrence names the grounding holon and covered claim subgraph separately. Can the authority get the basin mean from the table? Trace a column to the temperature in the equations and find out how the values were averaged. For an area mean, find how much of each cell lies in the basin. Check whether the cell’s reported mean applies to that portion, or estimate its mean separately on stated grounds. Multiply each applicable mean by its share of the basin area and add the products. Check that the pieces cover the basin once and that the summer periods and time weights agree. With only unweighted totals for unequal areas, check whether the model determines the missing contributions. If they still matter, seek the underlying values or a justified estimate. When composing radiation, cloud, and ocean-mixing contributions, identify which assumptions the projection requires and what each hindcast tests. Shared models or data do not establish independent confirmation. An aggregate R needs the domain quantity and dependency model; otherwise retain the separate tests, assumptions, scope limits, and any disagreements. F describes the required expression properties of the essential constituents and their connections, including the interpretation of the coupled equations.

**Selecting or combining.** Selecting the stronger of two comparable arguments can identify one argument to present. It leaves their combined support to be established under §4.3.

**Changing notation (§4.1).** Suppose a translation makes some variables explicit but drops a required type invariant. Do the remaining rules together still entail it? If they do not, identify the loss. The translation falls below CL 3 for type-structure substitution. Check separately which proofs still go through without the invariant. A claim of correspondence between fields needs grounds for the mapping, and a more explicit notation alone supplies no empirical gain.

