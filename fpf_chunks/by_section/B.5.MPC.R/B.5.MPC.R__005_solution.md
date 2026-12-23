---
chunk_kind: "child"
pattern_id: "B.5.MPC.R"
pattern_title: "Repair a Physical-Mathematical-Computational Connection"
section_id: "B.5.MPC.R:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC.R/B.5.MPC.R__005_solution.md"
commit_sha: "c908946d226420652e76fedf91c15df0fa47c439"
heading_path:
  - "B.5.MPC.R — Repair a Physical-Mathematical-Computational Connection"
  - "B.5.MPC.R:4 — Solution"
line_start: 50703
line_end: 50778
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

**State the result or disagreement → recover the contributing relations → locate the incompatible use or limit of inference → answer the physical question on those grounds.** If the commission calls for a repair, construct it and carry its consequences back through the affected contributions.

A known physical change, a failed calculation or an observation can each be the starting point.

#### B.5.MPC.R:4.1 - Compare results for the same physical question

Name the physical difference that the answer must resolve and the conditions under which it is wanted. Put the attempted result beside the changed request or observation. Recover the participants, units, times and operating regime needed to compare them.

For instance, a predicted displacement during eight seconds of motor operation and a measured displacement during eleven seconds concern different durations. Aligning the comparison may explain the discrepancy.

If the question changed, say which quantities are supplied and which must be determined. Keep the physical relation available while choosing its new use. A velocity-to-duration calculation can become a duration-to-command calculation.

If the comparison concerns a performance claim, recover the observation and its measurement relation. An acknowledgement can supply information about command reception while leaving physical completion unobserved.

#### B.5.MPC.R:4.2 - Recover what each contribution supplies to the next

Start at the mismatch and follow the needed relations in both directions. Ask what the receiving operation takes as input, what the supplied result represents and which condition permits that use.

The following questions distinguish common repair locations. Use the ones that can explain the disagreement.

| Connection to inspect | Question that can locate a repair |
| --- | --- |
| Physical account to mathematical formulation | Which interaction, boundary or operating assumption licenses this equation or constraint? |
| Mathematical formulation to computation | Does the procedure obtain the quantity or property requested, with the required constraints and approximation? |
| Representation to another representation | Which distinction or operation must survive, and does the correspondence preserve it? |
| Computation to executing arrangement | Can the arrangement prepare the input, perform the operation and finish with the state or result being used? |
| Observation to physical inference | Which physical possibilities can produce this indication under this measurement procedure? |

Explain an unresolved connection in the notation. Use B.5.RA to recover a needed argument and B.5.RC to recover a construction. C.29.1 compares mathematical transfers; C.29.2 constructs a computation; C.29.3 compares a computation with its realization. Their results answer the corresponding rows, while the physical question determines which row matters.

Keep shared premises visible. An analysis and a simulation both assuming no slip leave the same question open. A different algorithm helps only if its premises and output interpretation fit the receiving use. Try the reverse check too. If the calculation used one value twice, what kept it the same in the device? Restore the two occurrences in the expression (B.5.MPC §4.3). Derive the observation, correction or change of procedure that would recover the required consequence (§5.4).

#### B.5.MPC.R:4.3 - Locate the incompatibility without guessing its cause

Derive a consequence that distinguishes the accounts. A value outside the admitted range rules out that command. A value within range can still have the wrong unit or origin (§5.4). Two physical inputs that produce identical data but need different answers expose a limit of inference.

**Can I use the reason for the ambiguity to design a measurement?** For each answer that matters, work out which readings it could produce. Keep the instrument settings at which conflicting answers cannot give the same reading (§5.2). Allow for error and check what the recipient would actually receive. An instrument may separate the readings and its report merge them again.

If several actions are acceptable, look for one that works throughout each group left open by a report (B.5.MPC:4.3). A sufficient bound can end the inquiry. Otherwise compare the cost of obtaining another observation with what it could change (C.11.DUA).

Account for what the observation does. Identify which processes continue during measurement or debugging, which input remains applied and which state is changed by the probe. Use A.3.3 for the state and C.16 for the measurement relation when that construction is unresolved.

For instance, a motion discrepancy could arise from calibration, a retained command or the interpretation of position. Which observations or interventions would tell these causes apart? What could you still infer if the causes remain unresolved?

#### B.5.MPC.R:4.4 - Construct the repair that the receiving use needs

Choose the contribution by the result the recipient needs. To explain a particular failure, seek what distinguishes its possible causes on that occasion. To restore a required behavior, a change shown to work across the remaining causes can suffice while their identity stays open. When a repair is to serve future operations, derive its required range from their permitted inputs, timings and uses. A successful rerun of the original case covers that range only with grounds for the other permitted conditions.

- If the requested unknown changed, retain the interpreted relations, release the former fixed value where appropriate and derive the new computational direction.
- If a representation merged cases that the question must distinguish, retain the missing information, obtain a different observation or use a result that the merged representation supports.
- If the procedure uses the wrong operation, constraint or approximation, replace that part and establish the property the receiving use needs.
- If the physical or measurement account omits a consequential interaction, model that interaction or change the arrangement so that the retained account applies.
- If execution differs in preparation, range, state or completion, revise that part of the realization or choose an available realization that supplies the required behavior.

An expression of an equation states a relation; an assignment or solver performs a chosen operation. Keep the equation's meanings when generating or editing that operation. A modelling environment can help transform the equation system, but the physical interpretation and the requested result guide the choice.

Compare the repair with a sufficient alternative. Changing a deadline may be cheaper than replacing an actuator. An ambiguity result may suffice before changing measurement equipment. Present a changed requirement as a choice for the receiving work.

#### B.5.MPC.R:4.5 - Carry the repair through its dependents

Use B.5.RR to derive the affected consequences. Reuse contributions whose conditions and meanings fit; revise each needed use of a changed shared premise.

For a mathematical change, derive the needed property. For numerical work, carry the error relevant to the physical question. For an execution claim, compare the prepared state, operation and interpreted observation with the intended result. A prediction under stated assumptions can settle a design choice. Actual performance requires evidence from the run.

If the comparison fails, follow the remaining disagreement. Return the supported result and the gap to whoever can choose whether to obtain more information or revise the question.

#### B.5.MPC.R:4.6 - Return the physical consequence and the next useful action

State what can be understood, constructed or changed. Return a usable command, corrected interpretation, realizability bound or a remaining ambiguity with its effect on the receiving decision.

When dividing work, identify the quantity, conditions and contribution needed at the failed connection (A.15.9). Who chose the observation, who could change the apparatus and what did the recipient use? If the answer came from a supplier, recover the operation needed to design the **next** observation. Can the developer perform it, arrange the measurement and obtain the result in time? A missing operation can become the subject of the next inquiry (B.5).

