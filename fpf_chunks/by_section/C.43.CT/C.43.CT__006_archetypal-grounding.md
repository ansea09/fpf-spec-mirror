---
chunk_kind: "child"
pattern_id: "C.43.CT"
pattern_title: "Keep Control through a Change of Controller"
section_id: "C.43.CT:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43.CT/C.43.CT__006_archetypal-grounding.md"
commit_sha: "b3afa1ddf451abe2dcc66e17bc6af88a787ced43"
heading_path:
  - "C.43.CT — Keep Control through a Change of Controller"
  - "C.43.CT:5 — Archetypal Grounding"
line_start: 109891
line_end: 109920
dependencies:
  - "B.1.5.RS"
  - "C.32.LCA"
  - "C.32.MWA.PP"
  - "C.43"
  - "C.43.EX"
  - "C.46"
keywords:
---

### C.43.CT:5 - Archetypal Grounding

#### C.43.CT:5.1 - One more part before the batch closes

A feeder must deliver exactly twelve parts by the end of the minute. The planning system reports completed batches once a minute. A local regulator counts parts and can release one every second. The team wants the incoming regulator to decide at second 58 whether to release a part. Either regulator could run the feeder from the start. A part already released takes two seconds to reach the counter. There is no way to pull it back.

At second 58 the counter reads eleven. Delivery at second 60 counts. One part may already be in transit from second 57. The incumbent knows whether it released that part. The successor can read only the counter and the batch target. Assume there are no other parts in transit, delivery after release is certain and the actuator can still honour a single release at second 58.

**Can the successor take this decision?** If a part is coming, release none. Otherwise release one now. Both situations look the same to the successor and the actions are incompatible. The reading at second 59 will resolve the question too late. Copying the target and the current count leaves the decisive part of the state behind.

**What can we arrange?** If the incumbent can still make the final decision, leave the actuator with it through second 58. Prevent further releases for this batch, let the parts arrive and make the change after the count is confirmed. This keeps production going if the next batch can start on those terms. But the incumbent, not the successor, has made the last decision. What if the switch must precede the last actual release? If the twelfth part left at second 57, even a successful transfer of the decision at second 58 comes too late.

For the decision at second 58, keep the incumbent in control until the transfer is settled. Have it report whether a part is on the way. The report must cover the last possible release before the switch. Suppose a selector at the actuator can grant the final decision to the successor on timely acceptance with that report and otherwise keep the incumbent's command in force. Both can prepare the right decision. The selector must apply **one** decision at second 58 and disregard later attempts for that slot. Can both regulators get ready in time? If they use a single processor, schedule both calculations and the selection (§4.4). Running the successor first might make the incumbent miss its deadline even when the successor declines. If the incumbent’s command can still be selected in time, the batch can finish even if the successor declines. In that case the transfer has not occurred.

Record which regulator the selector chose and whether the feeder released a part. Together with the final count this confirms the decision and its effect under these assumptions. Give both regulators the count in transit just before the decision and the number actually released. Each adds only that number and subtracts each subsequent confirmed arrival once. A regulator preparing to take over again must not count its own unselected command. Tell the planner when the feeder will be free before accepting a target for the next batch. Confirm who controls that batch separately. If a part can jam in transit, a release report no longer proves delivery. What could we observe while compensation for a jam was still possible? Return to §4.3 with that new demand before accepting either plan.

#### C.43.CT:5.2 - No requests on the next shift

A team proposes to withdraw a coordinator because all requests now reach a desk that can act on them. The coordinator also checks for overdue jobs and asks the customer whether help is needed. Removing that check changes which requests reach the desk. [C.43 §4.9](https://fpf.tools/C.43:4.9) follows this decision back before the first request. A successor who can do the work may need only notice of an overdue job and authority to contact the customer. If the coordinator has to train the successor first, who will look for overdue jobs during training (§4.4)? Being able to handle every request received cannot establish that these contacts will occur in time.

**Can the coordinator just come back if the desk needs help?** The empty queue gives no warning. Work back from when the customer must be reached. Allow time for contact, for the coordinator to resume the check and for someone to notice an overdue job. If the desk cannot notice it, the coordinator could check for outstanding jobs at an agreed time while contact is still possible. That would retain part of the old work. If the desk starts calling in the meantime, how will the coordinator know which customers it has already reached? Return to §§4.2 and 4.5 to establish which check must remain and what could trigger a return in time.

Suppose the desk must reach a waiting customer **before noon**. The desk can make calls but cannot check for overdue work until an operator arrives. If no one confirms taking over, the coordinator can start the check, tell the desk whom to call and be free two minutes later. The desk needs another three minutes to reach the customer. The coordinator must also be free by 11:56. With those fixed times, the check must start before 11:55 for the call and by 11:54 for release. At 11:54 it can still meet both requirements. Waiting until 11:55 loses both. Agree who will make the call if the operator arrives during the check. If the coordinator can instead stay until 11:58, the call sets the tighter condition. Even then, without confirmation the coordinator must start the check before 11:55. Return to §4.5 when either obligation changes.

#### C.43.CT:5.3 - Will the standby regulator change the demand too abruptly?

A drive accepts a speed demand in revolutions per minute. A standby regulator may take over at its next sample, before its first ordinary update, if the new demand differs from the running demand by at most three. Both demands are inside the drive’s limits. The standby proposal is initially four above the running demand. It subtracts half the difference from its accumulator at this sample, with no further update until the comparison (§4.3).

By the next sample the active regulator has raised the demand twice, by two each time. The standby’s proportional contribution has risen by one. Its proposal is now *2 + 1 − 4 = −1* relative to the active demand. The switch meets the limit. Had the active demand fallen by four instead, the difference would be *2 + 1 + 4 = 7*. If either course is possible, the earlier sample alone does not authorise the switch. Compare the demands again in time to keep the old regulator in charge if needed. Before releasing it, check what the next ordinary correction can still do (§§4.3–4.5).

