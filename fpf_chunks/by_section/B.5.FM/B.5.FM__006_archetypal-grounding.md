---
chunk_kind: "child"
pattern_id: "B.5.FM"
pattern_title: "Construct a Model for the Question"
section_id: "B.5.FM:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.FM/B.5.FM__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.5.FM — Construct a Model for the Question"
  - "B.5.FM:5 — Archetypal Grounding"
line_start: 55441
line_end: 55508
dependencies:
  - "A.3.3"
  - "A.6.3.RT"
  - "B.5"
  - "B.5.4"
  - "B.5.MPC.R"
  - "B.5.RR"
  - "C.16"
  - "C.29"
keywords:
---

### B.5.FM:5 - Archetypal Grounding

These constructed cases expose different model choices. Their calculations establish conditional consequences.

#### B.5.FM:5.1 - Choose the heat path before commissioning a calculation

An engineer asks whether a stronger external fan can bring an overheating component below 65 °C. Inspection finds the component attached to a metal case through a pad; the fan blows over the outside of the case.

Trace the proposed path from component to case and then to the surrounding air. Keep the component, the case at its attachment and the air distinguishable: their temperatures can differ, and the fan acts on one part of that path.

Try a steady account with constant component heating, all generated heat passing through the pad, and an unchanged linear conductance between component and case. Carrying the same heat per second then requires the same temperature difference across that path. Treat outward case-to-air transfer as driven by temperature difference. A steady case receiving positive heat must remain warmer than the air.

Use supplied steady readings of 80 °C at the component, 25 °C at the case attachment and 20 °C in the air. The component-to-case difference is 55 °C. Using the pad as the only heat-transfer path from this component to the case in our model gives a lower bound of 75 °C at the component in steady operation with the same heating, conductance and air temperature, even with the case ideally cooled to the 20 °C air. The fan-only proposal cannot reach 65 °C in this model.

The result directs work toward the component-to-case contact, another heat path or reduced heating. Airflow onto the component would change the assumed path; temperature-dependent heating or conductance would change the fixed-difference argument. Measurement uncertainty matters to the real-device conclusion.

A useful next request is: “Can this component stay below 65 °C after changing its contact to the case, and which observations distinguish the relevant heat paths?” The model supplies that request before a detailed equation set is commissioned.

#### B.5.FM:5.2 - Include the air when modeling liquid discharge

Consider a rigid vessel with a liquid outlet near its bottom and trapped air above the liquid. The question is whether enlarging the outlet will allow most of the liquid to drain. A model based only on liquid height can miss what changes when liquid leaves.

For a first conditional account, assume that no air enters and the liquid is incompressible. Treat the trapped air as an ideal gas at constant temperature and fixed amount. Consider slow flow whose inertia is negligible and whose motion is dissipated by resistance at the outlet. Include the gas volume and absolute pressure, the liquid height above the outlet and the outside pressure. Liquid leaving increases gas volume and lowers gas pressure.

At the no-flow equilibrium, the internal pressure at the outlet equals the outside pressure. For the following rough calculation take liquid density as 1,000 kg/m³ and gravitational acceleration as 10 m/s². Initial liquid height is 20 cm, trapped gas volume is 100 cm³, vessel cross-section is 100 cm² and initial gas and outside pressures are both 100 kPa.

Let q be the discharged volume in cm³. The gas occupies 100+q cm³; liquid height is 20−q/100 cm. The isothermal gas relation and hydrostatic head give the equilibrium equation:

```text
10000/(100+q) + 0.1*(20−q/100) = 100   [kPa]
```

The positive solution is about 2.039 cm³, with gas pressure about 98.002 kPa and liquid height about 19.980 cm. In this slow-flow account, the discharge approaches a stop after a small volume. Changing outlet size changes resistance and the approach to equilibrium; this equilibrium balance applies while air entry and inertial effects remain negligible.

