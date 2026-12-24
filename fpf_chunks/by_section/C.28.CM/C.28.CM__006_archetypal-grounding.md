---
chunk_kind: "child"
pattern_id: "C.28.CM"
pattern_title: "Construct and Challenge a Causal Model"
section_id: "C.28.CM:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.28.CM/C.28.CM__006_archetypal-grounding.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "C.28.CM — Construct and Challenge a Causal Model"
  - "C.28.CM:5 — Archetypal Grounding"
line_start: 73139
line_end: 73199
dependencies:
  - "A.15.9"
  - "B.5.2"
  - "B.5.FM"
  - "C.11.DUA"
  - "C.16"
  - "C.27"
  - "C.28"
  - "C.28.MR"
  - "C.29"
keywords:
---

### C.28.CM:5 - Archetypal Grounding

The following constructed cases demonstrate reasoning under stated premises. They do not report field effects.

#### C.28.CM:5.1 - Separate an omission, its record and the incident sample

Four incident tickets mention missing order identifiers after a reporting-template change. A planner asks whether supplying the identifier before import would remove manual matching. All four tickets came from problematic reports; the frequency among all reports is unknown.

Choose M for an actually missing identifier and Y for manual matching after import. X denotes template use and L high process load. One account proposes X → M → Y, with load affecting template deployment and identifier omission. A second account proposes that load produces both missing identifiers and an additional wrong join key K; K causes matching work even after the identifier is supplied. The second account has L → M and L → K → Y without an M → Y mechanism.

These accounts make different conditional predictions. If missing identifiers are the operative joining failure and supplying one changes no other input, supplying it removes that modeled obstacle. If K remains wrong, the same correction leaves the K-related work. A report with its identifier restored but the same failed join can challenge the first account's claim of sufficiency. It does not establish the second account merely by eliminating one rival.

Now recover the observing process. Let R be a log saying the identifier is missing. A logging defect can make R=1 while M=0. Inspecting the submitted report and the importer’s actual inputs can therefore resolve a recording question before further causal research is useful.

Let S=1 mean a report entered the incident sample, either because R=1 or because matching work was severe. The structure R → S ← Y means that analyzing only S=1 conditions on a collider. We still need grounds for the number and composition of the reports outside the incident sample, including those without an incident. The four tickets cannot by themselves establish the population association or the effect of correcting identifiers. Obtain the needed comparison cases if they could change the decision; retaining a qualified unresolved answer is also possible.

The first return is specific: determine which joining inputs were actually missing or wrong, then distinguish the two modeled failure mechanisms. If all retained accounts support a cheap temporary manual check under the decision's own conditions, using it does not establish which account caused the incident.

**Onset, persistence and amplification.** A queue first appeared while a specialist was absent. This dates its onset. To decide whether the absence produced the queue, compare the service those arrivals actually received by the time the queue formed with the service they would have received by then under the dispatch rule with the specialist present. If the rule holds requests for a batch, they may have waited even with the specialist on duty. Enough capacity over the whole day could still leave work waiting when several requests arrive together.

After the specialist returns, suppose the backlog is 12 comparable items. Ten items arrive each day. While enough eligible work is waiting, the service uses its capacity of ten completions per day. Under `B(t+1)=max(0,B(t)+A(t)+R(t)−C(t))`, with arrivals A=10, rework R=0 and usable capacity C=10, the backlog stays at 12. Two extra items of rework each day make it grow by two per day under the same conditions. Preventing that rework would stop the growth in this model. To reduce the total backlog to zero, cumulative completions must also cover the initial 12 on top of arrivals and rework. These conclusions about the period after the return can guide action even if the cause of onset is still open.

#### C.28.CM:5.2 - Construct the measurement and device mechanisms separately

An idealized regulated supply has command C=12 volts and a fixed 6-ohm resistive load. Its display reads D=14 volts. The practical question is whether correcting the display can reduce the load current.

Construct separate variables for delivered voltage V, display D and current I. Use the load relation I=V/6. Two accounts fit the displayed value:

| Account | Proposed mechanisms | Current implied by the account |
| --- | --- | --- |
| Display bias | V=C; D=V+2. | V=12 and I=2 amperes. |
| Supply offset | V=C+2; D=V. | V=14 and I=7/3 amperes. |

Setting the displayed number to 12 replaces the display mechanism in either model. It leaves V and I unchanged. Changing C to 6 instead gives V=6, I=1 in the first model and V=8, I=4/3 in the second, if the stated offsets and load relation remain valid. The observation D=14 alone does not choose between the accounts.

