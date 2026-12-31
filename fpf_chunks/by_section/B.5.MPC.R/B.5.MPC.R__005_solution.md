---
chunk_kind: "child"
pattern_id: "B.5.MPC.R"
pattern_title: "Repair a Physical-Mathematical-Computational Connection"
section_id: "B.5.MPC.R:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC.R/B.5.MPC.R__005_solution.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.5.MPC.R — Repair a Physical-Mathematical-Computational Connection"
  - "B.5.MPC.R:4 — Solution"
line_start: 54002
line_end: 54081
dependencies:
  - "A.15.9"
  - "A.3.3"
  - "A.6.3.RT"
  - "B.5"
  - "B.5.MPC"
  - "B.5.RR"
  - "C.16"
  - "C.29.1"
  - "C.29.2"
  - "C.29.3"
keywords:
---

### B.5.MPC.R:4 - Solution

Keep the receiving physical question in view while tracing the failed connection:

**What changed or failed to agree? Do the answers concern the same physical question? Trace each back through what was done, computed and assumed. Where does the connection fail? What would distinguish the remaining explanations? If we need a repair, what change would work under all of them? Follow it through every affected step. What does the result now let us say or do?**

A known physical change, a failed calculation or an observation can each be the starting point.

#### B.5.MPC.R:4.1 - Compare results for the same physical question

Name the physical difference that the answer must resolve and the conditions under which it is wanted. Put the attempted result beside the changed request or observation. Recover the participants, units, times and operating regime needed to compare them.

If the conditions differ, use the physical account to express both results under conditions they can share. Compare again. If the disagreement disappears, identify which change of conditions mattered and where the original result can still be used. If no such comparison is warranted, establish the missing relation before attributing the discrepancy to either result.

