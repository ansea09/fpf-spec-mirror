---
chunk_kind: "child"
pattern_id: "G.7"
pattern_title: "Cross‑Tradition Bridge Calibration Kit (BridgeMatrix → BridgeCards + BCT/Sentinels)"
section_id: "G.7:5"
section_title: "Archetypal Grounding (System / Episteme)"
source_path: "FPF-Spec.md"
output_path: "by_section/G.7/G.7__006_archetypal-grounding-system-episteme.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "G.7 — Cross‑Tradition Bridge Calibration Kit (BridgeMatrix → BridgeCards + BCT/Sentinels)"
  - "G.7:5 — Archetypal Grounding (System / Episteme)"
line_start: 162030
line_end: 162084
dependencies:
  - "A.21"
  - "B.3"
  - "C.18"
  - "C.19"
  - "C.21"
  - "C.23"
  - "C.3.3"
  - "E.10"
  - "E.18"
  - "F.17"
  - "F.3"
  - "F.7"
  - "F.9"
  - "G.10"
  - "G.11"
  - "G.12"
  - "G.2"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.9"
  - "G.Core"
keywords:
  - "BridgeCalibrationTable (BCT)"
  - "BridgeCard"
  - "BridgeSentinel"
  - "Congruence Level (CL/CL^k/CL^plane)"
  - "GateCrossing"
  - "PathSliceId"
  - "RSCRTriggerKindId"
  - "ReferencePlane"
  - "RegressionSet"
  - "SentinelSet"
  - "UTS"
  - "bridge calibration"
  - "loss notes"
  - "waivers"
  - "Φ(CL)/Ψ(CL^k)/Φ_plane policy pins"
---

### G.7:5 - Archetypal Grounding (System / Episteme)

**Row scopes and losses (§4.5).**

> The first four comparisons identify what to calibrate and where comparison stops. No calibration minimum is inferred. Each receiving use has a separate rule and loss tolerance.

