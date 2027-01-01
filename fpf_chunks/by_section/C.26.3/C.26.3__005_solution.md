---
chunk_kind: "child"
pattern_id: "C.26.3"
pattern_title: "Viability-Envelope Boundary Regulation"
section_id: "C.26.3:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.26.3/C.26.3__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.26.3 — Viability-Envelope Boundary Regulation"
  - "C.26.3:4 — Solution"
line_start: 76016
line_end: 76198
dependencies:
  - "A.10"
  - "A.15"
  - "A.19"
  - "A.3"
  - "A.3.3"
  - "A.6"
  - "B.3"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.25"
  - "C.26"
  - "C.26.1"
  - "C.26.2"
  - "C.26.3.OR"
  - "U.Dynamics"
keywords:
  - "allostasis"
  - "boundary regulation"
  - "failure mode"
  - "homeostasis"
  - "metric-induced distortion"
  - "quality bundle"
  - "sensor/probe/actuator split"
  - "service viability"
  - "viability envelope"
---

### C.26.3:4 - Solution

Use C.26.3 to assess or regulate a multi-characteristic viability envelope under disturbance. Use `C.25`, `A.3.3` (`U.Dynamics`), measurement, boundary, causal, and work patterns to state the qualities, changes, observations, relations, and Work on which the envelope claim relies. Add `C.26` / QL only under the residual-obstruction condition in §1. If no such obstruction remains, omit the QL fields and checks and retain an otherwise useful envelope-regulation result.

*What must remain possible, for whom and under which disturbance? → Which combination of conditions protects it? → What can I still observe or change? → Who can tell when to change course? → What must we have in reserve to find out and still act? → While I do that, which other condition could fail? → How will I know the protected result was maintained?*

Identify the viability bearer (§1) and protected promise or function. Derive the envelope variables and bounds together with their subjects (§4.5). Recover any service and access claims separately. Locate the disturbance, the sensors and the effects of probing. Name the failure condition. For a proposed intervention, identify its direct object, any change in access, ownership, interface, promise or environment, the trade-off and the cost of adaptation (§§4.6–4.7). A short account can suffice. Use C.26 only for a further contextual-model obstruction.

#### C.26.3:4.1 - Homeostasis and allostasis reading

**Which condition are we keeping stable?** Name the function and the disturbances it must survive. Which bounds must continue to hold? Within them, which settings, relations or ways of operating can we change? For a homeostatic reading, follow the regulation of a variable or bundle within its viable range. For an allostatic reading, follow how a change of regime or conditions keeps the function possible. The same arrangement can invite both questions. Acting in anticipation is compatible with either.

If the new regime is temporary, what will let us leave it? Work back from the condition in which normal work can resume. Preserve the means of getting there while the temporary regime is in use. If a different lasting regime is acceptable, establish which function and bounds it preserves and who can accept the change (§§4.8, 5.2).

#### C.26.3:4.2 - Finish conditions

State what is known about each required bound. One established violation can settle failure while another limit is unknown. Identify any further work that depends on the missing limit.

| Result | Meaning |
| --- | --- |
| Envelope claim | State the bearer, protected result, variables and justified bounds, disturbance, observations and failure condition. Include sensors/probes and boundary conditions where they affect the conclusion; a proposed regulation also needs its candidate change, trade-off and adaptation cost. Ordinary prose may carry these claims. |
| Candidate-intervention recovery or redesign | Recover the direct object first. Revise only the current proposal—its Method or description, setting proposal, WorkPlan, access or permission claim, or Bridge proposal or description—and identify any dated Work, actual change, obtaining relation occurrence, and resulting state separately. A fixed F.9 Bridge is not an intervention object: after an endpoint sense or profile changes, test another F.9 candidate and identify it only if the predicate obtains. |
| Measurement/probe redesign | Redesign a dashboard, alert, health check, readiness score, or review process because it distorts the envelope it reports. |
| Neighbor coordination without QL | Keep the C.26.3 envelope-regulation claim and use `C.25`, `C.16`, `A.6`, `A.15`, `A.3.3` (`U.Dynamics`), `C.18`, `C.19`, or `A.19` for the neighboring objects and claims. Omit `C.26` / QL when no contextual-model obstruction remains. |
| No envelope claim | Drop the viability-envelope wording when the bearer and its identity basis, protected promise/function, bounds needed for even a limited conclusion (§4.2), disturbance, or failure mode cannot be stated. A proposed regulation also needs at least one candidate intervention recovered under its direct pattern and its adaptation cost. An envelope diagnosis with no intervention yet may retain only the supported diagnostic claim. |

