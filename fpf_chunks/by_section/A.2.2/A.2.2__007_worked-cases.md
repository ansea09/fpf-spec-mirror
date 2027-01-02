---
chunk_kind: "child"
pattern_id: "A.2.2"
pattern_title: "System Capability: Conditions, Measures and Fit"
section_id: "A.2.2:6"
section_title: "Worked Cases"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.2/A.2.2__007_worked-cases.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.2.2 — System Capability: Conditions, Measures and Fit"
  - "A.2.2:6 — Worked Cases"
line_start: 6839
line_end: 6934
dependencies:
  - "A.1"
  - "A.15"
  - "A.2.3"
  - "A.2.6"
  - "C.2.1"
  - "C.32.MWA.PP"
  - "E.23.CDI"
keywords:
  - "Method-relative capability"
  - "attained bounds"
  - "capability fit"
  - "currentness"
  - "holder ability"
  - "qualification"
  - "support"
  - "usable Method structure"
  - "work conditions"
---

### A.2.2:6 - Worked Cases

#### A.2.2:6.1 - Manufacturing Cell

Can the assigned robot make the seam this particular job needs? Find the conditions and tolerance of the job, then ask what the evidence establishes for that robot in those conditions. The shift assignment answers who is designated. It leaves the achievable tolerance open. This is the capability statement available in the constructed case:

```text
CapabilityStatement:
  holder: RobotArm_A
  canDo: Weld_MIG_v3 seam family
  envelope: steel grades S235-S355, ambient 18-30 C, argon mix 92-95 percent, torch T-MIG-07
  measures: bead width 6.0 mm plus or minus 0.2 mm, throughput up to 12 seams per minute, defect rate below 0.5 percent
  qualificationWindow: calibration valid through 2026-09-30
  qualificationPolicy: rely on the test and calibration support only within its declared validity
  actualCondition: the robot configuration and calibration state satisfy the claimed envelope
SupportAndUseBasis:
  evidenceOrSourceUse: latest welding test report and calibration source relation
```

`WeldingShiftAssignment` is a declared species under `U.SystemRoleAssignment`. Under A.2.1 its signature defines the holder and assigned-kind participant meanings and uses `WelderSystemRoleKindDomain` as the local assigned-kind domain; it adds another participant only if that participant changes the assignment predicate or occurrence identity. One occurrence has `RobotArm_A` as holder, `WelderSystemRole` as the assigned-kind value admitted by that domain, and an extent lasting while the predicate obtains without interruption for the same participants.

The assertion has exact claim content, EntityOfConcern, and effective ReferenceScheme; a ClaimScope, selected slice, interval, or qualification window is stated separately when it changes interpretation or validity. None of those values is another assignment participant. A separate Work or system-locus relation may place intended or performed welding at `AssemblyLine_2026` when that relation obtains.

If a Method step requires an obtaining `WeldingShiftAssignment` whose local kind is `WelderSystemRole` and bead-width tolerance below 0.2 mm, the assignment and capability are both checked. If the job also specifies a production rate, match the output and inspection records for the same runs. Check how long they support the required rate and quality together. An upper limit of 12 seams per minute alone leaves the sustainable rate open. The declared ±0.2 mm bound does not establish the stricter tolerance, so this capability statement alone cannot support admission of the step.

**Example of distinguishing possession from performance.** Here `InspectionReleaseAssignment` is a declared species under `U.SystemRoleAssignment`. Under A.2.1 its signature defines the holder and assigned-kind participant meanings and uses `InspectorSystemRoleKindDomain` as the local assigned-kind domain. Occurrence `TurbineAssignment-7` has `Robot-7` as holder and `InspectorSystemRole` as the assigned-kind value admitted by that domain. This simple species declares no taxonomy, reference-scheme, generic-context, or interval participant. An assertion about the occurrence may cite `MaintenanceRoles-2026`, `Maintenance-Scheme-A`, and the candidate inspection interval as interpretation and description content.

