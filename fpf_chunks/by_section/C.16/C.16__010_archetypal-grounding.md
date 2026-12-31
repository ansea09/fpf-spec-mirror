---
chunk_kind: "child"
pattern_id: "C.16"
pattern_title: "Measurement & Metrics Characterization (MM‑CHR)"
section_id: "C.16:8.3"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16/C.16__010_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.16 — Measurement & Metrics Characterization (MM‑CHR)"
  - "C.16:8.3 — Archetypal Grounding"
line_start: 66568
line_end: 66591
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.6.1"
  - "B.1.6"
  - "B.3"
  - "C.11"
  - "C.16.P"
  - "C.2.1"
  - "C.28"
  - "C.29"
  - "G.11"
  - "G.4"
  - "G.6"
keywords:
  - "C.2.1 result episteme"
  - "Characteristic"
  - "Level/Coordinate"
  - "Scale"
  - "Scale order"
  - "Unit"
  - "actual bindings"
  - "bounded later use"
  - "calibration"
  - "comparability"
  - "dated measurement work"
  - "indication-producing procedure"
  - "input/output quantities"
  - "measurand"
  - "measurement result"
  - "measurement subject"
  - "measurement-model construction"
  - "method"
  - "model"
  - "provenance"
  - "uncertainty"
---

### C.16:8.3 - Archetypal Grounding

**Calibrated detector receiver.** The target is mean absolute gas pressure at port P over a specified window. `PressureModel-4` converts detector counts using reference offset, temperature and calibration coefficients. The calibrated display incorporates these corrections and averaging. It reads `41.8 kPa` on the ratio scale for Pressure. The dated measurement account identifies the performer, detector, port, resources, input bindings, calibration and uncertainty propagation. Suppose these establish an error bound of `0.6 kPa` under the measurement conditions. A C.2.1 episteme reports the estimate and bound. Suppose the result becomes available at noon for the preceding hour, and reaches the operator ten minutes later. The time of receipt does not tell us the pressure at that instant (§5.2). To diagnose a leak, also distinguish pressure changes due to other causes.

**Which limit does this settle (§5.1)?** Check the local valve exactly when the hourly mean at P exceeds 43 kPa. We can skip that check. The mean is at most 42.4 kPa. Could the pressure have exceeded 43 kPa somewhere in the vessel during the hour? Even the pressure at P could have been 41.8 throughout, or 40.8 for half the hour and 42.8 for the other half. Both fit the same mean. So would 43.8 for a third of the hour and 40.8 for the other two thirds. The display leaves other ports open as well.

Suppose a separate analysis establishes that pressure at every location throughout this hour stayed within 0.5 kPa of the true hourly mean at P. Now the peak is at most 42.9 kPa and at least 41.2 kPa, since it cannot be less than the mean at P. This settles the 43 kPa vessel limit. For a peak estimate within 0.1 kPa, could two compatible peaks still be more than 0.2 kPa apart? Even two constant pressures of 41.8 and 42.2 would show that they could if all errors within the bound are possible.

**Internal-combustion-engine test bench.** One dated test-bench work occurrence binds the engine, dynamometer, fuel batch, ambient conditions, method, model, and calibration records. Torque, exhaust temperature, and emissions are three Characteristics with separate Scales and result epistemes; their input quantities, output quantities, covariance where relevant, and uncertainties remain separately recoverable. Aggregation work may later construct a declared performance summary, and evaluation work may apply an emissions criterion. Neither the summary nor the pass/fail verdict is the torque or emissions measurement result. A higher exhaust temperature means hotter. Whether that is preferable requires other grounds (§5.2).

**Architecture coupling.** The measurement subject is the exact ordered module pair under a declared dependency census window, not either module alone. The Characteristic is Coupling on an ordinal Scale. The method description defines generic dependency classes; the assessor checks which dependencies the census can detect in this edition and follows each reported link to the modules, direction and type of use it stands for. A declaration can remain after the last call has been removed. Check whether the measurement specification counts declarations, calls or both, and how it assigns the Level. The dated work binds the actual codebase edition and pair. The result episteme states the Level and basis. A later release decision may rely on it, but the dashboard tile and decision record do not establish the census work.

#### C.16:8.3.1 - A voltmeter changes the voltage it reads

A voltmeter of resistance Rm > 0 closes a circuit through a source of open-circuit voltage E and internal resistance Rs ≥ 0. It reads the terminal voltage V exactly. From the common current V/Rm we get E = V(1 + Rs/Rm). With equal resistances of 1 MΩ, 5 V at the terminals means 10 V open circuit.

If we know only that Rs is between 0.8 and 1.2 MΩ, the same indication gives 9 to 11 V. Repeating it under unchanged ideal conditions leaves that range. A [different load](https://fpf.tools/C.16.IR:5.1) gives a second equation. What must stay the same between readings? For an actual result include relevant uncertainties in indications, resistances and the model.

#### C.16:8.3.2 - Interpreting an assessment of independent performance

For a specified action, population, time and working conditions, let p be the fraction able to perform independently. Suppose an assessment gives a positive response with probability s for those able and f for the others. The expected positive fraction is q = s·p + f·(1 − p). If s = f, q leaves p open. Otherwise p = (q − f)/(s − f). To estimate p from observations, justify using their fraction to estimate q and applying these rates to this population. With s = 0.9 and f = 0.1 an observed fraction of 0.7 then gives 0.75, subject to sampling and calibration uncertainty.

**Now give a hint.** It may change the response rates, teach the way to do the work, or both. To estimate the fraction capable **before** the hint, [check which capability the rates refer to](https://fpf.tools/C.16.MR:5.2). A new attempt without help can show what someone does **now**. To find out who chose the method in the original attempt, [recover what each participant saw and did](https://fpf.tools/C.44:4.6).

