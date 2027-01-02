---
chunk_kind: "child"
pattern_id: "C.32.LCA"
pattern_title: "Construct and Compare a Control Architecture"
section_id: "C.32.LCA:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.LCA/C.32.LCA__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.32.LCA — Construct and Compare a Control Architecture"
  - "C.32.LCA:5 — Archetypal Grounding"
line_start: 89603
line_end: 89774
dependencies:
  - "A.3.3.PI"
  - "B.2.5"
  - "C.30.LCA"
  - "C.32"
  - "C.32.MWA.PP"
keywords:
---

### C.32.LCA:5 - Archetypal Grounding

#### C.32.LCA:5.1 - Retain a qualified loop and change how it receives targets

**Example of deciding what the planner can ask of a tracker.** For one axis of a robot, suppose the sampled position $x_k$ and the applied displacement $u_k$ obey the following simplified model in normalized units.

$$
x_{k+1}=x_k+u_k,\qquad
u_k=\tfrac12(r_k-x_k).
$$

The actuator condition is $|u_k|\leq0.06$, and the state must remain in $[-1,1]$. The state is available without delay or error in this first case. The controller computation fits each update. These are premises of the example, not claims about a physical device.

For a fixed target, the error contracts by one half per update. Nevertheless, if $x_0=0.5$ and a planner immediately applies $r_0=0.7$, the commanded input is $0.1$, outside the actuator limit. The separate tracking result did not qualify that reference change.

One alternative is to redesign the controller and planner together. To keep the controller, work back from the actuator limit $0.06$ through the gain of one half. The applied target must lie within $0.12$ of the measured position. Choose the admissible target closest to the desired goal $g_k\in[-1,1]$.

$$
r_k=x_k+\operatorname{clip}(g_k-x_k,-0.12,0.12).
$$

Here $\operatorname{clip}(a,l,h)=\min(\max(a,l),h)$. Substitution gives
$$
u_k=\tfrac12\operatorname{clip}(g_k-x_k,-0.12,0.12).
$$
Thus the actuator condition holds. The next state lies between $x_k$ and $g_k$, so an initial state in $[-1,1]$ stays there. This establishes the stated discrete constraints for this model. It does not establish intersample physical safety or a prescribed arrival time.

For the constant goal $0.7$, the first three applied targets are $0.62,0.68,0.7$. The corresponding inputs are $0.06,0.06,0.04$, and the resulting states are $0.56,0.62,0.66$. The planner can predict this progress from the starting state, the two rules and the model of motion. If it relies on the tracker to report progress, specify what the tracker returns and when.

Could the tracker make the same adjustment itself? With the same state, goal and timing, limiting the computed displacement $0.5(g_k-x_k)$ to $[-0.06,0.06]$ before issuing the command gives exactly the input above. The two computations produce the same sampled motion. A separate governor lets a designer keep an existing tracker unchanged. Combining the operations in the tracker can save an exchange if the tracker can use the goal directly. The equivalence depends on what each operation knows and when it acts.

Now request $x_2\geq0.68$ from $x_0=0.5$. Under the actuator bound, even an arbitrary control law can increase the state by at most $2(0.06)=0.12$, giving $x_2\leq0.62$. That requirement is impossible under the stated model and limit. The next choice concerns the deadline, attained position or available actuation; faster planning alone cannot obtain it. The participant authorized to change the demanded result must receive this bound.

Change the governor's observation condition instead. Suppose the governor receives only $\hat x_k$, with a qualified current bound $|x_k-\hat x_k|\leq0.02$, while the local tracker retains the original state-based feedback law. Limiting $|r_k-\hat x_k|$ to $0.12$ would allow $|r_k-x_k|=0.14$ and input $0.07$. A sufficient repair is to limit $|r_k-\hat x_k|\leq0.10$ and require $r_k\in[-1,1]$. Then $|r_k-x_k|\leq0.12$, while the original convex update preserves the state interval.

