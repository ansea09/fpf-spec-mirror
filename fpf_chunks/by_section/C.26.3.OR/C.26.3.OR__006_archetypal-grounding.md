---
chunk_kind: "child"
pattern_id: "C.26.3.OR"
pattern_title: "Choose Observations and Responses within a Shared Reserve"
section_id: "C.26.3.OR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.26.3.OR/C.26.3.OR__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.26.3.OR — Choose Observations and Responses within a Shared Reserve"
  - "C.26.3.OR:5 — Archetypal Grounding"
line_start: 76504
line_end: 76546
dependencies:
  - "C.26.3"
  - "C.27.RTA"
  - "C.32.LCA"
  - "C.39"
  - "C.44"
keywords:
---

### C.26.3.OR:5 - Archetypal Grounding

#### C.26.3.OR:5.1 - Could we just use the spare channels?

**Which response is ready?** A switch needs one of two programs, depending on which fault occurs. Each can restore service for its own fault on a single spare channel. Only one program fits and loading must finish before diagnosis. Either leaves a fallback available that handles both faults on two channels. Even a perfect diagnosis leaves us needing two spares: with either program there is a fault that requires the fallback. Pricing the cheaper response separately for each fault missed the common preparation ([§4.1](https://fpf.tools/C.26.3.OR:4.1)).

**Which response can we afford to identify?** On another switch both routes are ready. Each fault needs its own two-channel route. Only a three-channel fallback works for both. There are three spares. A diagnostic holds one of them until rerouting finishes. If it distinguishes the faults reliably, the remaining two suffice. So would using the fallback without the check.

Now allow two cases for each fault, a correct indication and silence. Treat each combination of fault and diagnostic behaviour as one possible situation. We can recognise silence by the decision time. The silent group requires three channels. By [§4.3](https://fpf.tools/C.26.3.OR:4.3) we may spend at most three minus three on a check that leaves those faults together. Skip it or verify that we can release its channel before rerouting, even on silence. In the latter case both uses can fit in time if rerouting can still finish. Recheck the transition, including the service while we wait.

#### C.26.3.OR:5.2 - Must the dispatcher know which line to use?

**Choosing a source and a time together.** A dispatcher must switch a production line once. There are two opportunities, now and after the current batch. During a feed failure the only rescue with the present equipment is an immediate switch to the bypass. Without that failure, using the bypass now would spoil the batch. Neither regular line can take over before the batch ends. At that point the dispatcher must select the left or right line according to the next batch. A display already gives that destination at the end. On failure, by then it is too late.

The plant has two spare power units. A switch needs one. Each of two optional monitors occupies one unit throughout. One reports whether the feed has failed. The other shows the next destination immediately, also on a failure. Either destination is possible with or without failure. Take all indications as reliable and assume no other way to distinguish the cases now.

* On failure the only opportunity we must protect is the bypass now. Both normal courses rule it out. The feed monitor distinguishes each from failure. Early knowledge of the destination would leave a normal course and a failure together.
* On either normal course we only need to protect the later switch. The feed monitor has already excluded failure, and the display will distinguish the two destinations in time.

Use the feed monitor alone. Switch on failure, otherwise wait for the display. With no monitor, both starting and waiting can fail. With both monitors we cannot power the switch. One unit for observation is necessary and sufficient. No single time works on all courses ([§4.4.1](https://fpf.tools/C.26.3.OR:4.4.1)).

**What are we minimising?** If another method can handle every case without either monitor by keeping three units free throughout, we could dispense with observation at a larger provision. At three units that method minimises expenditure on extra observation. The feed monitor still permits a smaller installation ([§4.3](https://fpf.tools/C.26.3.OR:4.3)).

#### C.26.3.OR:5.3 - Who needs the edition number?

**A common answer costs more.** A publisher must ship a sheet with its matching index. The printer knows which of two editions applies. The indexer does not. They commit separately with no further exchange. Preparing the correct sheet and the corresponding index takes two staff hours in all. Sending the correct sheet with a combined index usable for either edition takes four. These are the only options.

There are three hours to share across the two desks, and enough time at each desk. The two-hour options fit separately. A supervisor who knew the edition could pick the right pair. But the indexer would have to choose different indexes on the same evidence. Only that link blocks the choice. One hour spent showing the edition to the indexer before commitment suffices. Spending it on another copy for the printer would not. A fourth hour could instead buy the combined index without any message ([§4.5](https://fpf.tools/C.26.3.OR:4.5)). If preparing that index would require both editions and only one is available, strike it out before comparing.

#### C.26.3.OR:5.4 - Which fault should trigger a call?

**The observer also has to act.** On the second switch in §5.1 the common fallback is now unavailable. A local operator can tell the two faults apart without occupying a channel and must change the settings at that end. The remote operator has no independent indication and must choose the matching route. Together the two changes need three spare channels for one fault and two for the other. No common route works. A call occupies one extra channel until both finish.

If both operators can wait for the agreed decision time and any call will have been heard by then, call for the two-channel fault. Agree to take the other route on silence. Three channels suffice and the three-channel fault requires them all. Calling for that fault instead would require four. [Counting the two messages](https://fpf.tools/C.32.LCA:4.4.1) gave us no way to choose between these agreements. Now suppose a call can go missing for either fault. The receiver cannot see the channel occupancy or any other trace of the attempt before choosing. Silence is then possible under either fault. More channels alone cannot settle which route to take ([§4.6](https://fpf.tools/C.26.3.OR:4.6)).

**What can we still learn?** Keep the agreement to call for the two-channel fault, but that call can now be lost. Suppose a third fault requires a different warning on a separate line. It is always sent and always arrives in time when that fault occurs. If neither signal has arrived by the decision, the missing warning rules out the third fault. The missing call still leaves the operator unable to choose a route for the other two. Under [§4.6](https://fpf.tools/C.26.3.OR:4.6) we need a further distinction or a response that can protect both routes until we learn more.

#### C.26.3.OR:5.5 - Can we use the label after the trial?

**The trial alters the evidence.** A restorer has one sample and time for two operations before choosing a treatment. The treatment depends on the backing and the ink. All four combinations need different treatments and are possible. The code on the sample identifies the backing. Reading and noting it takes one operation. Testing the ink takes one and erases the code. There is no other information. The sample can be spent. The treatment is for the remaining material, which is known to match the sample.

Listing what each test reveals on a fresh sample can make either order look adequate. Work back instead from the last operation ([§4.7](https://fpf.tools/C.26.3.OR:4.7)). After noting the backing, the ink test distinguishes the remaining treatments. After testing the ink first, both backings remain possible for either result and reading the blank label will do nothing. Note the code first. If a later reviewer must establish how the backing was identified, check whether the note is acceptable evidence before destroying the code. If the original is required, the plan fails that further test.

