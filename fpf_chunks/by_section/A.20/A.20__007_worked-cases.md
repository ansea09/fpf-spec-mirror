---
chunk_kind: "child"
pattern_id: "A.20"
pattern_title: "Constraint Validity for Transformation Steps"
section_id: "A.20:5"
section_title: "Worked cases"
source_path: "FPF-Spec.md"
output_path: "by_section/A.20/A.20__007_worked-cases.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.20 — Constraint Validity for Transformation Steps"
  - "A.20:5 — Worked cases"
line_start: 45700
line_end: 45713
dependencies:
  - "A.10"
  - "A.15"
  - "A.21"
  - "A.6.1"
  - "A.6.4"
  - "B.3"
  - "C.2.1"
  - "C.27"
  - "E.17"
  - "E.18"
  - "E.20"
  - "F.9"
  - "G.11"
keywords:
---

### A.20:5 - Worked cases

#### A.20:5.1 - Satisfied unit-conversion constraint

For the numerical Celsius input `c` and numerical kelvin output `k`, the only required constraint here is `k = c + 273.15` and `k >= 0`. The temperature is `k K`. For an input of 25 °C, this rule requires 298.15 K. Suppose a tester reads that output from `TemperatureConversion-7` and checks both the formula and non-negativity. The combined constraint is `satisfied` for this case and window. Now suppose the tester copied 298.15 K from the formula. That gives the expected value. To learn what the converter returned, look for the output of this run. If you can observe only what the recipient received, trace any intervening changes and check what converter outputs could have produced that observation (§4.3). In the observed run the tester records the input, formula edition, observed output and finding for the evaluation window. The local summary is `satisfied`. To use it again, check the input, edition, assumptions and window against the receiving case. A gate decision requires its own rule. To attribute the work, establish separately which system performed the conversion, which checked it and which acted on the finding (§4.1).

#### A.20:5.2 - Violation and missing-witness variants

If the implementation returns 297.15 K for 25 °C, that output violates the formula constraint. The exact output may be unavailable while an applicable bound still settles the question. An output in the interval [296, 297] K cannot equal 298.15 K, so that bound also establishes a violation. An interval [298, 299] K establishes non-negativity but leaves exact equality open. With that evidence the combined constraint has outcome `unknown`. If the evaluation was never performed, its state is `notRun`. A separately commissioned execution is still due. A lost report alone leaves even the occurrence of the test open.

#### A.20:5.3 - Lossy retargeting

A.6.4 arrow r relates an episteme about a detailed equipment classification to one about three maintenance classes. Claim q states that under the specified conditions each source case retains its prescribed maintenance action and loss of manufacturer distinctions is acceptable for this use. To test q as an internal constraint, compare the action each case requires with the one recovered in its class. Match each unit and its operating circumstances to the applicable equipment instructions to recover the prescribed action or permitted alternatives. If the required action is unique, two different prescriptions in one class defeat a single class answer. For a different claim allowing any prescribed alternative, test for a common permitted action throughout each class and check that the class instruction actually gives one (§4.5). Even when all units call for the same action, the class instruction can prescribe the wrong one. One mismatch gives `violated`. Establish agreement across the claimed range and permitted loss for `satisfied`. A sample alone leaves unexamined cases open. Return `unknown` if deciding facts are missing. No reverse mapping is required. Judge the current case separately under A.6.4 (`satisfies`, `fails`, `cannot decide`), including q’s conditions. Production of the receiving episteme is a separate operation.

