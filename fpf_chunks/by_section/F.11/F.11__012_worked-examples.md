---
chunk_kind: "child"
pattern_id: "F.11"
pattern_title: "Distinguish Method, MethodDescription, Work and Outputs"
section_id: "F.11:11"
section_title: "Worked examples"
source_path: "FPF-Spec.md"
output_path: "by_section/F.11/F.11__012_worked-examples.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "F.11 — Distinguish Method, MethodDescription, Work and Outputs"
  - "F.11:11 — Worked examples"
line_start: 150786
line_end: 150816
dependencies:
  - "A.13"
  - "A.15"
  - "A.15.1"
  - "A.2.1"
  - "A.3"
  - "A.3.1"
  - "A.3.2"
  - "B.1.5"
  - "C.2.1"
  - "E.10.D1"
  - "F.0.1"
  - "F.10"
  - "F.17"
  - "F.4"
  - "F.5"
  - "F.6"
  - "F.9"
  - "U.Method"
  - "U.MethodDescription"
  - "U.Work"
keywords:
  - "Method"
  - "MethodDescription"
  - "control or transformation output"
  - "dated Work"
  - "description use"
  - "enactment"
  - "performed-Work attribution"
---

### F.11:11 - Worked examples

#### F.11:11.1 - ML service rollout

* **Method:** canary deployment strategy.
* **MethodDescription:** CanaryGuide-v3 specifies traffic slices and the reusable rollback rule. Tuesday's WorkPlan selects that edition and reserves a rollout window.
* **Work:** two dated canary deployment occurrences.
* **Outputs:** traffic-shifting commands, if material to the claim.
* **Agency:** the deploying System and its A.13 core, including the exact local agential kind, classification and obtaining assignment, are part of the independent Work-admission premise. Add F.6 only for a precise attribution through that same assignment. Any responsibility claim keeps its own governor.
* **Evidence:** latency and error-rate observations about the Work; the plan’s approval is separate.

Tuesday's effective plan selects CanaryGuide-v3. The guide requires restoring the prior traffic share when a declared threshold is crossed. To check conformance in that event, establish the crossing and compare the actual allocation afterwards with the required share and timing. If the previous guide gives the same instruction here, restoration alone leaves open which edition the engineer used. A second rollout may reuse its traffic decision if that decision actually determines the later allocation. Both deployments can also use the same guide independently. F.12 evaluates the service promise from outcomes in its stated window.

#### F.11:11.2 - Industrial furnace control

* **Method:** PID with feed-forward.
* **MethodDescription:** the account of this control method in the program description. Check separately whether the tuning sheet describes this method, explains how to tune it or just records settings.
* **Work:** the PLC cycles from 18:00 to 18:30, using the recorded gains, setpoint and measured temperature.
* **Outputs:** PWM valve-duty commands from this loop. Its input setpoint can be an output of an identified higher loop. Attribute a tuning result to the work that selected the gains.
* **Evidence:** temperature observations and their scale and unit basis.

If the IEC task expression and a PROV Activity expression are related for reporting, state that exact F.9 relation and loss. It does not create the Work-to-output or evidence relations.

#### F.11:11.3 - Clinical assay

The Method is ELISA, its MethodDescription is kit IFU v7, and the Work is the assay run on batch B217. In this run the robot issued commands. They are outputs. Absorbance observations support the quality verdict. Any deviation from the IFU is an explicit description-use or conformance claim, not a property inferred from the four-question layout.

#### F.11:11.4 - Incident response

The Method is triage-first incident handling; the MethodDescription is the playbook and diagram; the Work is the handling of INC-3421 from 09:10 to 10:02. The handling duration, 52 minutes, is computed from observations of that Work. Command invocations are included only if a direct control or transformation claim needs them.

