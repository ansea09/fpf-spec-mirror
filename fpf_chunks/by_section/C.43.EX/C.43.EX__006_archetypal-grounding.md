---
chunk_kind: "child"
pattern_id: "C.43.EX"
pattern_title: "Explain a Control Response"
section_id: "C.43.EX:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43.EX/C.43.EX__006_archetypal-grounding.md"
commit_sha: "b3afa1ddf451abe2dcc66e17bc6af88a787ced43"
heading_path:
  - "C.43.EX — Explain a Control Response"
  - "C.43.EX:5 — Archetypal Grounding"
line_start: 109698
line_end: 109725
dependencies:
  - "C.28.CM"
  - "C.28.MR"
  - "C.30.LCA"
  - "C.32.LCA"
  - "C.43"
  - "C.43.CT"
keywords:
---

### C.43.EX:5 - Archetypal Grounding

#### C.43.EX:5.1 - The planner saw no deviation

A service team reports the number of unfilled places at the end of each hour. A cancellation frees a place at 10:10. By 11:00 the place has gone to someone on the waiting list. The manager wants to discontinue the immediate cancellation notice. Does the hourly report explain how the team filled the place?

Suppose only the local dispatcher can assign it between reports. The dispatcher might offer a place on each cancellation or might inspect all free places at 10:45 and then send offers. Both rules fit the same 11:00 total, even with the same recipient. A notice logged at 10:10 proves little about its use.

Find the time of the offer, as distinct from its acceptance. A verified offer at 10:12 rules out the stipulated 10:45 rule for this event. It still fits a dispatcher who polls the booking list every two minutes. Look for a cancellation entered on the list at once while the notice waited in a queue. With a waiting recipient and the same operating conditions, would an offer precede the notice? Allow for clock error and check who could see the list. Suppose offers require a confirmed vacancy and the list and the notice are the only ways to learn of it. If the two always become available together and no decision record survives, retain the dependence on early news without claiming that the notice can be withdrawn. The dispatcher might read the list only when the notice arrives. Before withdrawing the notice, [check what would prompt a look at the list and whether the offer would still go out in time](https://fpf.tools/C.43.CT:4.2). Return to §4.2 whenever the time at which the dispatcher could act changes. Apply §4.5 to the records still obtainable before withdrawing the notice.

**When would a record of the offer help?** Suppose for a later cancellation we can record only whether an offer has gone out by the time we look. Depending on which of three procedures is in use, the dispatcher sends the offer 0–2, 5–7 or 11–12 minutes after cancellation. With reliable times and no interruption of dispatch, a check four minutes after cancellation separates the first from the others. A check at eight minutes separates the last. No single yes or no distinguishes all three. If we must also report at the hour, after all three would have sent the offer, the shortest schedule includes that report as well. If all that matters is whether an offer went out less than five minutes after cancellation, the first check settles that question. It still need not show what the dispatcher used.

What if asking at four minutes interrupts dispatch until minute nine? A dispatcher who would have sent the offer at minute six now reports “no” at minutes four and eight, just like one who sends it at minute eleven. The two checks no longer separate the procedures. Recompute the possible records with each proposed interruption before [choosing how to act and observe together](https://fpf.tools/C.28.IE:4.2).

#### C.43.EX:5.2 - The hand turns before the displayed position changes

In [the delayed view of a reach](https://fpf.tools/C.43:5.3), a rule using the displayed position and a rule using recent commands predict opposite directions of correction. Which difference does that let an investigator attribute to an internal signal? A timely independent sensation of limb position could also explain the turn. The passage derives where the sensation and the prediction would disagree. It also shows why even the full relation between commanded motion and correction can leave the existence of a separate estimator open. When another source of information becomes possible, return to §4.3 and derive what the controller could have known without the proposed internal return.

**Would an internal return always cancel the sensory effect?** In [Roy and Cullen’s comparison](https://www.cns.nyu.edu/csh/csh04/Articles/roy_and_cullen.pdf#page=8) the neck motor command gave grounds for predicting sensory input from the neck. Did vestibular neurons show cancellation even when that input differed markedly from the prediction? In their recordings they did not. The authors argued that the match mattered. For the reach this suggests a question, not a finding. Which signal could confirm movement, and could it have arrived by the turn (§4.4)?

**What if the corrections point the same way?** In [Marken’s pursuit task](https://pubmed.ncbi.nlm.nih.gov/24101345/), the cursor and target should be level. Zero height difference and zero angle of the line joining them to the horizontal prescribe the same alignment. Move them farther apart horizontally. The same small vertical offset now makes a smaller angle. With a fixed proportional gain for each candidate, a response to the angle would weaken while a response to height difference alone would not. Compare the time courses as well as the final alignment. A gain free to change with separation could erase the contrast. What evidence supports the allowed changes in gain (§4.4)?

#### C.43.EX:5.3 - Can the regulator tell that the drive stopped short?

A carriage should stop at zero. The camera is one update late. With the carriage four marks to the right, the drive received a request for three marks to the left. Take *A = 1* in §4.3. A regulator using that request predicts one mark still to go. So does one using the executed movement when the drive obeys. A record of one more mark requested to the left cannot distinguish them.

Suppose the drive moved only one mark. A timely encoder report could lead a regulator using actual movement to request three more marks to the left. The one using the previous request would still ask for one. Compare the requests before limiting: if the drive can again move only one mark, the two movements could agree. Even the larger request would not by itself prove use of an encoder. Who else could have reported the shortfall, and in time for which update (§4.2)?