#### C.26.3:4.3 - Metric-induced distortion

Name sensors, probes, dashboards, alerts, metrics, disturbances, and candidate interventions in the envelope claim when they matter. They participate only in world-side relations defined by their direct patterns; C.26.3 does not infer a generic viability relation from their appearance in the same card. A probe or dashboard may still affect behavior, but that effect needs its own grounded claim.

| Anti-pattern | What goes wrong | Repair |
| --- | --- | --- |
| Metric-as-envelope | A proxy is treated as the whole envelope. | Recover the viability bearer and the pattern used to identify it, protected promise, full envelope, unmeasured dimensions, and admissible use. |
| Goodharted viability | Actors optimize measured slots while damaging unmeasured survivor relations or future adaptability. | Use `C.26.1` if a possible effect of probing matters to the interpretation; identify who can change the work in response to the incentive. Compare what they would do with and without it, including any change to the rule a service follows. Check the effects on each required condition missing from the score, including work displaced or omitted. Seek an independent source if the change could hide those cases. |
| Intervention overfit | A proposed or enacted move preserves one parameter while pushing another cost, latency, boundary relation, or promise outside bounds. | Add the trade-off condition, authority, latency, adaptation cost, and failure mode; recover any Method, description, plan, Work, change, setting, or relation under its subject pattern. |

#### C.26.3:4.4 - Conditional dynamics detail

Start with the condition to protect and when it must hold (§4.5). Trace the disturbance and the response. How soon can the response take effect, at what effort and with what strength? Could the same final state be reached with and without an earlier breach? Where losses accumulate, count them through the wait, the change and its aftermath under the same rule and over the same period as the limit (§4.5.1). If the course of the change matters, answer the questions below that bear on the claim:

- what rate or acceleration matters;
- what slows or speeds the change;
- whether the rate of change itself is changing, rebounding, overshooting, or damping out;
- which inertia is useful and which is harmful;
- which recovered intervention object is proposed, what Work, relation, or setting change can lawfully realize it, and which independently grounded actual change affects the envelope fast enough;
- which evidence shows the dynamic state.

If those variables are not load-bearing, the short recognition note or the full envelope-regulation record is enough.

#### C.26.3:4.5 - Claim identity and operational sequence

Identify an envelope account under `C.2.1` when its claim-bearing identity is used: its EntityOfConcern is the viability bearer, its claim content states the envelope, and its effective ReferenceScheme determines how that content is read. A record is one possible presentation.

Keep the object of a proposal clear. A setting or policy proposal may be part of that account's claims; mentioning it does not require another episteme. A separately identified proposal, `U.WorkPlan`, Method, description or relation retains the identity supplied by its direct pattern. In particular, a modal F.9 proposal designates possible endpoints and a profile; it does not establish an obtaining Bridge.

Start with the function to protect. Trace how the disturbance could prevent its use and which conditions must therefore hold together. A favourable reading on one measure can leave another failure undetected (§4.2).

Envelope-regulation sequence:

1. Starting from the work or result to be protected, follow a possible failure to the participants and connections that can affect it. Identify which object the viability claim concerns.
   - For a System, cite its A.1 identity.
   - For selected organization, cite one A.22 `U.Structure` through independently identified constituents, selected obtaining relation occurrences, constraints as applied, and one named selection-use frame; a role-kind/assignment list is insufficient.
   - For a population or market slice, state its declared domain and effective reference scheme, membership or scope, and identity basis.

   For another subject apply its own identity rule. Then name the separately defined promise or function being preserved. If no branch identifies the bearer, stop.