Can the governor always issue such a target? The actual position is in both intervals, though the governor may not know it. To pick a target using only the estimate, bring $\hat x_k$ to the nearest point of $[-1,1]$ if it lies outside. This moves it by at most $0.02$, within the $0.10$ allowance. For the target closest to the goal, clip the goal to the intersection of $[-1,1]$ and $[\hat x_k-0.10,\hat x_k+0.10]$.

The error bound must describe the current state. A bound for a stale measurement cannot be reused without accounting for intervening motion. If the tracker also loses its state measurement, its response equation and the convexity argument need reconsideration. Replacing it with a learned policy likewise reopens the calculation: the old response equation no longer supplies its proof.

A choice between the governor and joint redesign also needs the response, cost and changeover conditions of the redesigned arrangement.

#### C.32.LCA:5.2 - Obtain a timely organizational decision

**Example of deciding where authority and information are needed to meet a deadline.** An exhibition panel must be installed by 16:00. Under a constructed operating arrangement, the following bounds are available:

| Contribution | Upper duration and its conditions |
| --- | --- |
| Detect a material content change | 20 minutes, including the wait for the scheduled check and the checking work |
| Dispatch and deliver the complete change to the editor | 5 minutes through an available channel |
| Decide and send the approved file | 10 minutes, including waiting; the editor is available and the change is within the editor's authority |
| Receive the approved file, print and install | 25 minutes from dispatch, including transfer and all waits. The channel, material, access and installer are available. |

These contributions are serial. For a change at 15:00, the full bounds put detection by 15:20, receipt by 15:25, approval and dispatch for installation by 15:35, and physical installation by 16:00. A later change can still succeed when some operations finish earlier. The hour-long bound alone leaves that case open.

The useful state includes the current content, its approval status, the required materials and the availability of the people and means. “The file was sent” does not distinguish an approved file from an unapproved proposal, or a delivered message from one awaiting a decision.

Compare three changes to the arrangement.

1. **Shorten detection to five minutes.** If every other premise remains true, the bound becomes 45 minutes. This helps changes that occur by 15:15. It adds observation effort and does not repair a missing decision right.
2. **Authorize a defined local exception in advance.** If the change requires spending beyond the editor’s authority, the ten-minute decision bound loses its basis. Which purchases could still be made under the proposed limit? If one could use up the reserve needed for another panel, can the editor tell which funds are committed? Try the smallest spending ceiling that leaves a timely purchase protecting both panels for each change the editor can distinguish (§4.6). Does it also admit that competing purchase? The bound needs effective authority, available funds and a competent decision maker.
3. **Retain central authority and change the commitment or work.** Obtain an available central decision window, agree to freeze content earlier, use an already accepted substitute panel, or omit the affected panel where the receiving commitment permits it. Compare the changed result, delay and cost; these are not equivalent ways to meet the unchanged promise.

**Which event has to occur in time?** Consider the editor's authority in the second alternative. Suppose it covers extra expenditure on changes the editor receives by 15:30. A change received at 15:25 qualifies even if the editor sends the approved file at 15:35. Now suppose instead that the authority covers expenditure approved by 15:30 and the editor approves it on sending the file. To allow the full ten minutes, the editor needs the change by 15:20. With the same detection and delivery bounds, that moves the latest change covered by these bounds from 15:00 to 14:55. A particular change received at 15:25 could still qualify if the editor can approve and send the file in five minutes.

A forecast of a likely change can allow reversible preparation before approval. Establish which materials or capacity may be reserved, what another job loses, and how the reservation is released if the forecast changes. Printing an unapproved final panel is a different action with different consequences.

The installer checks the panel in place and reports completion or a problem to the coordinator. The table bounds physical installation. If the venue also needs confirmation by 16:00, include time for this check and report or establish that the approved release already covers them. If the report is missing, examine any other evidence of installation. Receipt of a confirmation is a separate result when the venue has commissioned it. One person may perform several contributions when the demands still fit. Their number does not determine a management hierarchy.

