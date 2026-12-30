---
chunk_kind: "child"
pattern_id: "C.11.CRC"
pattern_title: "Configuration-Relative Contribution Comparison"
section_id: "C.11.CRC:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.11.CRC/C.11.CRC__007_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.11.CRC — Configuration-Relative Contribution Comparison"
  - "C.11.CRC:5 — Archetypal Grounding"
line_start: 64827
line_end: 64852
dependencies:
  - "A.1.CSD"
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.19"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.43"
keywords:
  - "candidate configuration S1"
  - "constraints"
  - "current configuration S0"
  - "finite change"
  - "interactions"
  - "marginal contribution"
  - "option effects"
  - "result and resource vectors"
  - "transition"
  - "uncertainty"
---

### C.11.CRC:5 - Archetypal Grounding

#### C.11.CRC:5.1 - Flood-pump modernization

Station `FPS7-C19` currently supports bounded discharge use. Compare two ways of operating it over the coming service interval. In `S0` the station continues with its existing diagnostics and scheduled maintenance. In the proposed `S1` it uses an additional bearing-temperature sensor. The change `Δ` includes placement, cabling, controller changes, access for maintenance, calibration and operating procedure. Both forecasts use the same loading scenarios. Neither forecast establishes that the sensor has been installed.

Result coordinates include discharge continuity, failure detection, maintenance access, recoverability, and evidence continuity. Resource coordinates include outage time and maintenance burden plus the resource costs of installation work, calibration, and observation.

Two gaps affect this proposal. Establish whether the proposed location can be reached during an allowed maintenance window. Suppose the current rule uses only the old sensors and the proposed rule also needs the new reading. Do records from both sets of sensors exist for the same events? If not, check whether an authorized trial can collect them with the new sensor at the proposed location. If paired records are unobtainable, use a justified transfer from comparable equipment or leave the expected warning time open. For a replay, use independently timed records from both sets on a common time basis without delaying any required response. To assess earlier warning, run each rule with its own inputs on the same independently established events at the relevant loads. Check that recording the new signal leaves those events and the old readings undisturbed. If responding to an alarm would change the later readings, the replay alone cannot establish the effect of operating under the new rule (§4, step 9). Check lead time against the time needed to respond. Include misses and false alarms. A load observation alone cannot establish access. Carry out the required checks. For an optional check, weigh what it could add to the comparison, its grounds or the choice against its full cost (C.11.DUA). If access is impossible at this location, compare a feasible placement or retain the current configuration if still admissible. If the access check can rule out the placement before the team commissions the warning study, what would that save? An early study may still be useful if it also applies to the alternative placement. Check that transfer before counting the saving (§4, step 8).

#### C.11.CRC:5.2 - Capability-development programme

For the same later assignment, compare continuing with the present programme and normally available support against adding the proposed practice. Include prerequisites, practice time, the support provider's time and work displaced elsewhere, and the expected time to competent use. Determine what the participant did and what the assistant supplied. If the assistant recalls an earlier choice, [who made it](https://fpf.tools/C.40.DC:4.2)? A jointly completed artifact can meet the immediate need. To judge a gain in the participant's capability, compare earlier performance with performance on a later comparable task under the support conditions promised for later work. For independent use, check performance without that help. To credit practice, account for changes in support and other explanations of the difference. Check transfer, retention and critical errors separately where needed.

#### C.11.CRC:5.3 - Operations constraint intervention

Suppose each unit of output requires both stages of a production line and each stage can process ten units in the period. With continuously divisible output and no other binding constraints, the model maximizes throughput `q` subject to `q ≤ a` and `q ≤ b`, where `a` and `b` are the two capacities. The optimum is `min(a,b)`. Each station by itself bounds the possible throughput. At `a = b = 10` both bounds equal the feasible optimum, and an optimizer can assign dual weights `(1,0)` or `(0,1)`. Raising only the first capacity leaves the optimum at ten, even for an arbitrarily small increase. The unchanged second capacity supplies the decisive bound. Raising both capacities to eleven gives eleven. The value of the coordinated change can therefore exceed the sum of the gains from making each change alone.

With capacities of ten and twelve, raising the first by `x` lets us produce `10 + x` up to twelve. Beyond two extra units the second stage prevents any further gain (§4.2). For a machine purchase, compare the attainable configurations over the decision period, including staffing, maintenance, setup, downstream capacity, energy and resilience where they affect the answer.

If the first stage can expand only in blocks of three, the first block takes it to thirteen. We can produce twelve and the second stage rules out more. If extra throughput is the only gain, the return on two units must cover the price of three for us to break even. [What if the old plan used only nine units?](https://fpf.tools/ECO.1:5.3) There the demand limit plays the part of the second stage. The tenth unit needs no purchase. Check what the whole block would add and whether the workshop can pay in time.

#### C.11.CRC:5.4 - Capital allocation

Compare the portfolio over the decision horizon with and without the proposed project. If it would displace another investment, include what that investment would have produced in the feasible alternative. Compare shared resources, cannibalization, risk concentration, financing constraints, staging, irreversibility and information available before later commitments. Corporate Finance supplies the NPV, real-options, scenario and portfolio Methods. Return the finite comparison to that practice or to C.11 when it informs a local choice.

