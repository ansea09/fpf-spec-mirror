---
chunk_kind: "child"
pattern_id: "C.32.LCA"
pattern_title: "Construct and Compare a Control Architecture"
section_id: "C.32.LCA:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.LCA/C.32.LCA__006_archetypal-grounding.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "C.32.LCA — Construct and Compare a Control Architecture"
  - "C.32.LCA:5 — Archetypal Grounding"
line_start: 82580
line_end: 82665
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

The set of targets satisfying both conditions must be nonempty; it is nonempty here when the state lies in the interval and the stated estimate bound holds.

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
2. **Authorize a defined local exception in advance.** If the current change needs an extra expenditure outside the editor's authority, the ten-minute decision premise fails. An effective limited authorization, available reserve and competent decision maker can restore a bounded path. A proposal to delegate does not do so until those conditions hold.
3. **Retain central authority and change the commitment or work.** Obtain an available central decision window, agree to freeze content earlier, use an already accepted substitute panel, or omit the affected panel where the receiving commitment permits it. Compare the changed result, delay and cost; these are not equivalent ways to meet the unchanged promise.

**Which event has to occur in time?** Consider the editor's authority in the second alternative. Suppose it covers extra expenditure on changes the editor receives by 15:30. A change received at 15:25 qualifies even if the editor sends the approved file at 15:35. Now suppose instead that the authority covers expenditure approved by 15:30 and the editor approves it on sending the file. To allow the full ten minutes, the editor needs the change by 15:20. With the same detection and delivery bounds, that moves the latest change covered by these bounds from 15:00 to 14:55. A particular change received at 15:25 could still qualify if the editor can approve and send the file in five minutes.

A forecast of a likely change can allow reversible preparation before approval. Establish which materials or capacity may be reserved, what another job loses, and how the reservation is released if the forecast changes. Printing an unapproved final panel is a different action with different consequences.

The installer checks the panel in place and reports completion or a problem to the coordinator. The table bounds physical installation. If the venue also needs confirmation by 16:00, include time for this check and report or establish that the approved release already covers them. If the report is missing, examine any other evidence of installation. Receipt of a confirmation is a separate result when the venue has commissioned it. One person may perform several contributions when the demands still fit. Their number does not determine a management hierarchy.

The timing implication is mathematical under its premises. The premises about people, authority, resources and duration need organizational support and observation; they are not supplied by the equation. In actual use, distinguish a committed service bound, an empirical estimate and a planning assumption.

The same hour-long bound can cover another panel presented on its own if the path from the content change to physical installation includes all its work and waiting, with the same upper bounds, authority and available capacity. An added wait for material to set can break the bound even if the four operations take the same time. A promise to confirm completion needs a bound through confirmation. To promise two installations with overlapping windows, account for the shared editor and printer across both. One approval can serve both panels only when it covers both and arrives in time for each. Place the shared work and the remaining work on the joint schedule.

**Example of testing a proposed division of decisions.** Replace the last stage for one panel. Dispatch early enough for two authorized shops to receive the file and decide by 15:35. Exactly one must accept by then and install the panel by 16:00. A ready shop can print and install within 25 minutes of acceptance. An unavailable shop cannot meet the 16:00 deadline. At least one will be ready. Either may be the only one ready, or both may be ready. They decide simultaneously, each knowing only its own readiness.

If the only aim were a single acceptance, the first shop could always accept and the second always decline. To guarantee installation as well, each shop has to accept when it alone is ready. When both are ready, each sees exactly what it would see if it alone were ready. Both would accept. No pair of rules based only on these separate observations can ensure that exactly one shop accepts and can deliver on time. An authorized coordinator who learns both shops’ readiness and can assign the work in time could choose one ready shop.

Try giving the first shop priority. It accepts if ready, declines otherwise and sends its binding decision to the second. The second accepts if and only if it receives an explicit refusal in time. In that case the second must be ready because at least one shop is ready. This works if readiness holds and the second can act on the message by 15:35. Silence could conceal an acceptance. If delivery to both shops and this exchange through the second decision take up to five minutes after dispatch, allow 65 minutes in all. The latest content change covered by the new bound moves from 15:00 to 14:55.

To secure the deadline the shops need to coordinate their choices. In this arrangement the first shop’s binding decision gives the second shop all the extra information it needs. Compare the cost and timing of that exchange with sending both reports to a coordinator and waiting for an assignment.

#### C.32.LCA:5.3 - The smaller sufficient result

A machine already has an applicable controller, command range, state estimate, timing qualification and recovery procedure. The proposed change only redraws their representation for a maintenance team. Use C.30.LCA to make the obtaining relations and limits recoverable. Do not repeat architecture synthesis unless that reading exposes a consequential missing or changed relation.

Similarly, a team can retain an adequate allocation when a new report does not change any action, deadline or protected condition. More communication is not a required improvement.