`Robot7-TurbineInspectionStatement-2026` is an assertion about `Robot-7`: that System can perform turbine-inspection Work within the stated sensor, calibration, input and measure bounds. Qualification governs current reliance on its support. A statement that Robot-7 “possesses inspection algorithm A” does not by itself identify that capability claim, Method `TurbineInspection@Maintenance-2026`, a deployed-software relation, or a MethodDescription episteme.

Dispatch the phrase by claim: use A.2.2 only for the bounded ability; A.3.1 for the Method; a deployed-software or possession relation when that is the claim; and A.3.2 for candidate episteme `TurbineInspectionProcedure-v3` only after its `EntityOfConcern` resolves to that Method and one substantive claim says how it is done.

Now suppose a dispatch assigns this inspection to `Robot-7` under `TurbineAssignment-7`. Could a substitute carry it out under the same dispatch number? If so, that number alone leaves the performer open. In this example, observations of the inspection identify Robot-7 as the unit that carried it out. Establish the A.13 performer basis, including the evidence that Robot-7 qualifies for the assigned agential role and holds the assignment. A.15.1 admits `TurbineInspectionRun-7` from that basis and the inspection history, including the Method followed, time and containing System.

The execution log links this run to the instruction that initiated it under `TurbineAssignment-7`. With the same holder and the assignment in force throughout the inspection, this establishes `performedUnderAssignment(TurbineInspectionRun-7, TurbineAssignment-7)` under F.6. Losing only the link to the instruction would leave the independently established Work intact. Its relation to the Method is `enactsMethod(TurbineInspectionRun-7, TurbineInspection@Maintenance-2026)`.

**Adjust the process or change its spread?** A stable normal drilling process has known mean 10.04 mm and standard deviation 0.02 mm. For limits 9.90 and 10.10 mm the width gives Cp ≈ 1.67, but the upper margin is only 0.06 mm and Cpk = 1.00. At the plant’s minimum of 1.33, §3 gives a mean between 9.9798 and 10.0202 mm. Reducing the mean by 0.0198 mm would just suffice at that spread. If the mean must stay at 10.04 mm, the standard deviation must fall to at most 0.06/3.99 mm. Check the adjusted process before assigning the work. A tighter tolerance alone can change fit with the plant unchanged. A calibration change can alter actual performance. Expiry of a qualification affects reliance on its evidence (§7).

```text
CapabilityStatement:
  holder: Cell_3
  canDo: place 12 PCB per minute
  envelope: feeder, vision, head, controller, and operator conditions
  measures: placement tolerance, throughput, fault rate
  actualCondition: the claimed component configuration and calibration state
  qualificationPolicy: rely on the supporting assessment only within its declared validity
  dependencyNotes: feeder and vision subsystem conditions
```

Check `Cell_3` with its feeder, vision system, head, controller and operator working together. See §8 for the test of the whole.

#### A.2.2:6.2 - Software Service as Deployed System

`PlannerService_v4` is a deployed System. In this constructed example, its claimed ability is to return feasible job-shop schedules for 50–500 jobs and 5–40 machines in less than 20 ms in `PlantScheduling_2026`, with makespan at most `1.05 × L_ref`. Makespan is the elapsed time from the common start to the last job completion; `L_ref > 0` is the makespan of the declared feasible reference schedule for the same instance. With `L_ref = 100 min`, 104 min passes this quality bound and 106 min fails. The reference is a comparison baseline, not a proved optimum.

The deployed System is the holder; the algorithm paper and MethodDescription are descriptions. Version, dependencies and input range qualify the ability claim. Measurements can support that claim, and their age can limit current reliance without itself changing the System's ability.

**Did the agent combine the inputs (§2.1)?** A dispatch agent sent two commands. Either may be acknowledged first (A.1.1 §5.1). Can the agent match a reply by identifier? A helper announcing “second command acknowledged” supplies the match. Disconnecting the helper leaves only a count of replies. Neither arrangement tests matching.

Suppose the protocol admits assignments AB and BA of identifiers to the first and second commands. Either identifier may return first. Show the outgoing commands with their identifiers and the echoed identifier. Withhold the match. On AB, changing reply A to B reverses the answer. Keeping A and switching to BA reverses it too. No fixed rule using only one record can pass those three cases. A program that answers “second” on either reply to BA and uses the echoed identifier correctly on AB could still pass all three and fail on BA with reply B.