If the question changed, distinguish the new givens from the quantities to determine. [Solve the interpreted relation for the new unknowns](https://fpf.tools/B.5.MPC:4.3). Can the apparatus realise any of the solutions? Section 5.1 changes the unknown and then checks the interval of operation.

For a claim about performance, recover the observation and its measurement relation. Which event does the observation establish? If that event can occur without the required effect, seek evidence of the effect itself or establish what connects the events. Use the [two models](https://fpf.tools/B.5.MPC:4.2) to decide whether you have established a discrepancy. If so, [separate the possible failures](https://fpf.tools/B.5.MPC:4.6) of each model and each apparatus (§5.3).

#### B.5.MPC.R:4.2 - Recover what each contribution supplies to the next

Start at the mismatch and follow the needed relations in both directions. Ask what the receiving operation takes as input, what the supplied result represents and which condition permits that use.

The following questions distinguish common repair locations. Use the ones that can explain the disagreement.

| Connection to inspect | Question that can locate a repair |
| --- | --- |
| Physical account to mathematical formulation | Which interaction, boundary or operating assumption licenses this equation or constraint? |
| Mathematical formulation to computation | Does the procedure obtain the quantity or property requested, with the required constraints and approximation? |
| Representation to another representation | Trace the quantity or operation the user needs through the conversion. Check what can still be distinguished and done. For apparent movement, put the readings on a common reference or carry the possible change of origin into the displacement (§5.4). |
| Computation to executing arrangement | Can the arrangement prepare the input, perform the operation and finish with the state or result being used? |
| Observation to physical inference | Which physical possibilities can produce this indication under this measurement procedure? |

Explain an unresolved connection in the notation. Use B.5.RA to recover a needed argument and B.5.RC to recover a construction. C.29.1 compares mathematical transfers; C.29.2 constructs a computation; C.29.3 compares a computation with its realization. Their results answer the corresponding rows, while the physical question determines which row matters.

**Can we carry out the disputed expression?** Write the operation as a procedure. Give it only the arguments and state available at the call. Is each argument a quantity, a function or the value of a function at a specified event? Which arguments can vary independently? For a partial derivative, vary just the specified argument. To find the rate of change along an actual path, supply all the changing arguments before taking that derivative along the path. Interchanging substitution and differentiation can change the question. At each implicit step ask what would supply the value, at what time and with what reference. A missing argument can send us back to the observation or execution rather than the algebra (§5.1).

Keep shared premises visible. Agreement between an analysis and a simulation that assume the same physical condition cannot establish that condition. Where the calculation used one value twice, what kept it the same in the device? Give the occurrences separate names ([B.5.MPC §4.3](https://fpf.tools/B.5.MPC:4.3)) and derive how the answer depends on both. What would keep the change between them from mattering? Try holding the reference fixed, measuring its change while the subject stays fixed, or using a relation in which the reference cancels. If both can change together, return to the joint possibilities (§4.3).

#### B.5.MPC.R:4.3 - Locate the incompatibility without guessing its cause

Derive a consequence that distinguishes the accounts. A value outside the admitted range rules out that command. A value within range can still have the wrong unit or origin (§5.4). Two physical inputs that produce identical data but need different answers expose a limit of inference.

**Use the reason for ambiguity to design a measurement.** Suppose we need the exact answer about the earlier state. Take settings we can apply in every remaining case. Count silence at the decision deadline as a possible report when it can occur. Write down how two conditions requiring different answers could give the same report. Leave the setting free. For which settings could the reports still coincide, allowing for timing, error and what the recipient will actually receive? Exclude those settings for that pair. For an exact determination in one observation, use a setting left after all conflicting pairs. Any excluded setting admits a misleading coincidence. At any remaining setting, a possible report determines one answer. If every setting fails, [look for an earlier response to the difference](https://fpf.tools/C.39.INV:4.3.1) or ask what several observations could establish together. See §5.2 for the choice of a further observation.

**For uniform sampling**, check what reaches the converter after input conditioning. Taking a sample as the time origin on a grid of `f_s` samples per second, changing a sinusoid’s frequency by an integer multiple of `f_s` adds whole cycles at each step. Reflection about half the sampling rate can also reproduce the samples with a suitable phase. For an entire band from zero to `B`, take `f_s > 2B` to exclude these aliases within the band. At equality a sine at the upper edge can vanish at every sample. Check what the analogue input admits from outside the band. Suppress interference before sampling or change the rate while preserving what we need to measure. A finite record with noise can still leave the decision open. If only a few alternatives remain, derive which additional sample would separate the **required answers** (§5.2).

**Must we settle what happened before we can act?** Several actions may be acceptable. For each possible report look for one that works across all remaining conditions ([B.5.MPC §4.3](https://fpf.tools/B.5.MPC:4.3)). Work back from each acceptable effect to the settings the device would accept in that condition. The same setting can produce different effects. If we have to send one command before we can tell the conditions apart, which settings work throughout? Try another way of specifying the action. What change of reference would alter the effect of an absolute target? What earlier action would alter the total after an increment? For either form what might still move after the command? [Derive how much uncertainty can remain](https://fpf.tools/B.5.MPC.IC:4.4). A sufficient bound can settle the command. Preserve any evidence needed for a separate finding, and make any required observations. Compare the full cost of a further optional observation with what it could change (C.11.DUA).

**Whose state did we measure, and when?** To infer a condition before a probe, take each possible earlier state through the actual interaction, including elapsed time and any command that stayed in force. Keep the histories that could have produced the report. Read the earlier quantity from the beginnings of those histories. To choose what to do now, use the states and options they leave. A probe can remove a difference before recording it, or leave evidence of a condition it has already changed ([C.26.1 §4.4](https://fpf.tools/C.26.1:4.4)). Section 5.3 works back through such an interaction.

For a further observation, work out what could still differ at the next opportunity. If two histories reach the same state, any operation depending only on that state under the same conditions gives the same possibilities for both. To tell their beginnings apart seek a trace outside that state. For the next run take the observation before the histories converge.

#### B.5.MPC.R:4.4 - Construct the repair that the receiving use needs

To explain a past failure, recover what distinguishes its possible causes on that occasion. To restore a required behaviour, take each remaining explanation in turn. Follow the proposed operation to the first point where it could fall short of the need. What would still have to reach its recipient? Try changing how that contribution is obtained, or supplying it by another means that can work despite the suspected failure ([B.5.MPC §4.4](https://fpf.tools/B.5.MPC:4.4)). Derive which changes would work for each remaining cause and look for one you can carry out in time that works under all of them. One change that works throughout can restore behaviour while the cause remains open. Check whether an explanation is also due. For future operations derive the required range from the permitted inputs, timings and uses. Establish the conditions the repair restores throughout that range and why they suffice (§4.5).

- If the requested unknown changed, retain the interpreted relations, release the former fixed value where appropriate and derive the new computational direction.
- If a representation merged cases that the question must distinguish, retain the missing information, obtain a different observation or use a result that the merged representation supports.
- If the procedure uses the wrong operation, constraint or approximation, replace that part and establish the property the receiving use needs.
- If the physical or measurement account omits a consequential interaction, model that interaction or change the arrangement so that the retained account applies.
- If execution differs in preparation, range, state or completion, revise that part of the realization or choose an available realization that supplies the required behavior.

An expression of an equation states a relation; an assignment or solver performs a chosen operation. Keep the equation's meanings when generating or editing that operation. Take the simultaneous relations before choosing a direction of computation. Recover the domain and any initial conditions. Where a transformation drops a branch, what excludes it physically? If it adds solutions, test them against the original relations. To choose between remaining solutions we may need further observations or an explicit choice. Apply the same checks to a procedure generated by a modelling environment (§5.1).

Compare the repair with other ways to deliver the same effect on the same terms. What can we achieve without changing the equipment? Which observation could change our choice? If a proposed repair works only after revising the target or terms of delivery, take that choice to whoever can authorise the change.

#### B.5.MPC.R:4.5 - Carry the repair through its dependents

Use B.5.RR to derive the affected consequences. Reuse contributions whose conditions and meanings fit; revise each needed use of a changed shared premise.

For a mathematical change derive the property the receiving operation needs. For numerical work [carry the error into the physical effect](https://fpf.tools/B.5.MPC:4.4). If the remedy intervenes before a predicted failure, preserve the old plan and the relation that exposed the conflict. What had to change to remove it? Assess the resulting behaviour under the revised plan ([C.43 §4.6](https://fpf.tools/C.43:4.6)). For an execution claim compare the prepared state, operation and interpreted observation with the intended result.

If the comparison fails, follow the remaining disagreement. Return the supported result and the gap to whoever can choose whether to obtain more information or revise the question.

#### B.5.MPC.R:4.6 - Return the physical consequence and the next useful action

State what can be understood, constructed or changed. Return a usable command, corrected interpretation, realizability bound or a remaining ambiguity with what it leaves open about the effect, cause or choice.

When dividing work, identify the quantity, conditions and contribution needed at the failed connection (A.15.9). Who chose the observation, who could change the apparatus and what did the recipient use? If the answer came from a supplier, recover the operation needed to design the **next** observation. Can the developer perform it, arrange the measurement and obtain the result in time? A missing operation can become the subject of the next inquiry (B.5).