The timing implication is mathematical under its premises. Check any grant of authority against the act that made it effective and the event it covers. For a claim about actual work, use evidence of who acted, with what means and how long it took. A guarantee needs grounds for the bounds throughout the promised range (§§4.6–4.8). In actual use, distinguish a committed service bound, an empirical estimate and a planning assumption.

The same hour-long bound can cover another panel presented on its own if the path from the content change to physical installation includes all its work and waiting, with the same upper bounds, authority and available capacity. An added wait for material to set can break the bound even if the four operations take the same time. A promise to confirm completion needs a bound through confirmation. To promise two installations with overlapping windows, account for the shared editor and printer across both. One approval can serve both panels only when it covers both and arrives in time for each. Place the shared work and the remaining work on the joint schedule.

**Example of testing a proposed division of decisions.** Replace the last stage for one panel. Dispatch early enough for two authorized shops to receive the file and decide by 15:35. Exactly one must accept by then and install the panel by 16:00. A ready shop can print and install within 25 minutes of acceptance. An unavailable shop cannot meet the 16:00 deadline. At least one will be ready. Either may be the only one ready, or both may be ready. They decide simultaneously, each knowing only its own readiness.

If the only aim were a single acceptance, the first shop could always accept and the second always decline. To guarantee installation as well, each shop has to accept when it alone is ready. When both are ready, each sees exactly what it would see if it alone were ready. Both would accept. No pair of rules based only on these separate observations can ensure that exactly one shop accepts and can deliver on time. An authorized coordinator who learns both shops’ readiness and can assign the work in time could choose one ready shop.

Try giving the first shop priority. It accepts if ready, declines otherwise and sends its binding decision to the second. The second accepts if and only if it receives an explicit refusal in time. In that case the second must be ready because at least one shop is ready. This works if readiness holds and the second can act on the message by 15:35. Silence could conceal an acceptance. If delivery to both shops and this exchange through the second decision take up to five minutes after dispatch, allow 65 minutes in all. The latest content change covered by the new bound moves from 15:00 to 14:55.

To secure the deadline the shops need to coordinate their choices. In this arrangement the first shop’s binding decision gives the second shop all the extra information it needs. Compare the cost and timing of that exchange with sending both reports to a coordinator and waiting for an assignment.

#### C.32.LCA:5.3 - The smaller sufficient result

A machine already has an applicable controller, command range, state estimate, timing qualification and recovery procedure. The proposed change only redraws their representation for a maintenance team. Use C.30.LCA to make the obtaining relations and limits recoverable. Do not repeat architecture synthesis unless that reading exposes a consequential missing or changed relation.

Similarly, a team can retain an adequate allocation when a new report does not change any action, deadline or protected condition. More communication is not a required improvement.

#### C.32.LCA:5.4 - Which deadline belongs to which decision?

“Make the system faster” leaves the decision unresolved. “Reach the receiving position within two updates without exceeding the actuator limit” identifies a result and a constraint. “Have the approved panel installed by 16:00 without spending an unauthorized budget” identifies a different result and different conditions. To check the position requirement, follow the motion to the receiving position. For the panel, follow the budget authority and actual installation through to acceptance if that too is required.

**A pumping station.** Changing one pump’s speed can affect its discharge pressure and the station’s total delivery. Which of these can its regulator secure alone, and which depends on when another pump starts? Suppose each of two controllers may request 8 kW from a 10 kW supply. If they may request power independently and at the same time, both can ask for 8 kW even if both know the limit. Their requests then total 16 kW. Trace each request to what actually limits the draw. If either pump may take 8 kW without waiting for permission, check what keeps the other at or below 2 kW then. Both cannot have that freedom at once. If the job allows them to wait, try granting the larger share to one at a time and check both deadlines. Suppose neither may start until the other confirms it has released the supply, and neither can do that before running. Neither can start. Try a prior grant to one pump and check how long the other can wait (§§4.4, 4.8).