For a fixed rule on these records, derive or check the answer for all four combinations. BA with reply B must give “first”. If the agent’s actual responses still need testing, keep the order unpredictable, allow repeats and check the first answer before any correction. If the protocol encodes position in the identifier, the swap is inadmissible and the reply alone identifies the command. Failure on the swap says nothing about that job. To test who arranges for identifiers to be sent and echoed, start before the first command leaves (A.1.1 §5.1).

#### A.2.2:6.3 - Organization or Team

`FinanceDept` can close books for eight legal entities under IFRS with ERP v12, staffing at or above six qualified people, and close duration below five business days. That is a capability of the organizational system.

The monthly-close service promise is a promise-content claim. The actual close for March 2026 is performed Work. Staff assignments and their `SystemRoleAssignmentStateRelation` occurrences are neighboring claims. The capability statement keeps the department's ability measurable; a management report asserting it is an episteme about the department.

Suppose two divisions ask the department to close eight separate entities each in the same five-day period. Its established ability covers eight. If both requests are allowed to fall due together, accepting each on that basis leaves the promise of sixteen open. If the documented ability covers any permitted mix of up to eight, a binding common limit of eight can make a joint promise possible. The allocation must follow an authorized rule and reach the department in time to act. Its staff must be available under the conditions of the assessment. If the evidence covers only the original eight entities, coverage of a different mix remains open. If the divisions instead need copies of the same close for the same eight entities, one close can serve both once the terms permit reuse and each can receive its copy by its deadline.

To cover two simultaneous requests for eight distinct closes each, test the proposed change on that overlap. A second team could still depend on the same approver. If closing once suffices, test delivery to both divisions. These two service designs put different demands on the department (§3).

**What changed (§7)?**

| Change | Result |
|---|---|
| A new test supports the same measured performance under the same conditions. | Support changes; no changed ability is inferred. |
| A holder has supported throughput 10 units/min; demand rises from 8 to 12 under the same conditions. | The earlier demand fits that bound and the later demand does not. The holder's ability claim is unchanged. |
| Recalibration or configuration changes what precision the holder can attain while its old report remains. | Actual ability may change; reassess the predicate and the report's applicability. Unchanged paperwork does not fix the truth. |
| A fault makes the named ability predicate false at t1; repair restores it at t2. | State loss and recovery for the same holder under those times and conditions. No capability-individual continuity decision is needed. |
| RobotArm_A is replaced by RobotArm_B. | The assertion has a different subject; support for A does not automatically establish B's ability. |

#### A.2.2:6.4 - Episteme Anti-Case

"ISO 26262 has safety capability" is not an ability claim about a holder System. The standard is an episteme that can supply technical guidance, a clause to apply or grounds for assurance. A safety engineering team or toolchain may have a capability to perform safety-case work using that standard within a declared envelope.

#### A.2.2:6.5 - A recovered rule and a usable transition

Consider a constructed rhythmic case with eight pulses and audible attacks at pulses 0, 3 and 6. One Method alternates left and right on audible attacks; another alternates on every pulse, including silent ones. Both yield L,R,L in the first cycle. In the next cycle, attack-wise alternation yields R,L,R, while pulse-wise alternation yields L,R,L again. The first cycle therefore cannot distinguish control of these two state-update rules.

Suppose a performer draws both traces correctly and performs the second rule while following a teacher, but reverts to attack-wise alternation without that demonstration. The comparison preserves the correct explanation as a recovery result. Its capability conclusion concerns execution with the demonstration; independent control of the silent-pulse transition remains unsupported. A pulse reference may remain if the receiving performance normally provides it.

If the receiving work still needs a way to obtain correct execution of the pulse-wise rule, use E.23.CDI to decide how to develop the holder's ability, supply the missing contribution through another arrangement, or combine the two.

A digital controller can be compared on the same selected relation using its input/output traces, but that comparison supplies neither a human learning mechanism nor evidence that either holder acquired the rule through training.