1. **Preference‑learning objective (Method; RowScope = “training‑objective‑intent”).**
   *Compare* the training objective of `RLHF@Context‑A` separately with those of `DPO@Context‑B` and `IPO@Context‑C`.
   *Loss notes.* Choose one pair of responses to the same prompt and follow the preference judgement into each training rule. In the [formulations compared by Gheshlaghi Azar and colleagues, §§2–5](https://proceedings.mlr.press/v238/gheshlaghi-azar24a/gheshlaghi-azar24a.pdf), the RLHF procedure fits a reward model first. Direct preference optimization (DPO) uses a preference likelihood and identity preference optimization (IPO) uses a squared loss in its sampled training rule. Check how each accounts for uncertain preferences and how the reference policy affects the update. Suppose these are the only possible responses and all comparisons in the sample favour the same one. Keep those judgements fixed. Hold the reference policy fixed and vary the candidate policy. Both policies give each response positive probability. For each policy divide the probability of generating the preferred response by that of generating the other. Write `h = ln(candidate odds / reference odds)`. For fixed `τ > 0`, the DPO model assigns probability `1/(1 + exp(−τh))` to the event that a judge prefers the response that won in this sample. This probability increases with `h`, so its negative logarithm falls (Eq. 4). The sampled IPO loss `τ(h − 1/(2τ))²` is smallest at `h = 1/(2τ)` and rises beyond it (Algorithm 1 and §5.3.1). This comparison concerns the objectives. A fitted model can have further restrictions. Check separately what limits the fitted reward in RLHF. A shared preference for the same response leaves those differences open.
   *Proposed use:* a didactic comparison of objective intent. Its separate claim must limit the comparison to that intent and retain the listed differences; method eligibility and acceptance require their own rule.

2. **Robustness evaluation (Measurement; RowScope = “metric‑family‑intent”).**
   *Cells:* `Accuracy@IID` ↔ `Robustness@ShiftBench` (for example, a declared distribution-shift benchmark)
   *Loss notes:* shift taxonomy differs; comparability depends on pinned protocol editions and window selection; “robustness” is not a scalar substitute for accuracy.
   *Receiving question:* an archive recognizer scored 96 correct pages out of 100 clear pages. The curator asks about faded pages. The curator can cite 96/100 for these clear pages. To estimate faded-page performance, use observations on comparably faded pages or a supported estimate of how fading changes recognition under the same scoring rule.

3. **Quality‑Diversity archive comparability (Measurement; RowScope = “DescriptorMap‑only”).**
   *Compare* how the same descriptor is assigned to a cell in the `MAP‑Elites` grid, the `CVT‑MAP‑Elites` tessellation and the specified `CMA‑ME` archive. Establish the grid-to-tessellation and grid-to-archive mappings separately.
   *Loss notes:* discretisation vs centroidal tessellation. Recheck cell assignment after a distance change and retention after an insertion policy change.
   *Proposed use:* cross-reporting only the named descriptor-map relation under explicit edition pins and an affirmative bounded-use claim with passing reliance. Edition pins alone do not make the telemetry comparable.

4. **Open‑ended transfer semantics (Method; RowScope = “transfer‑rule intent”).**
   *Cells:* `POET-class transfer rule` ↔ `Enhanced-POET-class transfer rule`
   *Loss notes:* environment validity region differs; transfer timing and selection pressures differ; pinning transfer rule editions is mandatory for audit.
   *Receiving question:* one benchmark tests immediate transfer to a new puzzle. Another permits practice first. For immediate unassisted transfer check that the solver's first attempt on that puzzle was unassisted and used its state from before any practice or hint. For assisted transfer match the help to the intended use (C.22.1). A post-practice result alone answers only the question about performance after that allowance.

**Paired receiving case — Vehicle to TransportUnit.** Build a row from the two correspondences in [C.3.3 §9.1](https://fpf.tools/C.3.3:9.1). Keep the exact source and target kind declarations, scheme editions, `registryAPI v1.4` and selected time window. In row `VehicleTransportOrder`, record both established KindBridges. Every PassengerCar is a Vehicle. In the receiving catalogue every PassengerTransportUnit is a TransportUnit. A search by the broader category can include the narrower one in each catalogue. Battery-electric and combustion-only passenger cars both map to PassengerTransportUnit. That category also leaves the condition of a particular battery unknown. This combination of matching inclusion and collapsed subkinds fits the *medium* description in [C.3.3 §8.3](https://fpf.tools/C.3.3:8.3). This is the kind channel; an F.9 sense Bridge is added only if the receiving claim separately relies on one.

For a G.5 shortlist of independently admitted Methods for a transport review, suppose the applicability criterion asks only whether a search for transport units can include passenger transport units under that rule. It explicitly ignores propulsion. The row can support that narrow applicability comparison once the receiving use is admissible, the stated eligibility of the vehicles is established under the target classification rule, and the evidence supports reliance for this use. An existing classification can supply this ground when it covers those vehicles and this use. The Methods' other eligibility criteria remain applicable.

For a battery-health review whose Method-selection rule needs EV/battery information, the same correspondence fails that use because the required distinction is lost. A favourable CL value or a waiver cannot supply the battery premise. The correspondence and calibration can stay unchanged while these two use conclusions differ. If the task calls for the original test records, [which batches would cover the vehicles](https://fpf.tools/C.3.3:9.1)? A missing test still needs separate attention.

Use these two questions as a paired RegressionSet probe when this row is reused: check the inclusion of passenger transport units in the first and expose the missing battery information in the second. If either definition, its evidence or the receiving rule changes, check again which units qualify and what you can establish about the battery from these sources.

In [C.3.3 §9.3](https://fpf.tools/C.3.3:9.3), AdultPatient requires a minimum age of 18 and AdultPerson_Y a minimum of 21. Record the distinction lost when the only age information available is a pass on the lower threshold for the same date. If both 20 and 22 are possible at the target date, a waiver leaves the age test for 21 unresolved. An admitted lower bound of 22 settles it. Check any other target conditions separately.

**Choose pins for the actual use.** These cases apply the same conditions to a compact result and to the fuller kit:

| Use | What the result must retain |
| --- | --- |
| VehicleTransportOrder kind-only calibration | both C.3.3 kind relations, endpoints, assertions, the two class inclusions, basis for the qualitative rating in C.3.3 §8.3, battery-health loss, row/freshness and kit references; when no path is available a live sentinel identifies its scope by PatternScopeId. No sense Bridge, plane relation or loss policy follows from this row. |
| F.9 sense-only calibration | exact F.17 sense endpoints, BridgeCard with its claim mode, obtaining Bridge for actual reuse and any reported CL basis; add neither a kind correspondence nor a plane claim without its own basis. |
| Plane-only calibration | the independently governed plane relation, planes and calibration rule/basis; add a numerical loss policy only if that receiving model is used. Plane change alone supplies no F.9 Bridge. |
| A G.2 harvest with no crossing, or a suite contract reused on another entity of the same kind | ordinary source/edition and applicability information; no crossing pin set is instantiated merely from the harvest, entity change or a new declaration edition. |
| A use relying on both a sense and kind correspondence | both independently established relations and their receiving conditions; neither channel replaces the other. |
| A safety-assurance comparison using an F.9 calibration, a defined plane-loss model and an A.21 gate | the exact Bridge/Card and row, BCT/regression/freshness evidence, actual plane relation and model/policy pins, matching A.10/B.3 reliance and assurance grounds, and every required gate anchor. A required missing pin leaves that use unresolved; favourable calibration alone grants no permission. |

**System case:** *Cross-standard comparison of safety claims about one physical system.*
A team must compare a safety assurance claim across two regulatory Traditions (e.g., a “functional safety case” tradition and an “ML system testing” tradition) for the *same physical system scope*. Where the comparison relies on a correspondence between the different local meanings of “hazard”, “evidence carrier” or “pass criterion”, the team establishes the corresponding F.9 relations and uses G.7 to calibrate them. It records losses and any plane relation used in the comparison, then watches the affected uses so a protocol-edition change reopens their dependent claims under G.11.

Consider two local test rules for the same station and time window. Rule A asks whether pump P17 ran. Rule B requires P17 to run and the station to deliver the stipulated outlet flow. For the pump question, the reviewer can use a supported pass under B as evidence that A's condition held because B requires that very pump to run in that window. A pass under A leaves the station flow open. If a later B edition permits the standby pump to supply the flow while P17 is idle, its pass no longer settles the P17 question. Whether the receiving authority accepts this evidence remains governed by its own rule.

**Episteme case:** *Benchmark protocol pluralism.*
An archive researcher wants to compare transcription results from two evaluation Traditions. Both score each complete line as correct or incorrect and test the same 50 printed lines. The second protocol also tests 50 handwritten lines and reports only its combined total of 90 correct lines. Can the researcher use 90% as the result **on the printed lines**? The second result is consistent with 50 printed lines and 40 handwritten lines correct, or with 40 printed lines and all 50 handwritten lines correct. Under the second rule, at most 50 handwritten lines can be correct, so at least 40 printed lines are correct. The range 80%–100% settles a requirement of at least 80% under that rule. For comparison, first establish a common scoring rule. If the original rules agree, a first score below 80% settles the order. Within the range, recover enough information to distinguish the outcomes the question needs. The second printed-line count suffices. If the rules differ, check what carries over or rescore the relevant responses. For the mixed collection its published score is 90%. G.7 records the scope of each supported correspondence, the distinctions lost and the protocol editions used. Cite the BridgeCard for each F.9 relation. If a scoring rule changes, G.11 reopens its dependent uses.

