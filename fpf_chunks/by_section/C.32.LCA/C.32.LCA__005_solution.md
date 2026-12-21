---
chunk_kind: "child"
pattern_id: "C.32.LCA"
pattern_title: "Construct and Compare a Control Architecture"
section_id: "C.32.LCA:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.LCA/C.32.LCA__005_solution.md"
commit_sha: "d3212970e4c6348277db705d37a2d7ec3b9ef787"
heading_path:
  - "C.32.LCA — Construct and Compare a Control Architecture"
  - "C.32.LCA:4 — Solution"
line_start: 82424
line_end: 82797
dependencies:
  - "A.3.3.PI"
  - "B.2.5"
  - "C.30.LCA"
  - "C.32"
  - "C.32.MWA.PP"
keywords:
---

### C.32.LCA:4 - Solution

Construct the arrangement from the result and its causal dependencies, then compare the complete alternatives. The following sections explain connected operations; they do not prescribe a stack of controllers. Begin at the first missing contribution; retain an adequate model, decision or component result.

The architectural result changes the organization through which control occurs. **C.43** supplies the broader connection between the current situation, possible continuation, choice, realized influence and revision; use it directly when those answers can be joined within an adequate existing arrangement. The present Method constructs an arrangement when that joining requires different information, timing, allocation, means or interaction. Its result then returns to the ongoing control question.

#### C.32.LCA:4.1 - Recover the controlled situation and the consequence that matters

State what is meant to change, for whom, by when, and within which protected conditions. “Make the system faster” leaves the decision unresolved. “Reach the receiving position within two updates without exceeding the actuator limit” identifies a result and a constraint. “Have the approved panel installed by 16:00 without spending an unauthorized budget” identifies a different result and different conditions.

Identify the acting participants, the subject affected, the available interventions, and the observations that can inform their selection. Recover what an existing arrangement does from an actual consequential episode or an adequate model. For a proposed arrangement, explain the intended dependence without describing it as already operating.

For a proposed feedback arrangement, specify which later intervention can depend on an observation returned from the controlled system, and how the intervention can affect that system. For an operating arrangement, establish when that dependence was in use. **B.2.5** develops the supervisor–subholon claim when an acting system supervises identified holons. It recovers the observation, the influence returned to each holon and the facts coupling that return to its observation. A dashboard can supply a useful reading before anyone has decided how to act on it.

Keep the selected structure and its representation distinct. **C.30.LCA** helps recover the observation, command, reference, feedback and timing relations represented in a view. Use those relations as inputs, then examine their consequences below. An organizational chart may omit an external supplier who controls a needed release; including that relationship does not make the supplier part of the enterprise.

#### C.32.LCA:4.2 - Separate the goal, its realization and the right to revise it

Distinguish the intended outcome, the constraints that remain binding, and the choices available within them. A destination, an allowed operating region, a customer commitment and a preferred cost are different inputs to a decision. Some are negotiable by the present participant; others must be retained or returned to someone with the relevant authority.

Three changes often require different treatment:

- **Change the immediate action while preserving the goal.** Correct a disturbance, choose another route, reschedule an available resource or use an already qualified fallback.
- **Change an operational goal within the current mandate.** Select the next job, change a waypoint or choose among already authorized service priorities. Recompute the consequences for the work that depends on the earlier choice.
- **Change the mandate, promised result or architecture.** Renegotiate the deadline, remove a required output, obtain a new allocation right or change the available means. Include the time and conditions needed to make that change effective.

These are choices, not necessarily three organizational levels or three people. One actor can perform several of them; different actors can participate in one choice.

Construct the return from infeasibility to goal revision. Identify the observation or forecast that makes the present goal doubtful, the alternative outcomes still available, and who can select among them. Include the receiving work affected by that revision. A planner's failure to find a plan is evidence about that search under its conditions; it is not, by itself, proof that no feasible plan exists. A physical bound or an exhaustive argument can establish a stronger impossibility result.

While the revised decision is unavailable, specify the continuation that remains permitted. Continuing, holding a command, reducing demand, switching to another qualified method or stopping can each be right under different subject conditions. Stopping is not automatically safe: an aircraft, a chemical process and an unfinished organizational obligation have different consequences.

#### C.32.LCA:4.3 - Construct the information that makes the decision possible

Begin with the future distinction the decision needs. To decide whether work can finish today, a count of unfinished jobs may be insufficient if their remaining effort differs. To constrain a moving system, the last reported position may be insufficient if motion since that observation is unknown.

Specify the state, transition account and future input assumptions used by the prediction. Retain pending actions, occupied resources or accepted commitments when their differences change the continuation. Separate the subject's state from the information available about it.

Use **A.3.3.PI** when the retained information needs construction or repair. Compare two admissible situations that the proposed description merges, under the same future inputs and change rule. If their decision-relevant continuations differ, preserve the missing distinction, use sufficient history, or propagate a set or distribution of possibilities. A bound can settle the decision without identifying the exact state.

A forecast and a choice can need different information. If two possible states give the same record and lead to different outcomes under the same input and change rule, that record alone cannot determine the outcome. A single action might still secure the intended result in both states. To establish a guarantee, find an action that works across the entire group of states the decision maker still has to allow for (C.43:4.2).

Date an observation by when it describes the subject, not only when its message arrived. Bring it to the decision time using the known intervening actions and dynamics, or retain the uncertainty those missing facts create. If a model requires information that cannot arrive in time, compare a different observation arrangement, a more conservative action, another model or a different decision allocation.

Construct the forecast for the use. A one-step predictor repeatedly applied, a direct longer-horizon predictor and an upper bound can support different conclusions. The model used for planning may differ from the model needed to qualify rapid correction, but the correspondence between their inputs, outputs and retained distinctions must be explained.