A qualified voltage or current observation independent of the display can distinguish the models. If the team has access only to the display, it can still explain what a meter at the load would resolve. Before promising a new reading, establish that someone authorized to measure at the load has a suitable meter and can make the measurement in the relevant operating window.

**Can we learn which offset was present by correcting the display?** Stay with the two accounts in the table. Suppose the display has a reset that removes its bias if present and then shows V faithfully. The command, load and supply behaviour persist. A reading of 12 after that reset singles out display bias. A reading of 14 singles out supply offset. The response identifies the earlier fault within these alternatives. Merely setting the number to 12, as above, would tell us neither.

Suppose instead that one operation resets both devices to the specified behaviour. Both accounts now give 12 on the display and 2 amperes at the load. If this erases the only difference between them and all that survives from before the reset is the reading of 14 at C=12, even a perfect meter used afterwards cannot recover the answer. Before such a reset, an independent observation at the load would be worth securing for an inquiry into the original fault.

These inferences depend on the two alternatives. Admit a third account with a supply offset of 2 volts and a display whose bias was zero at this reading but differs at other voltages. A reading of 14 after the display reset still identifies the delivered voltage under the stated conditions. It no longer tells us that the original display was accurate over its range.

Return to the original two accounts, before either reset. Now suppose an automatic controller uses the displayed value to choose the next command. The earlier absence of a display-to-device path no longer applies over that horizon. Add D(t) → C(t+1) → V(t+1) and obtain the controller law before predicting the later current. The current instant and later controlled behavior are different questions. C.28.MR then performs the chosen replacement in the model constructed.

#### C.28.CM:5.3 - Separate AI assistance from assignment and selection

A team reports more successes on tasks using AI assistance A. Would using A improve success Y for the same eligible tasks? Include prior difficulty D and skill H, each affecting both use and success. Compare the account with A → Y to the one without that arrow. Both can fit the report. Adjusting for D and H needs grounds that they block the common causes, comparable versions and adequate overlap. An unmeasured expectation of difficulty affecting use and predictive of success could defeat the adjustment.

Selection for a showcase S by both use and success opens A → S ← Y. Recover the eligible population and inclusion process. Randomizing an offer while leaving use voluntary addresses the effect of the offer. If the offer itself teaches a technique, it can improve success even without use. That breaks the exclusion needed to use the offer as an instrument for A. More selected cases cannot fix either defect.

**Does asking for the first choice change it?** Look for a draft already produced in ordinary work before advice. Check whether the performer could still revise it, whether the draft governed ordinary action and whether anticipation of review changed its production. The analyst may have a trace that the adviser could never obtain in time. Where feasible, assign advice only after an ordinary choice is available, without advance clues to assignment. Check receipt, use and actual action separately (C.26.2:4.3.1). An on-time message can coincide with a scheduled action. To compare sending early and late, randomize dispatch time where feasible, keep other conditions comparable and follow all assigned tasks. Comparing only messages read in time selects on the response.

If you must ask, compare ordinary work with asking and carrying out the reported choice. To evaluate reversing the **reported** choice, use :4.10.1 of C.28 with that second mean and both fixed-action means under the same request. Hold the request fixed and settle the report before the routing rule can affect it. If routing itself affects performance beyond the action, compare the complete procedures.

For example, suppose there are two repair routes, each uniquely right for half the jobs. Asking prompts reconsideration. In each group the share choosing correctly rises from a quarter to three quarters. The route totals stay equal. Reversing the reported choice now succeeds on a quarter, even with unchanged fixed-action outcomes. Looking only at how often each route was chosen would miss the reversal of the recommendation.

**Which attempts reached the test?** In a search for better methods, work from the same starting tasks. For each rule measure both “tested” and “tested and successful” as shares of all the same starts under that rule. With both rates known and the first positive, their ratio (second over first) gives success among those tested. Restrict both counts to complete reports and the result applies only to those reports. An untried variant has no observed test result. A lost report may conceal an actual test. For a defined yes/no outcome, a known success share s and unresolved share u of all starts give limits s to s + u. For example, if timely advice yielded a recorded success share 0.6 with 0.2 unresolved, and later advice 0.5 with 0.3 unresolved, the difference could range from −0.2 to +0.3 given just those shares. Those are bounds for the assigned groups. A causal inference still needs its design and uncertainty assessment.

Count rejection as zero only for a goal it really precludes, such as delivery through that test. A different generator may offer different variants. Return to the first changed choice and obtain the missing continuations (C.26.1:4.4.1, C.28.MR:4.3).