Allowing ambient air to reach the gas space changes the model: gas pressure can remain near outside pressure as liquid leaves. Air entering through the outlet, gas-temperature change, vessel deformation or appreciable capillary pressure requires another account. The result is the distinction between an outlet-flow restriction and a gas-replacement restriction. Investigate the air path before treating outlet enlargement as the answer.

#### B.5.FM:5.3 - Construct classes that permit a counting inference

How many binary strings of each length avoid consecutive 1s? We have a restriction but no recurrence.

Try appending each symbol. A new violation must involve the appended symbol and its immediate predecessor. Which prefixes would let us append 1? Group them together (§4.2). Let r_n count valid length-n prefixes that are empty or end in 0 and b_n those ending in 1. Every valid prefix can receive 0, while only the r_n prefixes can receive 1. The appended symbol determines the new group. Deleting it recovers a unique predecessor, so each extension counts once.

```text
r_0 = 1, b_0 = 0
r_(n+1) = r_n + b_n
b_(n+1) = r_n
```

The pairs for lengths 1 through 4 are (1,1), (2,1), (3,2), (5,3). There are eight valid strings of length four.

Suppose a service supplied just the totals. Even the totals at **all** lengths would fit a ban on consecutive 0s, by interchanging 0 and 1. Yet after the prefix `1` the two rules offer different choices. To build a generator, recover the rule or its labelled transitions. If you computed the totals from a supplied table, look at how its author selected the classes.

Now allow runs of up to two 1s. The empty prefix and `1` now both permit either symbol. Append 1 to each. Only the first result permits another 1. The split in :4.2 reaches back one step. We must also open the old generator to the prefix `11`. Reclassifying its old outputs cannot supply it.

For any positive integer run limit m, keep the trailing run length j. A 0 resets j to zero. Offer 1 only for j < m and increase j by one. This generates exactly the allowed strings. For i < j, appending `m − j + 1` ones is legal after a run of length i and forbidden after j. Thus m + 1 states suffice and are necessary for a deterministic generator that offers every legal choice from its state alone.

#### B.5.FM:5.4 - Find the limiting relation in a workshop plan

Twelve people have accepted a 60-minute workshop. There are twelve seats and one instructor. The proposed arrangement gives each person a four-minute attempt observed by that instructor, then two minutes of the instructor's feedback before the next attempt begins. The initial plan lists attendance and materials.

Use the relation between attempted action, observation and feedback to ask whether the intended practice can occur in the session. The sequential arrangement requires `12 * (4 + 2) = 72` minutes before any introduction. The next question is which arrangement can supply the intended practice and feedback within the available time. Reducing attendance, increasing duration or changing the learning arrangement have different consequences. Can a partner observe the attempt and give the required feedback? Would that meet the order, including who must provide it?

Now suppose twelve independent stations provide the required task-specific feedback and can be used concurrently. The serial calculation no longer describes the work. If the order allows station feedback and each station supplies the four-minute attempt and two-minute feedback in parallel with the others, assign one learner to each station for the same six minutes. Compare the remaining activities with the 54 minutes available. If the order specifies observation by the instructor, feedback from the stations alone leaves that part of the order open. If the intended event is instead a demonstration with no individual practice, the individual-feedback relation does not impose that practice on it. Clarify the event's purpose before treating this scheme as applicable.

The same question-forming move can use a measurement scheme: a shared column label, such as temperature, leaves the relevant quantity, observing conditions and aggregation to be recovered before combining records. If the existing documentation establishes their suitability, use that answer. The scheme supplies a question, not a compulsory new measurement.

**Can we match the relations together?** For example, a smaller wing in a wind tunnel may have the right shape. To compare the effects of viscosity, check the Reynolds number, which in a given fluid at fixed conditions varies with the product of flow speed and a length such as the wing chord. To compare compressibility, check the Mach number, the ratio of flow speed to sound speed. In the same gas at the same temperature and pressure, halving that length requires twice the speed to match the Reynolds number. That doubles the Mach number. A match on one ratio can defeat another. Return to §4.3 to decide which departures matter for the intended inference.