Internal simulation and actual intervention supply different returns. A simulated failure can change the proposed action before execution. An observed result after execution updates the state estimate and may challenge the model. Do not count repeated replanning as progress in the controlled subject.

#### C.32.LCA:4.4 - Derive a division of decisions from the whole dependence

Start with a feasible incumbent or an account of the whole control problem. A division into layers drawn in a model can become a design alternative when the proposed participants can realize it. Ask which decisions need which observations, available actions, resources and time. Group decisions when their strong interaction makes separate choice costly or unreliable. Separate them when different information or response demands make one undivided computation or authorization path impractical.

Identify the controlled systems and their part–whole relations before attributing control functions to different scales. For example, a brief can require control of discharge pressure at a pump and of the combined delivery of the station containing it. Identify which commands can affect each required quantity. If the available actions are to vary pump speed and start a standby pump, try one controller choosing both commands from the available measurements. Compare that with a station planner setting targets for local regulators if the division could improve performance. A separate brief for one pump can also warrant several layers, for example observation, target planning and tracking. In either case, compare the interfaces and the attainable response under the required operating conditions (C.43:4.1.1).

For every proposed separation, recover the dependence it removes from local consideration. For example, suppose two devices share a power supply limited to 10 kW. Each local plan can meet its device's 8 kW demand while their simultaneous demands total 16 kW. Giving both plans a copy of the resource limit does not preserve the joint constraint.

Where the work permits different allocations or times, possible constructions include a shared allocation decision, fixed compatible reservations, a request-and-grant interaction, or staggered work. They have different waiting, utilization and change costs.

If both devices must draw 8 kW simultaneously, no allocation fits the 10 kW supply; change the available supply, the demand or the simultaneity requirement.