2. Trace what the recipient needs to do through the operating procedure or the work itself. A promise can identify a result to protect. A current failure can reveal whose work depends on it even if nobody asked for a change. Follow what must remain possible: successful outputs, necessary inputs, supporting work, resources and timing. For each relevant way it can fail, identify the quantity or condition that distinguishes continued operation from that failure. Keep the subject of each constraint explicit; support-team load is not automatically a characteristic of the service System.
3. Obtain each bound from its governing basis. If someone asked for a particular value, check what it would enable and whether the parties agreed to it. For a limit imposed by the work itself, compare the range the next operation can handle with the values it could receive. Use any applicable commitment, safety or operating limit, or established resource constraint. Where the constraint is capacity, relate the demand in the stated window to the people, equipment, time or other provision actually available under that same workload and service condition.

   A historical average describes performance; it does not set acceptable performance. If a limit has yet to be set, vary the quantity and show which work would fail or what a tighter limit would cost. Take that comparison to whoever can set the limit or make the trade-off. Until then, a proposed threshold remains a scenario assumption: return the effects or feasible range and identify the unresolved acceptability question.
4. Identify the disturbance or regime change and the observations needed to locate the current state against those bounds. Use existing observations where adequate. Recover what each sensor or probe measures, including timing, coverage and a supported behavior-changing effect; use `C.26.1` for a material unresolved interpretation. Match the observation to the time covered by each bound. A total over a longer period can conceal a breach within it. Where the limit applies to every interval in the claim, one verified breach in any of them refutes the claim. To confirm compliance throughout, cover all the intervals by observations or by a justified bound on the unobserved ones.
5. If regulation is needed, follow the threatened or failed operation back to what supplies its inputs, capacity and permission. Look for settings or arrangements that the procedure or design leaves open, or ask the responsible participant which changes they could make. If the means are still missing, work back from the required effect and forward from the means available (C.39.INV §§4.1–4.3). Where the disturbance comes from outside, trace it across the system boundary. What arrives, what gets through, and how does the system respond? Work back from the range the protected function can tolerate. Could someone change what the environment supplies, limit what crosses the boundary or change the response inside? Compare the combinations. A narrow range for the internal setting can make an external change decisive. Who could make it in time and what else relies on that exchange? Consider changes to the mechanism, resource, operating rule or boundary condition for disturbances of either internal or external origin. Reuse a suitable domain Method. When the dependency is unresolved, `C.28.CM` develops the causal account; `C.28.MR` derives consequences of a specified mechanism change, and `C.29` contributes when formulation or transfer needs mathematical work. Recover the proposal's object and distinguish it from any performed Work, actual transformation or obtaining relation. An F.9 endpoint/profile change requires testing the resulting Bridge candidate; Work does not revise a fixed Bridge occurrence.
6. Follow the proposed change to every affected constraint, including displaced work, transition time and adaptation cost. First derive what the constraints imply. For remaining effects use an appropriate model, case evidence or other justified grounds. State the conditions and uncertainty of a prediction. Claims of actual change and outcome require evidence of those events. To claim restoration, show that the changed value falls within its bounds and that all other bounds hold with it. Show those who can still revise the proposal where it threatens the protected work ([C.43 §4.1.1](https://fpf.tools/C.43:4.1.1)). Where protection depends on several participants, [design a division of decisions](https://fpf.tools/C.32.LCA:4.4) from what each can learn in time (§4.5.1). [Establish readiness for the joint response](https://fpf.tools/C.26.2:4.7) on evidence about the actual participants.
7. Return the supported diagnosis or conditional proposal. A known violation can rule out restoration of the envelope even while another effect remains unknown. A positive viability claim needs all its required conditions supported; an unresolved limit or effect may instead warrant a restricted action, further inquiry or no change. Carry out required checks. Weigh what further optional inquiry could add to the finding, decision or its grounds against its full cost (C.11.DUA §4.2).
8. Add rate, inertia, damping, latency, resistance, acceleration or a reprobe condition only when it changes that result.

Ordinary output: explain the viability bearer, variables and bounds, disturbance, observations and failure condition. When regulation is proposed, add the identified proposal, trade-off and adaptation cost. A record is useful when its layout helps recover those distinctions; ordinary prose can preserve them.

For a diagnosis, return the supported state and any limit on that conclusion. To design a way to regulate the service, work back from a threatened condition to a change within the responsible performer's reach. Establish which observations can arrive before action is needed. For a guarantee, determine whether an available response protects the result across the situations still indistinguishable at that time. If they require different responses, find a timely distinguishing observation or another way to protect the result. For a risk or frequency target, assess the response under the conditions and tolerance that target specifies. A qualified existing operating method may already supply the answer. For an operating assignment, use the resulting method in the work, observe the protected result and respond to departures while the obligation lasts. The proposal, its actual performance and the service obtained each have their own grounds.

##### C.26.3:4.5.1 - Can we afford to find out?

**What would still work without another reading?** Start from all the conditions the service has to meet, through the observation, the response and what follows. Include the cases that never reach a second check (C.26.1 §4.4.1). Fix one attainable preparation (C.24 §4.1, A.3.1.QM §4.1.1). Which observations, reports and actions does it leave open? Look for a response that protects the whole service on what the performer can already tell.

For one decision on a finite table, group the situations the performer cannot tell apart by decision time. Include silence if possible. In each group discard any response that would breach another condition anywhere in it. With one limiting resource and the same reserve left throughout, find the greatest requirement of each surviving response in that group. Keep a response with the least such requirement. Once the entries are known one scan suffices. The largest of these group minima is necessary, since one group requires it, and sufficient, since whichever report arrives we can follow its instruction. This assumes the requirements are attainable, surplus can remain unused and all the instructions can be prepared together and used in time. Subtract the full cost committed before the report from the reserve in every case. Count recognition and execution in each case. If the instructions compete for preparation, compare feasible preparations separately (C.26.3.OR §4.1). If any group has no surviving response, this arrangement fails.

If the remainder varies, include whatever the performer knows of it when grouping. Before eliminating any alternative on cost, compare each response with the actual remainder in each situation. For an addition that remains available one for one throughout and changes nothing else, [apply the same calculation to the shortfalls](https://fpf.tools/C.26.3.OR:4.2). Include earlier needs. With several limits keep each plan’s requirements together. Only a plan meeting them all will do.

**Which cases must we distinguish?** For a group whose least demanding feasible common response needs R units under the fixed preparation, at most B − R of a shared reserve B can be tied up in checks throughout that response. This applies even to checks made for other groups. Above that expense some members must be distinguished. When no response protects them together even with the entire reserve, a split is necessary even at zero expense. An individual case we cannot serve defeats that preparation. For fixed possibilities and definite readings independent of the other checks, [select the checks and recompute the groups](https://fpf.tools/C.26.3.OR:4.3). A cheaper set may [free enough capacity to use a common response](https://fpf.tools/C.26.3.OR:5.1). If announcing or making a check changes what anyone can observe or do, start at that change ([C.26.1 §4.4](https://fpf.tools/C.26.1:4.4)). [Derive the new possibilities](https://fpf.tools/C.43:4.3) and [compare the continuations](https://fpf.tools/C.26.3.OR:4.7).

**Can we wait for the next reading?** To keep the function going, find when a change of operating mode could still take effect without a break. Include the cost of watching and the time to bring the new mode into use. For one prepared switch, [find the starts the operator can recognise and use](https://fpf.tools/C.27.RTA:4.4). An opportunity in each possible course can be useless if no one can tell when to take it. Could a [different warning](https://fpf.tools/C.44:4.2) recover a start? Would the resources left after arranging it still cover the switch? When reviewing an incident, distinguish [readiness at the same time](https://fpf.tools/C.26.2:4.7) from evidence that the participants actually used the opportunity.

**Work back from the last tolerable loss.** Use the actual counting rule and period of each commitment. For a limit on the fraction of failures, determine the allowed count from the eligible volume. Count failures already incurred. For each possible continuation count further failures while waiting and preparing, during the switch and afterwards, including any return. Count each failure once. Compare with the allowance for that same continuation. If volume varies, use its own denominator and the rule for periods with no eligible events. For a moving window account for events leaving as well as entering it. A longer window with known traffic tells us how much of its allowance has gone. A shorter one can reveal whether rapid loss continues. A recent rate alone gives no bound on what comes next.

If a delay would leave too little room, what could start earlier? Separate preparing to switch from committing to the new regime. Find which starts of the steps will work together. Use one preparation wherever the cases still look alike at that decision. [Check concurrent demands](https://fpf.tools/C.26.3.OR:4.1) on the same performers, equipment and other shared resources. Each later decision, including the return, needs a [continuation on the evidence then available](https://fpf.tools/C.26.3.OR:4.7). The latest starts taken from different plans might not be compatible. Include the time to recognise the need, obtain authority and bring the change into effect. A bound on further loss can justify a start. To rule out a later start altogether, show for each permitted plan starting that late an allowed course on which it would fail. If waiting can improve the options, test later opportunities too (§5.2).

**When is it worth waiting?** If one operator can choose when to switch, what could they still do on the evidence available at each possible start? Include the cost of waiting, keeping the service going and returning from the temporary regime. Continuing unchanged may suffice. For one decision with full memory, fixed means of observation and finite alternatives, [find the least reserve and the first affordable opportunity](https://fpf.tools/C.26.3.OR:4.4). How much can the warning itself cost while leaving that reserve? Compare whole preparations, including [which sources to use](https://fpf.tools/C.26.3.OR:4.4.1) and what we could do without a new observation.

**Who must know?** Pooling reports for free gives a lower bound when a single chooser could imitate the team. [Link the choices](https://fpf.tools/C.32.LCA:4.4) wherever each participant has the same evidence. If the available joint responses cannot respect all the links, [find a conflict that tells us whom a check could help](https://fpf.tools/C.26.3.OR:4.5). [Counting messages](https://fpf.tools/C.32.LCA:4.4.1) leaves open who can afford to call. When the observer also acts, [choose the message and the local action together](https://fpf.tools/C.26.3.OR:4.6). Check that the sender and each recipient can still act on their own timely information for every permitted outcome of delivery, [including a missed call](https://fpf.tools/C.26.3.OR:5.4).

An existing operating rule can give a sufficient reserve without a search for the least one. A single admissible case exceeding a hard limit can rule out that response. If a search stops short, say which guarantee is still open (C.16.IR §4.3).

#### C.26.3:4.6 - Viability envelope record

When a record is useful, it can present the envelope claim and its grounds. Retain only the fields consumed by that claim or receiving action, while keeping its subject and any needed episteme identity recoverable.

```text
object in the local viability-bearer position and pattern used to identify it: ...
protected promise or function: ...
envelope variables: ...
viable region: ...
disturbance: ...
sensors or probes: ...
candidate intervention and recovered direct object: ...
authority and latency for the applicable Work, setting change, or relation: ...
boundary condition: ...
trade-off condition: ...
adaptation cost: ...
failure mode: ...
re-probe or destabilization condition: ...
```

Changing the ClaimGraph content changes the claim and therefore identifies another episteme under `C.2.1`. A new layout, publication occurrence, form, or carrier can leave the episteme unchanged. New evidence can change the support for the claim without changing that claim; if the asserted ClaimGraph changes, the result is another episteme.

Well-formedness constraints:

- the local viability-bearer position points to one object and introduces no kind or relation: a System has its A.1 identity; an A.22 `U.Structure` has independently identified constituents, selected obtaining relation occurrences, constraints as applied, and one named selection-use frame; a population or market slice has its declared domain and effective reference scheme, membership or scope, and identity basis; a list of system-role kinds and assignments satisfies none of these branches;
- service or access wording names each current object and relation separately—the viability bearer, promise content, system, system-role assignment, commitment, Work occurrence, evidence, or another direct relation—through the pattern that defines that object or relation; the wording creates neither a root bearer nor a bundle;
- this pattern's multi-characteristic branch keeps every dimension needed by the protected result; if one characteristic already answers the question, use the adequate single-characteristic account;
- at least one candidate intervention is named when the text proposes regulation rather than only diagnosis, and its proposal-side Method, description, setting proposal, WorkPlan, access or permission claim, or Bridge proposal or description is recovered under the subject pattern; any dated Work, actual transformation, obtaining relation occurrence, or resulting state is identified separately;
- authority and latency are stated only for an object to which they apply; keep descriptions, Methods, plans, setting labels, Bridge descriptions, and resulting states distinct from actors and Work;
- when regulation or adaptation is proposed, its adaptation cost is named, because allostasis hides cost when phrased as "stability through change";
- the failure mode is named to show what would count as loss of viability.

#### C.26.3:4.7 - Sensor, probe, candidate-intervention, and metric split

Do not let one dashboard value stand for the whole envelope.

| Item | Viability-facing question |
| --- | --- |
| Envelope variable | Which quality, resource, promise, risk, or operating dimension is inside/outside viable range? |
| Sensor / observation source | Which instrument, observation procedure, trace or report supplies a reading, and what quantity or condition does that output represent? |
| Probe | Which deliberate query, measurement, review or experiment supplies information, and does its interaction with the subject affect the needed interpretation? |
| Candidate intervention | What change is proposed? Recover whether cache, throttle, routing, staffing, protocol, escalation, access, bridge, or context-split wording denotes a Method or description, setting proposal, plan, access or permission claim, or Bridge proposal or description. Separately identify any dated Work, actual transformation or other change, obtaining relation occurrence, or resulting state claimed to exist. |
| Boundary condition | Which access, ownership, context, interface, promise, environment, or information constraint shapes the envelope? |
| Adaptation cost | Which latency, risk, support load, or compliance exposure is incurred, and which effort, attention, energy, trust, or future flexibility is spent, reduced, or put at risk? |

A metric value or dashboard carrier is neither Work nor an actual change. Its use, publication, or a surrounding governance routine may participate in a separately grounded behavior-changing claim. When Work is asserted, recover each actual performer's A.13 core and independently admit the dated occurrence under A.15.1. If the claim must also identify the assignment under which the Work was performed, name that assignment and check the relation separately through F.6. Name any changed setting, actual transformation, access or permission relation, or boundary relation separately. Repairing one envelope variable may still damage another.

#### C.26.3:4.8 - Homeostasis, allostasis, and architecture work

Homeostatic wording is useful when the claim concerns keeping a variable or bundle inside a stable range. Allostatic wording is useful when preserving the named function requires one or more separately governed setting, boundary, environment, access, staffing, routing, protocol, cache-policy, or operating-regime changes. The wording does not decide whether each item is a Method, description, plan, Work, transformation, relation, or resulting state.

Use the minimal reading that carries the case:

| Reading | Use when | Practical output |
| --- | --- | --- |
| Scalar quality repair | One characteristic or Q-bundle dimension is enough. | Use `C.16` for the Characteristic/measurement claim, `C.25` for an engineering-quality bundle when needed, and evidence patterns for the reliance. |
| Homeostatic envelope | The target is to keep a bundle inside a stable range under disturbance. | State the variables, range, disturbance, relevant observations and failure mode. For any proposed intervention identify its direct object and cost. |
| Allostatic envelope | Function is preserved through one or more separately governed changes. | For a proposal state its Method or description, setting proposal, WorkPlan, access or permission claim, or Bridge proposal or description; separately state any dated Work, actual transformation or other change, obtaining relation occurrence, resulting state, and moved cost. |
| Probe-coupled viability | The measurement, dashboard, review, or readiness check may change the conditions it reports in a way that matters to the assessment. | Coordinate with `C.26.1`. |
| Enacted viability state | The envelope assessment depends on how parts of a collective actually worked together. | Use `C.26.2` to establish what the observed activities and their connections warrant. |

**Can we get back in time?** Identify the last service event that may rely on the temporary arrangement. What has to be ready before its protection ends? Follow the return through the first event that must use the successor. Check which resources and permissions both arrangements will need during the handover. What would tell us it is safe to withdraw the temporary protection? If that evidence might arrive late, secure a longer overlap, provide another way to cover the interval or rule out this transition. Recheck the limits for work already accepted and for obligations that run beyond the disturbance (§5.2).

#### C.26.3:4.9 - Check what the remedy could put at risk

**Does the proposed remedy protect the whole function?** Follow what each changed operation supplies to the work that uses it. Trace what would change elsewhere, including in work competing for the same resources. Check each affected limit (§4.5). Across the operating situations and disturbances the function must withstand, try to find a case where one measure improves while another goes outside its bounds. Trace what the participants could observe before they lose the chance to change course. To conclude that the other bounds hold, show what keeps them intact across the stated conditions. Identify any effect still unknown. If the work concerns only one variable, an assignment, a correspondence of meanings or the evidence for a claim, use its own method. Return here when those findings bear together on preserving the function. Compare the [cases in §5.1](https://fpf.tools/C.26.3:5.1).

#### C.26.3:4.10 - Source-to-pattern translation

Allostasis, active inference, FEP, Markov blankets, and computational-boundary sources are useful here only after translation into FPF architecture terms:

| Source-side term | FPF-facing translation |
| --- | --- |
| Homeostasis | Keep one parameter or bundle inside viable bounds. |
| Allostasis | Preserve function through one or more separately governed changes to settings, environment, boundary condition, or operating regime; the source term does not determine Method, description, plan, Work, transformation, relation, or resulting state. |
| Active inference / perception as action | Measurement, sensor placement, and action have cost and can change later state estimates. |
| Markov blanket or computational boundary | Statistical or probabilistic boundary-lens cue only after recovery. Accepted local Markov dynamics stay with `A.3.3`; lens use stays with `C.29`. Use C.26 when quantum-like, probe, frame, or measure-model-act wording exposes the required contextual-model obstruction; use C.26.3 when the envelope-regulation question in §1 remains. Physical boundary, interface module, component, functional element, boundary description or publication, and agency threshold require their subject patterns; Markov wording does not admit them by itself. |
| Criticality / metastability | Stability may be regime-bounded and fluctuation-bearing, not one final fixed point. |
| Expected free energy / precision control | Information gathering, action, and confidence have cost; use only when those costs change the architecture decision. |

Where would changing our position or means of access change what we could learn? Trace how to get there, what we would disturb and whether we could still act. For a conditional independence claim, identify the variables and conditioning set. What observations of the work would supply each value? Compare the conditional law of the outcome given the stated information with its law given that information and the additional observation. For conditional independence these laws must agree except on a set of conditioning values of probability zero. With continuous readings, a single value can have probability zero even when the set of values where the laws differ has positive probability. In finite tables compare the outcome distributions for each fixed value of the given information across the additional readings possible there. Use only combinations of positive probability. A reading determined by the given information leaves the conditional law unchanged. With samples check selection and uncertainty. A finding about readings carries over to the quantities of interest only with grounds for that correspondence. A claim about changing the controls needs grounds for that intervention. To infer a practical limit on action, establish which outcomes the participants can actually affect over the required time and distance. Reopen the choice if either the observations or this reach changes.