A station planner that revises its target every five minutes for the next hour has a five-minute update period and a one-hour planning horizon. For the pump regulator, measure the age of the pressure reading when the command is applied. For the station response deadline, identify the triggering event and the required physical response. [C.43 §5.7](https://fpf.tools/C.43:5.7) works through a pressure crossing and drive deceleration with specified sampling and command-update intervals. Even though the regulator and planner use different periods, shortening the planning period cannot by itself move a command slot. When can a change to the target still affect the command (§4.7)?

**Which resource is occupied?** A machine may continue a cycle after its operator is free. Reserve the machine for the whole cycle and the operator for the time they attend it. Conversely, two otherwise parallel branches each require ten minutes from the same editor before their outputs can be used together. Both editing jobs become ready at once. With a single continuously available editor and no other required work, they take twenty minutes. A deadline fifteen minutes later is impossible, although either branch alone fits. A second qualified and authorized editor, a changed operation or a later deadline changes a different premise of the calculation (§4.7).

#### C.32.LCA:5.5 - Can the planner choose any suitable shift?

**Which distinctions can share a signal?** Suppose one team needs to tell source readings A and B apart, another B and C, and a third C and A. Each distinction alone fits one yes-or-no question. With two possible replies the first two distinctions force A and C to get the same answer. The third rules that out. Each pair of readings needs separating, so three different replies are necessary and sufficient. Compare the [single operator with three lines](https://fpf.tools/C.43:5.8). Could the source learn which team will use the reply before choosing the signal (§4.4)?

**Example of choosing the signal.** [At a change of target](https://fpf.tools/CAD.2:4.3) let a row be the possible error `e` immediately before the change and a column the target shift `d`. Both range over `[−E,E]` with `E > 0`. Hold the state fixed during the jump. For the reset alone, mark `|e − d| ≤ E` because the new error is `e − d`.

* **One response.** Both extremes of error are possible. Only zero shift works for both. It works throughout.
* **Prior agreement.** For nonnegative errors all nonnegative shifts work. Error `E` excludes negative shifts, and shift `E` excludes negative errors. Reverse signs for another maximal rectangle. If both quantities take only the two extremes and zero, these two agreements cover every mark. A single rectangle containing both extreme matches would allow opposite extremes too. For advance agreement the tracker must be able to keep the error on the agreed side of zero. Otherwise the planner must allow for either sign or get a timely signal.
* **Full choice.** Suppose the tracker observes the error and the planner relies on its report alone. Reporting only whether `e ≥ 0` loses negative options at zero. The list for `e` is `[e − E,e + E]` clipped to the shift range. The three discrete values require and admit three reports because the lists differ. For continuous errors and shifts consider the marked pairs `(e,e − E)` with `0 ≤ e ≤ E`. No two can share a rectangle. The larger error fails with the smaller shift. So no finite collection of agreements covers all marks and no finite set of reports recovers every list.

Return to §4.4. Is it sufficient to move to one feasible target? If the planner must retain a choice of targets, what can the tracker agree to guarantee before anyone knows the error? Which shift could undo that guarantee at the next update?

#### C.32.LCA:5.6 - Which connections can the technicians guarantee?

**Example of a loss that neither local checks nor a central check reveal.** Two technicians set the ends of a connection. Each chooses 0 or 1. A straight connection needs matching settings, a crossed one needs different settings. Each technician sees just the bit at their end. The first bit in a pair is what the first technician sees.

| Connection | Possible old pairs | Possible new pairs |
| --- | --- | --- |
| Straight | 00, 11 | 00, 01, 10 |
| Crossed | 01, 10 | 11 |

Previously each technician could copy the local bit. With either system someone seeing both bits could tell which connection was in place. Each technician alone sometimes knows more now. Seeing 0 establishes a straight connection, whereas neither old bit alone ever settled the question.

Try to keep the settings equal on 00, 01 and 10. From 00 to 01 the first technician sees no change, so the second must choose the same setting for both readings. From 00 to 10 the same argument fixes the first technician's choice. They must therefore match on 11 too. This job is the test job itself.

**Does either arrangement cover everything the other can do?** Try the reverse comparison in this example. Suppose both technicians must choose 1 on a crossed connection, and at least one must choose 0 on a straight one. With the new instruments they can copy their bits. With the old instruments each might see either bit on a crossed connection. Both would have to choose 1 whatever they saw. Each arrangement supports a job the other cannot guarantee.

Return to the job of matching or differing. If the second bit can reach the first technician in time, have the second always choose 0 and the first choose 1 only on 11. The resulting settings 00 and 10 also serve as possible old inputs. This one change restores the guarantee for the whole class. It settles the second technician's setting for this job in advance.

**Example of the cost of leaving a choice open.** Return to the two technicians with the new instruments. One message can go from the second to the first. For the original job, send the second bit. This takes just two possible messages. The failure without communication showed why one would not suffice.

Now let the second technician freely choose either setting after seeing the local bit. The message can follow that choice, in time for the first technician to respond. The sender can now use both the local bit and the chosen setting. What must the message convey? Write the first technician's required response for each of the two bits they might see.

| Second bit | Setting freely chosen at the second end | First must choose on seeing 0 | First must choose on seeing 1 |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

No two rows can share a message. Pick a column in which they differ. On that reading, the first technician would need different settings on identical information. Four messages suffice by sending the row. If the second technician sends the message before making a free choice, even a longer message cannot reveal that later choice.

If the second technician may choose either setting, four possible messages suffice. The second technician must have chosen by the time of sending and the message must reach the first technician in time to set the other end. If the technicians can agree in advance that the second will always use 0, two possible messages reporting just the reading suffice. Section 4.4.1 gives both comparisons.

#### C.32.LCA:5.7 - Can the laboratory commit before the reading?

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

When would each answer have been available? Apply §4.4.2 to the declaration as well as to the final report.

#### C.32.LCA:5.8 - Which switches need adapters?

**Example of two repairs that involve different receivers.** Three receivers A, B and C each copy an incoming bit to a switch. In one operating mode all switches must agree. In the other, A and C must agree and B must differ. No receiver sees the mode. Before the replacement, the incoming bits always give a permitted setting. Either permitted combination can arrive in each mode. A replacement reverses the bit sent to B. The only permitted changes are local adapters, one per receiver, each able to map its incoming bit to either value.

Leaving A and B alone fails in both modes, whatever C does. Leaving B and C alone fails for the same reason. If you can reach B, reverse its bit again. If B is sealed, you must change both A and C. Reversing both bits works. All three switches then take the complements of their old settings. In each mode that combination was possible before.

Why just these two behaviours? A and C must produce the same output on the same input. After reversal, equal bits arriving at A and B mean that the mode requires different outputs. Different inputs mean it requires equal outputs. Hence A must give opposite outputs on its two possible inputs. It can copy or reverse. Its choice fixes both other conversions.

When both repairs are available, each receiver can stay as it is in some repair. The two repairs preserve the required agreement and disagreement. A record of which switches agree cannot distinguish the repairs. For the same transmission, compare the bit sent towards A, before any local adapter, with A’s switch setting. A match identifies the repair at B. A mismatch identifies the repair at A and C.

Now suppose we must reproduce the particular bits sent before reversal. Treat the two original triples in each mode as different situations. Each now allows just its original setting. Reversing A and C fails this test. If each switch must now repeat its original bit, the installer needs access to B. When only agreement or disagreement mattered, access to A and C together was another way to do the job (§4.4.3).

