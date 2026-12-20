---
chunk_kind: "child"
pattern_id: "C.16"
pattern_title: "Measurement & Metrics Characterization (MM‑CHR)"
section_id: "C.16:8.3"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16/C.16__010_archetypal-grounding.md"
commit_sha: "2786c31a715796ffa75f147e62516624684f0c21"
heading_path:
  - "C.16 — Measurement & Metrics Characterization (MM‑CHR)"
  - "C.16:8.3 — Archetypal Grounding"
line_start: 62571
line_end: 62590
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

**Calibrated detector receiver.** Follow the gas-pressure reading from raw counts to an estimate for port P. What licenses the pressure estimate, and what more would a leak diagnosis require? The detector emits raw counts. Its processing yields an indication of `41.8 kPa`. The measurand is gas pressure at port P over the stated sampling window; Characteristic is Pressure; Scale is a ratio quantity scale; Unit is kPa. Measurement model `PressureModel-4` uses counts, reference offset, temperature, and calibration coefficients as inputs and pressure as output. Dated measurement work names its performer, detector, port, resources, bindings, calibration basis, and uncertainty propagation. The C.16 result attributes `41.8 kPa ± 0.6 kPa` to the measurand under that basis; one C.2.1 episteme states it. The raw counts, displayed indication, actual pressure, result episteme, a later leak diagnosis, and a pressure-limit verdict remain different objects.

**Internal-combustion-engine test bench.** One dated test-bench work occurrence binds the engine, dynamometer, fuel batch, ambient conditions, method, model, and calibration records. Torque, exhaust temperature, and emissions are three Characteristics with separate Scales and result epistemes; their input quantities, output quantities, covariance where relevant, and uncertainties remain separately recoverable. Aggregation work may later construct a declared performance summary, and evaluation work may apply an emissions criterion. Neither the summary nor the pass/fail verdict is the torque or emissions measurement result.

**Architecture coupling.** The measurement subject is the exact ordered module pair under a declared dependency census window, not either module alone. The Characteristic is Coupling on an ordinal Scale. The method description defines generic dependency classes; dated work binds the actual codebase edition and pair. The result episteme states the Level and basis. A later release decision may rely on it, but the dashboard tile and decision record do not establish the census work.

#### C.16:8.3.1 - A voltmeter changes the voltage it reads

A voltmeter of resistance Rm > 0 closes a circuit through a source of open-circuit voltage E and internal resistance Rs ≥ 0. It reads the terminal voltage V exactly. From the common current V/Rm we get E = V(1 + Rs/Rm). With equal resistances of 1 MΩ, 5 V at the terminals means 10 V open circuit.

If we know only that Rs is between 0.8 and 1.2 MΩ, the same indication gives 9 to 11 V. Repeating it under unchanged ideal conditions leaves that range. A [different load](https://fpf.tools/C.16.IR:5.1) gives a second equation. What must stay the same between readings? For an actual result include relevant uncertainties in indications, resistances and the model.

#### C.16:8.3.2 - Interpreting an assessment of independent performance

For a specified action, population, time and working conditions, let p be the fraction able to perform independently. Suppose an assessment gives a positive response with probability s for those able and f for the others. The expected positive fraction is q = s·p + f·(1 − p). If s = f it tells us nothing about p. With s = 0.9 and f = 0.1 an observed fraction 0.7 gives an estimate of 0.75, subject to sampling and calibration uncertainty.

**Now give a hint.** It may change the response rates, teach the way to do the work, or both. To estimate the fraction capable **before** the hint, [check which capability the rates refer to](https://fpf.tools/C.16.MR:5.2). A new attempt without help can show what someone does **now**. To find out who chose the method in the original attempt, [recover what each participant saw and did](https://fpf.tools/C.44:4.6).

