---
chunk_kind: "child"
pattern_id: "E.14"
pattern_title: "Human-Centric Working-Model: Readable Claims and Recoverable Assurance"
section_id: "E.14:6"
section_title: "Archetypal Grounding (System and Episteme cases)"
source_path: "FPF-Spec.md"
output_path: "by_section/E.14/E.14__009_archetypal-grounding-system-and-episteme-cases.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "E.14 — Human-Centric Working-Model: Readable Claims and Recoverable Assurance"
  - "E.14:6 — Archetypal Grounding (System and Episteme cases)"
line_start: 130901
line_end: 130954
dependencies:
  - "B.3.5"
  - "C.13"
  - "C.2.3"
  - "E.10"
  - "E.7"
  - "E.8"
keywords:
---

### E.14:6 - Archetypal Grounding *(System and Episteme cases)*

#### E.14:6.1 - `U.System` — Working‑Model first, Constructive grounding available

* **Publication (Working‑Model).** Authors state structure using familiar relations (e.g., *Impeller* **ut\:ComponentOf** *Pump*; *Pump* **ut\:ComponentOf** *Skid*).

  A drawing can settle what the design prescribes. For an installed skid, establish the pump’s place in that skid. A sealed pump may have arrived assembled. Evidence of installation alone can leave the actual impeller unknown.
* **Assurance (downward grounding).** For each assertion covered by `B.3.5`, recover the relevant whole, its parts, the direct connections, assembly rule and reidentification rule. For the pump on the skid these may include fastenings and couplings. For the impeller use the pump’s own assembly evidence.

  Link each covered assertion through `tv:groundedBy` to one current C.2.1 `sum` trace reporting the relevant facts and declare `validationMode=axiomatic`.

  If another named current requirement calls for a construction account, follow its stated obligations instead of borrowing `B.3.5` automatically. The account remains below the Working-Model; order and time stay in their own relation families.
* **Reading result.** Readers see the Working-Model relations first. A construction account supports those claims; the relations retain their own definitions.

#### E.14:6.2 - `U.Episteme` - Working-Model first; Logical, Mapping, and exact empirical support as appropriate

* **Publication (Working-Model).** Does the inspection chart represent the measured vibration? The same curve could show a limit. Its legend may settle the intended meaning. For correspondence to actual measurements recover the series and how it was plotted. Peak and root mean square can differ even for the same channel, units and interval. Check the calculation used for the chart against the quantity the inspection rule calls for. To rely on the readings for a particular pump, also check which sensor was connected to that channel then and which pump it was measuring.
* **Assurance (downward grounding).** If interpretation alone suffices, stop there. Use Mapping for the channel names and Logical support for the rule relating chart values to readings where needed.

  When observation supplies the needed basis, retain the target claim, supported result, scope and temporal qualification required by the use.

  In this case the assurance question also asks which Work produced the observation and under which assignment: recover each required performer's A.13 basis, independently admit the Work and its enacted Method under A.15.1, then establish the exact Work-assignment attribution through F.6 and A.2.1.

  Cite any MethodDescription, local classification, participants or A.6.1 bindings and result-episteme identity consumed by that claim.

  Retain sufficient direct provenance, use A.10 when its source-to-use account needs explicit recovery or replay, and supply any current B.3 assurance claim.
* **Reading result.** Working-Model text remains the public form; the exact result and its support chain remain available underneath. The subject claim keeps its own meaning apart from the method, record, and time claims.

#### E.14:6.3 - Pump-vibration measurement: short recognition, exact assurance underneath

**Recognition text.** `Pump-37 vibration at 09:00 was 2.1 mm/s with stated uncertainty 0.2 mm/s under the current inspection method.` This answers a request for the stated reading at 09:00. If the reader must decide whether maintenance is due, find the applicable criterion, its operating conditions and how that criterion treats uncertainty. Look up how the inspection method defines the reported 0.2 mm/s before using it. A standard uncertainty alone supplies no hard bound on the error. Apply the decision rule to the reading under the observed conditions. If that leaves the maintenance question open, say which further observation or rule is needed. A decision about starting work also depends on the authority and other conditions required for that action.

**Assurance text.** Suppose we need empirical grounds for attributing the measurement to the station.

`Pump37InspectionPlan-E3`, admitted as a `U.WorkPlan`, had designated the intended measurement and selected `PumpVibrationMeasurementMethod-E2`, admitted as a `U.Method`; it cited `PumpVibrationProcedure-E5`, admitted as a `U.MethodDescription`, only for the setup and calibration claims used by the plan.

The measurement domain declares `PumpVibrationMeasurementAssignment` as the assignment species for this work. `RA-ConditionMonitoring-7-E4` is its occurrence, is held by `ConditionMonitoringSystem-7`, and covers the measurement interval.

During this run, the station checked its calibration, acquired the sensor indication and applied the specified coefficients. Its time-stamped acquisition and processing records connect those actions to `ConditionMonitoringSystem-7`, the pump and the interval. They support attributing `Pump37VibrationMeasurement-2026-07-31T0900` and its enactment of `PumpVibrationMeasurementMethod-E2` to the station under A.13 and A.15.1. For the claim that it performed this Work under the stated assignment, check F.6. To see why those records matter, imagine a display relaying the same value. You could report the reading without knowing who measured the vibration.

The applicable A.6.1 bindings identify `Pump-37`, the sensor indication, calibration coefficients, and returned measurement value. Classification of the System under `PumpVibrationMeasurementSystemRole` is a separate claim.

Use C.16 to characterize the domain-local measurement result by its exact Characteristic, Scale, unit, uncertainty, time stance, and interpretation basis. C.2.1 identifies `Pump37VibrationResult-E4`, the episteme that states that result.

A.10 path `Pump37MeasurementProvenancePath-E6` cites the calibration, Work, bindings, and source publications; B.3 assurance claim `Pump37MeasurementAssurance-E2` qualifies only the stated use and window. Neither provenance nor assurance is the measurement result.

No A.15.PROD claim is needed merely because the result episteme exists; open it when a separately current question concerns the Work's productive treatment, the episteme's identity inception, or satisfaction of a production-completion condition. The inception branch asks whether the exact measurement Work first constituted that episteme.

**What changes in practice.** A reader sees the usable statement first, can inspect the exact Work, result, and support chain when reliance matters, and uses the applicable maintenance-criterion, readiness, gate, or permission pattern if the next decision asks one of those different questions.

#### E.14:6.4 - Pattern lesson

The **Working-Model layer remains the canonical publication face** for authors and assurance readers. A direct claim outside an elected profile carries no E.14 assurance fields. When assurance is current, Mapping, Logical, Constructive, and Empirical support remain purpose-selected shoulders beneath the claim. They preserve a short recognition route while keeping the facts, Work, local results, provenance, assurance, and currentness consumed by that use recoverable through the patterns that define them.

