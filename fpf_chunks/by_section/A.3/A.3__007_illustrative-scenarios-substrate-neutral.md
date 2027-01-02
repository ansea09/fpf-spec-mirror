---
chunk_kind: "child"
pattern_id: "A.3"
pattern_title: "Transformer Quartet: Distinguish Work, Performer, Method and Method Description"
section_id: "A.3:6"
section_title: "Illustrative scenarios (substrate‑neutral)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3/A.3__007_illustrative-scenarios-substrate-neutral.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.3 — Transformer Quartet: Distinguish Work, Performer, Method and Method Description"
  - "A.3:6 — Illustrative scenarios (substrate‑neutral)"
line_start: 11117
line_end: 11139
dependencies:
  - "A.10"
  - "A.12-A.15"
  - "A.13"
  - "A.15.1"
  - "A.2.1"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "A.4"
  - "A.7"
  - "B.1.4-B.1.6"
  - "C.2.1"
  - "F.6"
  - "F.9"
keywords:
---

### A.3:6 - Illustrative scenarios (substrate‑neutral)

#### A.3:6.1 - Physical system — Cooling loop
Suppose a control panel says “circulating”. Does it read the start command, shaft rotation or flow through the cooling loop? Check the signal source and how the pump is connected. Even a flow reading might come from a second pump. To identify the contribution of pump 3, look for the flow through its own branch during the run. Check the direction, valve positions and whether another source could have driven that flow. Suppose these observations and the drive record establish that pump 3 circulated the fluid. The world-side occurrence `run-2025-08-08-T14:03` is independently admitted under `U.Work` through A.13/A.15.1 with `PumpUnit#3` as performer and an actual `enactsMethod` relation to `CirculateCoolingFluid@CoolingLoop`. If the receiving use also needs attribution under the same `U.SystemRoleAssignment` occurrence, cite its obtaining F.6 `performedUnderAssignment` relation. Cite `centrifugal_pump_curve.ld` when this Work claim relies on its content. Treat its claim-bearing episteme as a `U.MethodDescription` only if A.3.2 establishes that its EntityOfConcern is `CirculateCoolingFluid@CoolingLoop` and that it makes a substantive claim about that Method as a way of doing. A separately obtaining resource-use relation connects the Work individual to the 3.6 kWh use; the measured ΔT=6 K and any actual fluid change remain separately governed measurement, transformation, and work-to-change claims.

#### A.3:6.2 - Epistemic change — Proof revision
The world-side occurrence `lemma-42-check-2025-08-08` is independently admitted under `U.Work` through A.13/A.15.1 with `LeanServer` as performer and an actual `enactsMethod` relation to `CheckAndReviseLeanProof@Lean`. If the receiving use also needs attribution under the same `U.SystemRoleAssignment` occurrence, cite its obtaining F.6 `performedUnderAssignment` relation. `proof_tactic.lean`, any exact MethodDescription edition, the theorem episteme, carrier or episteme change, and the check log remain separately governed. An exact evidence-use relation may use the log to support a receiving claim; production by the performer does not itself confer evidence status or support.

**Example of a choice hidden by a successful check.** Suppose the server returned the same checked proof twice. In the first run a developer supplied the step that completed the proof. In the second the server generated several candidate steps, tried them and retained the same one. Compare the submissions and the record of attempts. A record starting at the successful check could be identical in both runs. Even a complete record of the steps tried can leave open who chose the rule for generating them.

**What would a replacement have to do in this example?** Ask what will arrive with the request. A checker alone could do the first job if it receives the whole proof, including that step. Otherwise someone must supply the rest. For the second, establish how the server or another participant will obtain a suitable step in time. A test that supplies the step leaves that capability untested.

A trial with a complete proof can still settle whether the new checker accepts that proof under the required rules.

#### A.3:6.3 - Reflexive maintenance — “calibrates itself”
A technician needs to know what the instrument changes when it “calibrates itself.” In this instrument, the sensor receives a known reference input. Its controller compares the indicated value with the reference and stores the resulting offset for later readings. The controller performs the correction; the offset used to interpret subsequent sensor readings is what changes.

#### A.3:6.4 - Joint or non-separable physical participation
A tide-related change of seawater can be one independently grounded `A.3.4` transformation. Moon–Earth–ocean gravitational coupling, joint dynamics, and causal participation are recovered through their direct relation, dynamics, interaction, and causality owners. Coupling or a minimal physical-agentivity reading alone does not make the Moon a holder of `TransformerRole@Context` and does not create `U.Work`.

#### A.3:6.5 - Reflexive work — scratching oneself
A person scratches the back of their left hand with the right index finger. Asked who acted, an observer can name the person. To explain the local change, follow the movement and contact: the right finger presses and displaces skin on the left hand. The finger and the skin are parts of the person; displacement is a change in the skin. The person remains the same throughout.