The same question applies to planning and tracking. A planner that ignores actuator effort or response delay can select references that its tracker cannot realize. Work back from the tracking error and actuator limits to the changes of reference the planner can request. Then work forward from the intended motion to the commands the tracker would actually receive. If they do not fit, compare changing the command, the tracking method or the requested motion. When changing the update interval, decide whether to keep the change per command or the rate of motion of the reference over time. Shortening the interval can raise the peak input the actuator must supply in the first comparison and lower it in the second (Library.Reference:6.3, [CAD.4:5.1](https://fpf.tools/CAD.4:5.1)).

**Can the participants make these decisions separately?** Identify the result the participants have to secure. If they promise delivery, follow the assignment through to who can actually deliver and by when. For each situation, find the combinations of actions that would secure that result. Can each participant select their part by a rule that uses only what they know at the time? Include prior agreements, past actions and messages received in time. A fixed rule gives that participant the same choice in situations they cannot tell apart, even when a colleague can.

For one decision with finitely many situations and actions, try one workable combination per situation. Include every possible set of reports in the situations you consider. Wherever a participant would have to act differently on identical information, try the other workable combinations. Look for one assignment that resolves these conflicts for everyone at once ([MMP.8:4.4](https://fpf.tools/MMP.8:4.4)). A conflict rules out the proposed combination of choices. To rule out the division itself, show why every permitted assignment would fail with that information. A single unavoidable conflict can settle this.

**How much choice can remain with each participant?** A rule prescribing one workable action may close a choice you meant to delegate. Ask *what must still be possible, for whom, after which earlier decisions?* For a single decision by each of two participants, put the first participant’s options in rows and the second’s in columns. Mark the pairs that work. Which choices do you intend to retain? If a first choice you have to support has no suitable response, even knowing that choice cannot help. Resolve that conflict before comparing arrangements for the remaining choices.

* **Agree in advance, then let both choose freely.** Under each agreement, give each participant a list. Every pair they can make from those lists must work. Every pair you want to retain must be available under at least one agreement. Use [C.39:4.3.4](https://fpf.tools/C.39:4.3.4) to group the pairs and to test whether you could use fewer agreements. Establish who can arrange the agreement and how both will know which one applies.
* **Let the first choose, then leave every compatible response to the second.** Suppose the first sends a single message determined by that choice. The second has only this message and an agreed rule for finding the full list of responses. Compare two rows. If a response works in just one of them, one message for both would either offer an unsuitable response or suppress a suitable one. Give each distinct list its own message. This suffices and gives the minimum number of messages to distinguish under these assumptions. If only one suitable response is needed, rows can share a message whenever the entire group has a response in common.

**Example of the difference in a workshop.** A team can use the west, middle or east bay. Another team dispatches a cart before it can see the bay. All three carts are available and only reach matters. Cart 1 reaches the west and middle bays, cart 2 all three, and cart 3 the middle and east bays.

| Bay | Carts that can serve it |
| --- | --- |
| West | 1, 2 |
| Middle | 1, 2, 3 |
| East | 2, 3 |

If the first team chooses freely and one workable response suffices, always bring cart 2. No message about the bay is needed.

To keep all seven pairs available across jobs, the teams could agree before each job to use either the west and middle bays with carts 1 and 2, or the middle and east bays with carts 2 and 3. Within the chosen arrangement either team can choose without consulting the other. One such arrangement cannot keep both the west bay with cart 1 and the east bay with cart 3. It would also allow cart 3 at the west bay. Two suffice. Both allow cart 2 at the middle bay.

Now let the first team choose any bay. Leave the second team free to choose **any cart that reaches that bay** after the bay is chosen. At the middle bay, either earlier agreement would have ruled out a cart that works. To offer the full choice, the second team needs to distinguish three lists. A timely message naming the bay suffices. If the message arrives after dispatch and no other information is available, only cart 2 is sure to reach the chosen bay. The job is still possible, but the second team has lost the promised choice.

**Back to the design.** Check who can still make the promised choice at the last useful moment. When information can already be inferred from the assignment, a participant’s own observations or a remembered agreement, include it before counting messages. When participants change, establish how the next team can recognize and use the same agreement ([C.36:4](https://fpf.tools/C.36:4)).

**What would restore a workable division?** Who could distinguish the cases? Could that participant make the affected choice or supply the missing information before the choice falls due? Compare the delay and cost with changing the allocation so the local choice can stay the same. If a joint decision is proposed, establish how the necessary information reaches the joint decision maker and the resulting instructions reach the participants in time. For later choices, account for what each action changes in the system and what each participant can learn (§§4.6–4.8).

Recover functional contributions before assigning their bearers. Estimating state, choosing among goals, constructing a trajectory or work plan, correcting a deviation and handling an exception can each contribute without requiring a separate module, department or person. State the effect each must obtain, the inputs and initial conditions it needs, and the conditions it must preserve.

Then associate each contribution with a possible System or participant and the means through which that effect could be obtained. One bearer can carry several contributions; several bearers can cooperate in one contribution. Keep existence, capability, access and proposed allocation as separate claims.

A proposed observation layer can group the functions that combine readings into estimates for two regulators. This identifies the contribution both regulators need. To say **who supplies the estimates**, identify the proposed estimator in the design, or trace who actually produced the estimates in the installation. A department can commission an external estimating service, supply that service with readings, and retain the decision that uses the estimates. To place a supervisory decision in relation to both regulators, specify which setting each regulator must respect and how the setting reaches it. The two regulators can each regulate a separate load; a shared supervisor alone gives no precedence between them. Compare a central setting with local decisions coordinated by an exchange when the design brief leaves this choice open.

Construct the cooperation in both directions. Work back from the required intervention to the decision, information and means that make it possible. Follow each missing intermediate result to a possible producer.

Then follow a consequential demand forward from the available observations and initial conditions: what changes, what becomes usable next, and how those changes obtain the receiving effect. Explain where contributions must coincide, wait or retain a result between updates. A state estimate that expires before authorization, or a command whose execution has no available bearer, defeats that candidate even if every named function is sensible.

**C.32.MWA.PP:4.3–4.7** supplies the general construction across Method, Work, performer, means and allocation structures, including their joint demands. Use that account where the proposed division leaves performance or support unresolved.

For control, connect the source of the reference or input to the decision, the permitted influence and the means by which it reaches the subject. For a proposed feedback path, also trace how an observation returned from the subject can affect the next decision. Change the division or its realization where it leaves a needed connection open.

For each candidate, explain how a local result becomes usable by the next participant and how a consequential limitation returns. The result is a candidate arrangement with an operating mechanism, not a collection of independently desirable boxes.

##### C.32.LCA:4.4.1 - Can the team still do every job it could guarantee before?

A new instrument, reporting rule or division of access may work for today's job. You may also be choosing equipment on which the team will take jobs you cannot yet list. What can you promise about the whole range?

**First decide what has to survive.** If you know the jobs, use §4.4 on each. Include their combined demands if the team must do several at once. Use the comparison below when you want to keep the ability to meet *every* guarantee of the following kind.

* Keep the participants and possible situations fixed. For each job, specify what each participant can choose and which combinations of their actions succeed in each situation. Compare the old and new ways of observing on the same job. A job can have several successful combinations in a situation.
* The team knows the job when agreeing on its rules. Each participant then makes one choice using only their own information. Call everything they can distinguish in time their **reading** here. Include what they can recall and infer, and any messages already received. Within each arrangement keep the possible readings in each situation fixed across jobs. A rule may use the agreed job, but choosing a rule cannot change which readings arrive. Participants cannot confer after these readings arrive.
* Consider finite sets. Allow any local rule assigning one action to each reading. A guarantee means success for every possible combination of readings in every situation. When comparing across jobs, allow the sets of actions and the combinations that count as success to vary.

**Work backwards from a rule that used to succeed.** What could we give it in place of its former inputs? We need only inputs on which the rule was guaranteed to work in the actual situation. If we can design the conversion before we know which rule we will be using, we can serve a whole class of jobs.

1. For each situation, list the combinations of readings that could occur together under the old arrangement. Do the same for the new one. Include every possibility, including a missing report if that can happen. Check that both arrangements cover every situation in the comparison.
2. Make a row for each situation and possible new combination in it. Give each participant a column. For each distinct new reading in a column, leave a blank to fill with an old reading. Link all occurrences of the **same blank** for that participant across the rows, even across situations. The other participants might see something different there.
3. In each row allow just the old combinations for that situation. Try filling a row with one of them. Follow each filled blank to the other rows that use it. Cross out combinations there that disagree. If a row runs out of combinations, undo that trial and try another. A complete filling gives a conversion each participant can make locally. To establish impossibility, rule out all fillings. Stopping a search early may leave the question open.

**Why does this settle so many jobs?** If the blanks can be filled, give each participant their conversion and their former rule for the job. Whatever happens, together they will use a combination of inputs on which the old rules succeeded in that situation. They need never know which situation it is. The converted inputs are for choosing actions. To establish what the old instruments actually reported, you would need evidence of the past.

**What could we lose if the blanks cannot be filled?** Construct one job. Each participant must output a value from their old set of readings. In each situation accept just the combinations the old instruments could have produced together there. Under the old arrangement everyone could simply repeat their own reading. Under the new one, any successful rules would fill the blanks. Thus this very job is lost. If the work you care about excludes that job, you may still be able to keep every guarantee you need. Return to the actual jobs before rejecting the change.

**Example of a loss that neither local checks nor a central check reveal.** Two technicians set the ends of a connection. Each chooses 0 or 1. A straight connection needs matching settings, a crossed one needs different settings. Each technician sees just the bit at their end. The first bit in a pair is what the first technician sees.

| Connection | Possible old pairs | Possible new pairs |
| --- | --- | --- |
| Straight | 00, 11 | 00, 01, 10 |
| Crossed | 01, 10 | 11 |

Previously each technician could copy the local bit. With either system someone seeing both bits could tell which connection was in place. Each technician alone sometimes knows more now. Seeing 0 establishes a straight connection, whereas neither old bit alone ever settled the question.

Try to keep the settings equal on 00, 01 and 10. From 00 to 01 the first technician sees no change, so the second must choose the same setting for both readings. From 00 to 10 the same argument fixes the first technician's choice. They must therefore match on 11 too. This job is the test job itself.

**Does either arrangement cover everything the other can do?** Try the reverse comparison in this example. Suppose both technicians must choose 1 on a crossed connection, and at least one must choose 0 on a straight one. With the new instruments they can copy their bits. With the old instruments each might see either bit on a crossed connection. Both would have to choose 1 whatever they saw. Each arrangement supports a job the other cannot guarantee.

Return to the job of matching or differing. If the second bit can reach the first technician in time, have the second always choose 0 and the first choose 1 only on 11. The resulting settings 00 and 10 also serve as possible old inputs. This one change restores the guarantee for the whole class. It settles the second technician's setting for this job in advance.

**Back to the architecture.** When a conversion fails, use the repeated readings that forced a conflict to locate a choice worth moving or a difference worth communicating. Try the revised arrangement across all rows. If the old arrangement gave just one combination of readings per situation, each participant need only recover their own old reading. With several possible combinations, the dependence between them can decide the result.

If everyone retains access to their actual old readings in time and only gains further information, one way to keep the guarantee is to use just the old readings. This establishes that a suitable rule exists. To retain a particular controller, also check how it responds to the extra information. A controller that acts when any message is present at decision time can react to a new message that the proposed rule would ignore (B.1.5.RS §5.4). In the example with two technicians the new instruments replaced the old ones. We also saw why the reverse comparison can give a different answer. With the same participants and situations, conversions can be composed. Mutual conversion groups arrangements that support the same guarantees in this class ([C.39:4.3.5](https://fpf.tools/C.39:4.3.5)). Recheck actual time, authority, equipment and load before relying on the proposed rules. For expected performance, recover the frequencies as well. If a participant can change what another will observe next, follow the possible histories through the later choices ([C.43:4.3](https://fpf.tools/C.43:4.3)).

**Could one message restore the guarantee?** Choose a sender and a recipient. Suppose a single reliable message can arrive before the recipient chooses. Allow only the sender's reading to determine the message. First suppose the recipient can also see the sender's reading in full. Keep every other participant's information unchanged. Repeat the test with the recipient given one blank for each distinct pair of readings. If even that fails, no message computed solely from the sender's reading can do better under the same conditions.

If it works, how much does the recipient need to hear? Take one successful filling. Compare two sender readings. Could both occur with the same recipient reading yet call for different entries in the recipient's column? If so, give them different messages. Group sender readings so that no such pair shares a message. This suffices because for each possible message and recipient reading the entry is now unambiguous. The same calculation works for a specific job with actions in place of old readings.

Compare alternative fillings too. Permitting another suitable response may let the sender combine groups. For a small problem, try grouping the sender's readings first. Allow the recipient to use the group and their own reading. Repeat the original test, starting with one group and trying every grouping of that size before increasing the number. The first success gives the minimum number of distinct messages in one reliable transmission. A single group needs no transmission. Check the time, cost and permission to send each proposed message.

**Example of the cost of leaving a choice open.** Return to the two technicians with the new instruments. One message can go from the second to the first. For the original job, send the second bit. This takes just two possible messages. The failure without communication showed why one would not suffice.

Now let the second technician freely choose either setting after seeing the local bit. The message can follow that choice, in time for the first technician to respond. The sender can now use both the local bit and the chosen setting. What must the message convey? Write the first technician's required response for each of the two bits they might see.

| Second bit | Setting freely chosen at the second end | First must choose on seeing 0 | First must choose on seeing 1 |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

No two rows can share a message. Pick a column in which they differ. On that reading, the first technician would need different settings on identical information. Four messages suffice by sending the row. If the second technician sends the message before making a free choice, even a longer message cannot reveal that later choice.

**Back to design.** Decide whose options you intend to keep and until when. Then compare paying for an earlier agreement, changing the channel and moving the decision. If a channel closes before a choice is made, sending faster still cannot convey that choice.

##### C.32.LCA:4.4.2 - Can we still make the earlier choices in time?

A team may have to commit to a course of action before the last report arrives. With the completed records in hand you might be able to tell how the old instruments could have guided each decision. Could you have supplied those readings as the work unfolded?

**For a particular job**, take the first decision affected by the change. Which possibilities could the participant still be facing at that point? Try a choice they could make in all of them. Carry that same choice into every continuation where they made it. Work out what they can learn before their next decision and which responses are still possible given what they have already done. If no response at a later decision can protect the guarantee for all the cases still possible there, revisit an earlier choice. Use C.43 §4.3 when the choices themselves change the reports that can arrive. To keep a particular control rule in service, check the choices it actually prescribes (B.1.5.RS §4.3).

**Example of a commitment that a complete record hides.** A laboratory must name one of two thresholds before a reading arrives. It must then say correctly whether the sample reaches the named threshold. The sample stays unchanged. Either threshold is acceptable, but the laboratory cannot change its selection after seeing the result. The old meter announces which threshold it will test and later gives the answer. It can select either one. The laboratory names the threshold announced and passes on the result.

A proposed meter will choose a threshold independently of the laboratory's declaration and report only yes or no after the declaration. The laboratory has no other evidence of that selection or of the sample value. Each meter can use either threshold in each range.

| Sample value | Answer for the lower threshold | Answer for the higher threshold | What the new meter may report |
|---|---|---|---|
| Below both | No | No | No |
| Reaches only the lower one | Yes | No | Yes or no |
| Reaches both | Yes | Yes | Yes |

After a yes, the laboratory knows the sample reaches the lower threshold. After a no, it knows the sample falls short of the higher one. So it can always produce a possible old record after the test. Either threshold alone would also be a possible first announcement in every range.

Try committing to the lower threshold first. A no then leaves both the first and second rows possible. They require opposite answers for the lower threshold. Commit to the higher one instead and a yes leaves the second and third rows in conflict. The laboratory has run out of choices. A later reconstruction silently changes which threshold it named earlier.

**What can we change?** Let the meter announce its selection in time, let the laboratory specify which threshold the meter tests, or obtain agreement to name a threshold only when reporting the result. The last change alters the job. For a job that only asks the laboratory to state one true threshold comparison after the reading, the proposed meter already suffices.

**For a family of jobs**, extend the test in §4.4.1 when the possible sequences of readings in each situation are fixed independently of the job and the actions. Keep the same participants and decision times. Allow a finite sequence of choices, finite possibilities, memory of earlier local readings and choices, and any local rule using them in time. Include missing reports as possibilities. Each job specifies which joint sequences of actions succeed in each situation. The participants know the job before starting and cannot exchange further information.

* For a small explicit problem write down the possible sequences of readings under each arrangement for each situation. Include which readings arrive together across the team.
* For each participant fill in one old reading at each decision time using only the new readings that participant has received so far. Wherever that participant has the same history up to that time, enter the same value, even when the later reports differ.
* Require the entries along each possible new sequence to form one possible old sequence for that situation, across all participants and times. Try alternatives for an earlier entry if it leaves no way to finish. A search cut short can leave the answer open.

A consistent conversion lets each participant feed the converted readings to the old rule at the right times. The resulting actions will follow one of the old possibilities in the actual situation, so every former guarantee carries over. Conversely, include the job of announcing each local reading as it arrives. Accept just the joint sequences the old instruments could produce in that situation. The old arrangement can do this job. Any new rules that succeed at it supply the required conversion, since their earlier announcements are themselves determined by their local histories. This proves necessity when the family includes that job. For a narrower promise, test the jobs it actually covers.

**When the histories are too numerous**, propose a conversion the participants can actually carry out. Try to find one attainable history on which it violates the old constraints. To prove it works, an invariant relating the two arrangements may suffice. Establish it initially and show that each next observation permits the prescribed local updates while preserving the joint relation and the old sequence requirements. If you need only one job, try preserving its required result directly. Failure of a particular conversion does not exclude that simpler option.

**Return to the installation.** If the conversion fails, look for a commitment that would have to change in light of later news. What distinction would have to reach which participant before that commitment? Recheck the changed arrangement, including the time and resources for making the conversion. A possible old reading used to select an action cannot attest to what any instrument actually measured.

##### C.32.LCA:4.4.3 - Where will we need to adapt the new readings?

Several receivers rely on the equipment you plan to replace. Even if you can preserve every guarantee with access to all the receivers, which ones do you actually need to reach? Name the receivers you would like to leave untouched. Can you make the whole arrangement work with the new readings going straight to those receivers?

**For the job at hand**, start with each receiver you plan to leave untouched. For each possible reading, enter the action its installed rule prescribes. Include the response to a missing report where relevant. At the other receivers, what can you actually change? If you can only adapt an input, choose what to send and follow it through the installed rule (B.1.5.RS §4.3). If several rules fit the observations, a guarantee requires one repair that works for every combination of rules still possible when you commit to it. Check the decisions together under §4.4, with the information, time and authority available to each participant.

**To keep every working set of old rules** for the family of jobs in §4.4.1, suppose we can fit a local adapter before each receiver we are allowed to change. Each receiver still runs its old rule. At a receiver we leave alone, the new reading uses the old set of input values and passes straight through. At the others we may use any conversion allowed in §4.4.1.

In the table of possible readings, fill each entry for a receiver you leave alone with the new reading itself. Can you fill the remaining columns so that the team always gets a possible old combination for that situation? A filling gives you the adapters. They work even if you do not know which of the successful old rules the team will use. Conversely, consider the old rules that simply passed on each reading for the test job in §4.4.1. The untouched receivers must now pass on their new readings. Success with these rules supplies exactly such a filling. This last argument needs the promise to include those rules on that job.

**How to choose where to intervene.** First make sure a repair exists when you can use every permitted change. Then try leaving a group of the modifiable receivers untouched. Allow all permitted changes elsewhere. If you can prove that no repair works on those terms, every repair must change at least one member of that group.

To narrow the conflict, allow a change at one more receiver in the group. If a repair is still impossible, keep that permission. Otherwise restore the restriction. Try each member in turn. Look for a set of receivers that includes at least one member of each conflict you have found. Try the whole design again with changes allowed only at the selected receivers. Another conflict may emerge. B.5.QD.CF:4.3 shows how to use each failure to reconsider where to intervene. This works while granting permission leaves all former options available.

**Example of two repairs that involve different receivers.** Three receivers A, B and C each copy an incoming bit to a switch. In one operating mode all switches must agree. In the other, A and C must agree and B must differ. No receiver sees the mode. Before the replacement, the incoming bits always give a permitted setting. Either permitted combination can arrive in each mode. A replacement reverses the bit sent to B. The only permitted changes are local adapters, one per receiver, each able to map its incoming bit to either value.

Leaving A and B alone fails in both modes, whatever C does. Leaving B and C alone fails for the same reason. If you can reach B, reverse its bit again. If B is sealed, you must change both A and C. Reversing both bits works. All three switches then take the complements of their old settings. In each mode that combination was possible before.

When both repairs are available, each receiver can stay as it is in some repair. The two repairs preserve the required agreement and disagreement. A record of which switches agree cannot distinguish the repairs. For the same transmission, compare the bit sent towards A, before any local adapter, with A’s switch setting. A match identifies the repair at B. A mismatch identifies the repair at A and C.

Now suppose we must reproduce the particular bits sent before reversal. Treat the two original triples in each mode as different situations. Each now allows just its original setting. Reversing A and C fails this test.

**Return to the installation.** Arrange access for a combination you have shown will work. Verify the timing, authority and resources for fitting and using the adapters. Keep the reason each group of restrictions prevented a repair. If the only change is losing access to a receiver, those conflicts still constrain the choice among the remaining repairs. If a new option lets you change the signals at their source, which arguments for adapting inputs at the receivers still hold? When a change affects what others can observe, rebuild the table or follow the resulting histories (§4.4.2 and C.43:4.3).

#### C.32.LCA:4.5 - Compare architectural alternatives

Retain alternatives that change the mechanism, not just the labels. The following are recurring choices, not an exhaustive classification.

A command or reference governor adjusts the requested input to an already qualified closed loop using its current condition and applicable constraints. It is an alternative to redesigning that loop.

| Alternative | When it can answer the question | Cost or limit to examine |
| --- | --- | --- |
| One controller or one timely decision point | The needed information and action rights are available together, and the computation or decision fits the useful window. | Information collection, scarce attention, computation and response delay can become limiting. |
| An already qualified loop with a command or reference governor | The loop's response is adequate, but requested commands can violate its qualified conditions. | The governor can delay or alter the requested outcome; it needs an applicable model and admissible initial situation. |
| Layered planning and correction | Different decisions need different horizons, representations or response times, and an interface can preserve their dependence. | Model mismatch, stale information, repeated computation, interface constraints and delay must be included. |
| Local decisions with coordination of shared conditions | Participants can act independently within allocations or agreements, while specified interactions need reconciliation. | Negotiation, conflicting commands, duplicated reservations and unavailable authority can defeat apparent autonomy. |
| Change the work or the physical arrangement | Removing a dependency, changing a capability or changing the demanded result costs less than coordinating the existing arrangement. | Transition cost, lost flexibility, changed commitments and consequences for other users remain part of the comparison. |

Use **C.32** to develop the candidate palette when several structures change together. For an identified conflict across scopes, **C.32.MLAO** helps generate alternatives that reduce it while exposing the burden moved elsewhere. Bring those candidates back to the information, timing and joint-condition construction here.

For a planner supplying targets and a regulator tracking them, assess prediction error where it affects the target and tracking accuracy where it affects the resulting motion. Other functions may call for semantic understanding, search quality or adaptability. Compare the required characteristics under the resource conditions. A rule such as “strategy is slow” is a possible arrangement, not a substitute for that comparison.

#### C.32.LCA:4.6 - Construct the exchange that makes the parts work together

For each consequential connection, explain what the sender supplies, how the receiver interprets it, which action it can change, and which limitation or result returns. Specify the semantics before choosing a message format or transport.

A target value, a trajectory segment and an instruction to achieve an outcome impose different work on the receiver. A target may be held until replaced; a segment can specify its evolution; an outcome request can leave the means open. Determine which interpretation the receiver can realize and which uncertainty remains with the sender. In a technical realization, hold, reset, interpolation and delay rules can change the closed-loop dynamics.

Keep the following meanings distinct when the receiving action depends on them:

- an observation or estimate of what is the case;
- a prediction of what could or is expected to happen under stated inputs;
- a decision selecting a continuation;
- a command or request addressed to a participant;
- an accepted commitment to supply a result under conditions;
- a report of the action or result that occurred.

A decision does not necessarily authorize its recipient, and a request does not establish acceptance. An organization may require an explicit commitment; a technical protocol may instead have a specified execution rule. Construct the connection that governs the case.

Early communication is useful when a receiver can do worthwhile preparation before the final result exists. Name that preparatory action, the information it needs and its reversibility. Reserving a test slot can reduce later waiting while displacing other work. Preparing material can save time while creating waste if the intended design changes. Compare those consequences with waiting for confirmation; do not treat earlier messages as a free acceleration.

Include the response to change. If a plan, estimate or commitment is replaced, identify which pending action must be cancelled, revised or allowed to finish. Distinguish a message received from a message interpreted and used. Where conflicting editions would change execution, establish which instruction applies and how the recipient learns of its replacement.

Connect the proposed exchange to effective action. Identify who can request the result, who can commit the affected means, who can perform the work, and who can accept or return its result. For the needed contribution, state the supplied result, usable inputs, scope, time window, acceptance conditions and response to refusal or failure. A participant's right to choose an action and another participant's commitment to carry it out are distinct conditions; either can be missing.

Use **C.32.MWA.PP:4.7–4.9** to construct and compare the joint workload, commitments and transition. Reuse existing effective arrangements whose scope and conditions fit. When a new permission, reservation or agreement is needed, identify its owner and the obtainable act that could establish it, including the time and participation required. Keep the candidate conditional until that act and its conditions are established. A design specification explains the intended relation; the actual authorization, acceptance or provision supplies a different fact. Return those effective conditions, or their unresolved remainder, to the timing analysis and continuation choice.

#### C.32.LCA:4.7 - Derive timing from the action window

Start from the last time at which an action can still obtain the required consequence. Work backward through the necessary detection, communication, decision and execution. Include waiting for an available processor, person, authorization or resource, not only active processing time.

For a serial path with applicable upper duration bounds, a sufficient timing condition is

$$
t_{\mathrm{change}}+
L_{\mathrm{detect}}+
L_{\mathrm{deliver}}+
L_{\mathrm{decide}}+
L_{\mathrm{execute}}
\leq t_{\mathrm{needed}}.
$$

Each bound must cover its whole contribution under the compared conditions. Periodic observation contributes the worst wait until the next observation as well as the observation work. A computation bound must include the resource arrangement under which it can be achieved. A decision bound must include the availability of a participant with the required authority.

This sum applies to the stated serial path. For work that overlaps or returns to the same resource, follow the actual occupations. Reconcile different names for the same person, device or capacity before assigning intervals. For example, a machine may continue a cycle after its operator is free. Reserve the machine for the whole cycle and the operator for the time they attend it.

**When can you release a resource still in use?** Work back from when it has to be ready for the new job. Allow time to reach a stopping point, preserve the unfinished work, transfer the resource and prepare it for use. Check when the interrupted job can resume and what it can still deliver ([OPS.8.2:4.2](https://fpf.tools/OPS.8.2:4.2)–4.5).

**Which part of the work needs to wait?** For each input and permission, find the first operation that depends on it. Is it needed to begin, to continue past a particular point or to release the result? At a join that needs all the outputs, allow time for the joining operation itself after the last of those outputs becomes available. Earlier work can proceed if the participants are free to do it and can still complete the job. [OPS.10.2:4.2](https://fpf.tools/OPS.10.2:4.2) shows how the answer changes the schedule.

Place the operations in intervals when the people and means they need are available together. Preserve any uninterrupted duration, overlap, synchronization and recurring demand the work depends on. Use **C.32.MWA.PP:4.7** to check the combined workload and commitments.

A failed placement rejects that schedule; it does not prove that a different order or allocation is impossible. A necessary bound can establish a stronger rejection: required occupation exceeding the available qualified capacity in the same window cannot be repaired by rescheduling within that window.

For example, two otherwise parallel branches each require ten minutes from the same editor before their outputs can be used together. With one continuously available editor and no other required work, serializing the two edits gives a twenty-minute completion. Both editing jobs become ready to start at the same time. A deadline fifteen minutes later is impossible under those conditions, although either branch alone fits. A second qualified and authorized editor, a changed operation or a later deadline changes a different premise of the construction.

Retain a timing summary only when the receiving answer follows from what it keeps. Total free time can conceal incompatible windows; an average rate can conceal a late individual response. Derive the response time or useful bound from the retained dependencies, availability and occupation conditions. If two allowed arrangements share the proposed summary but give different answers, retain the distinguishing condition, derive a bound that covers both, or restrict the claim.

Identify the end event the recipient relies on. Completion of an intervention and receipt of its confirmation may have different deadlines. If the receiving decision needs confirmation, establish how completion is detected and when the signal or report reaches the controller, team or individual responsible for acting on it. Where a particular person must acknowledge it, establish that acknowledgement. If only the physical completion has a deadline, later evidence can establish that the intervention met it.

Failure to find such a pair does not establish sufficiency. The timing-summary test specializes the information question in :4.3 to the time and capacity needed by the control decision. An average duration does not establish a worst-case deadline.

Choose an observation or decision rhythm from how rapidly a consequential difference can develop and how long a useful response takes. Periodic checking, event-triggered messages and prediction of an approaching limit are alternatives. An event trigger needs an obtainable detector and a response route; otherwise “notify on exception” supplies no timing result.

A station planner that revises its target every five minutes for the next hour has a five-minute update period and a one-hour planning horizon. For the pump regulator, measure the age of the pressure reading when the command is applied. For the station response deadline, identify the triggering event and the required physical response. C.43:4.5 works through a pressure crossing and drive deceleration with specified sampling and command-update intervals. Changing one quantity may change model error, computation, communication load or the available response. Recompute the affected dependence rather than assuming that more frequent updates are better.

Before the next update, specify what the current action may do and why that continuation remains acceptable. If a premise can fail sooner than a response can arrive, obtain a local protective action, shorten the exposure, change the observation or reduce the promised operating region. A monitoring arrangement cannot protect a condition it notices only after the last useful action.

#### C.32.LCA:4.8 - Establish joint conditions and a usable continuation

For each relied-on component or participant result, state its inputs, operating conditions, output and limits. Then check the connection in both directions: does the supplier's result satisfy what the receiver needs, and can the rest of the arrangement keep supplying the conditions on which that result depends?

Begin with a jointly possible situation. Two controllers can each require the other to have already restored the shared condition. Two teams can each promise to start when the other releases the only specialist. Such mutual expectations supply neither an initial action nor a continuation. Construct an initial allocation, a compatible joint condition or another arrangement.

Next follow a consequential action or change through the whole. Establish what remains true, what must be updated and what is available next. For a promise about recurring work, start the next job from a state in which the preceding job can leave the shared means. A rule or bound can establish continued feasibility if the work can start under its stated conditions and every permitted transition leaves the next job with what it needs. A record of one execution can settle what happened on that occasion.

For a modeled controller interconnection, derive or obtain the joint dynamics rather than combining separate stability labels. Include reference changes, state estimation, hold rules, actuator limits and computational delay. A technical result can establish an admissible region, an error bound, recursive feasibility, stability or goal attainment; retain the property established. These results are not interchangeable.

For example, an invariant error bound can justify a margin in a planner constraint while leaving the question of reaching its goal unresolved. A continuous inequality proved only in a region applies until the first exit unless remaining in that region is established separately. Under mode switching, one invariant set respected by every allowed transition is a sufficient condition; different invariant sets for individual modes do not establish safe transitions between them.

**Can the team rely on a promise?** In an organization, identify who undertook to supply the result and who would actually perform the work. Can the performer do the work with the means available and within their authority (§4.6)? What other commitments could this work jeopardize? A promise can still stand when the means to keep it have been lost.

**Now take the performer's place.** What will you know when you have to decide? Try an action you could take then. Could you have exactly that information and yet lack permission to act, miss a deadline or prevent the team from delivering? If so, try another action or find out what would let you tell the cases apart in time. A standing rule may let you decide as soon as you recognize the case. If someone else must grant permission, work back through their decision and the time to learn its outcome (§4.7). For separate decisions, test everyone's rules together against the promised result (§4.4).

Establish how the team will handle a missing input, a refusal, a changed priority or a missed opportunity. To guarantee a deadline, justify the bounds on duration and the availability of the people and means. Otherwise say when the plan can work and what remains uncertain.

Choose the fallback for the protected result. Keeping a previous command can work only while its qualifying conditions remain true. Escalation can work only if the recipient can decide in time. A replacement performer can work only with the required competence, access and capacity. Compare these as continuations, not names in an exception list.

If the joint conditions cannot be established, return the unresolved or conflicting dependence. It may justify a different interface, smaller demand, different allocation, additional observation or a revised goal. Keep independently usable component results.

#### C.32.LCA:4.9 - Qualify learned contributions by their function

Learning is one way to obtain a contribution to the arrangement. Identify which contribution it supplies. A learned state estimate, forecast, action policy, representation or optimization surrogate has different inputs, outputs and failure consequences.

For a predictor, qualify the output, horizon, available observations, future-action assumptions and error relevant to the receiving decision. For a policy, qualify the actions it can select, the states and instructions it can receive, and the constraints of the actual subject. Agreement with recorded demonstrations and a useful closed-loop result are different tests.

Keep training, inference and online adaptation separate. A policy trained slowly can execute rapidly. An online update can change the policy while its input and output formats remain unchanged. Determine whether the relied-on error, timing or constraint result continues to apply to the updated component.

Compare the learned contribution with an adequate programmed or conventional controller at the same receiving use. Include data acquisition, training or calibration, inference resources, monitoring and recovery in the whole cost. Prefer the learned option when its supported capability changes the result enough to justify those burdens, not because the architecture contains a neural network.

If a separate filter or supervisor modifies a learned command, qualify the resulting combination. The modified command can preserve one constraint while changing a tracking or progress result. A human fallback also needs detection, sufficient time, usable information and authority.

The output of this operation is a qualified component use or a named missing result. It is not a general method for training every controller. When the application needs a bound that the learned supplier has not established, compare a narrower operating region, an applicable protective construction, a different supplier or a weaker warranted claim. Do not silently replace the missing bound with average benchmark performance.

#### C.32.LCA:4.10 - Compare the whole arrangements and the work of changing them

Compare candidates for the same required outcome, external demand and disturbances over comparable horizons. Hold baseline resources and information conditions comparable. Where a candidate changes sensing, provision, authority or timing, include the work of obtaining that change and the conditions under which it can operate.

Separate an unavailable candidate from a costly feasible one, and both from a candidate whose consequential premise remains unknown. Compare the coordinates that can change the decision: useful result, delay, constraint exposure, effort, computation, scarce capacity, participant burden, flexibility and recovery. A mathematical optimum remains relative to its model and objective; a project choice also has to respect its obligations.

Include the transition. A new controller needs initialization and an admissible switch. A new organizational allocation needs effective authority, informed participants and preserved obligations. Existing work and performed history do not disappear when the new arrangement is selected.

**C.11** supplies a reasoned local choice among the explained alternatives. The right to commit resources or direct action remains separately established under the permission and agreement relations. Use **C.11.DUA** when the value of another observation, calculation or trial is itself unresolved.

A constructed case can justify a conditional proposal. An effectiveness claim requires evidence from its intended use. Do not require a new trial when existing adequate evidence settles the decision, and do not count a simulated or taught example as operational evidence.

Return the chosen alternative, accepted trade-off and conditions of use to the receiving engineering or organizational decision. If only a candidate comparison was requested, it can finish here without authorizing implementation.

#### C.32.LCA:4.11 - Make the result usable and revise the affected dependence

Explain the result in the ordinary form needed by its users. It must make recoverable:

- the intended outcome and protected conditions;
- the participants, decisions and available interventions;
- the information, exchange and timing that connect them;
- the jointly feasible conditions, continuation and exception response;
- the alternative, accepted cost and grounds of the choice when a choice was requested and made;
- the changed observation or condition that requires a different decision.

These are content requirements, not a mandatory record or a demand to model every relationship in the enterprise.

On new evidence, first identify the failed dependence. A fresh observation may only require a new state estimate. A different response can challenge the dynamics or capability. A blocked authorization can require a different allocation or commitment. A changed use can require a revised goal. Alter the architecture when the needed continuation cannot be obtained adequately within the existing arrangement.

Carry the change through its direct consumers. A new estimate can change the admissible command; that command can change arrival time; the changed arrival can defeat an organizational promise. Preserve unaffected results, and requalify the connections that changed.

