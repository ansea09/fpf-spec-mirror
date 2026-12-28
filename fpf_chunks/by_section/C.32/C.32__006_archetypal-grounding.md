---
chunk_kind: "child"
pattern_id: "C.32"
pattern_title: "Architecture Candidate Synthesis"
section_id: "C.32:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32/C.32__006_archetypal-grounding.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "C.32 — Architecture Candidate Synthesis"
  - "C.32:5 — Archetypal Grounding"
line_start: 87377
line_end: 87432
dependencies:
  - "A.10"
  - "A.15"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.22"
  - "A.3.4"
  - "A.6.F"
  - "A.6.M"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.18"
  - "C.19"
  - "C.19.1"
  - "C.25"
  - "C.30"
  - "C.30.ASV"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.P"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.ASAP"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.CONWAY"
  - "C.32.FAIL"
  - "C.32.HCS"
  - "C.32.LCA"
  - "C.32.MLAO"
  - "C.32.MWA"
  - "C.32.P2S"
  - "C.32.PAD"
  - "E.18"
  - "E.22"
  - "E.23"
  - "G.5"
  - "U.Structure"
keywords:
  - "CandidateArchitecturePalette@Project"
  - "architecture candidate synthesis"
  - "architecture characteristics"
  - "retained alternatives"
  - "selected structures"
  - "trade-off front"
---

### C.32:5 - Archetypal Grounding



| Grounded working case | Synthesis question | C.32 candidate work | Stop condition |
|---|---|---|---|
| Regulated product family with growing field exceptions | How should functions, module interfaces, placement, and evidence scope be configured so substitutability and certification burden stay acceptable? | The architect opens the exception requests and the qualification report they cite. Suppose several variants require a differently placed connector, while the qualified unit may be installed only in the tested orientation. A common adapter that leaves the qualified unit in that orientation is one design to examine. Check whether the qualification covers operation with the adapter. Qualifying the other orientation separately is another option. If the report already covers both orientations, the existing family may need only a correction to its installation instruction. | Stop at palette unless G.5 selected-set result declaration, publication availability, assurance, or architecture decision is current. |
| Built-asset digital-twin handover where a view omits part of its source | What structure can the maintainer recover from the current view? If a new handover is commissioned, what information must reach the maintainer in time? | For the first question, use C.30.ASV and C.33 to recover the source structures, omissions and warranted use. For the second, develop proposals for the view, access to its source or the responsibility for maintaining it and trace each proposal to the receiving work. | Use C.30.AD.BA for the built-asset description, E.17 and E.24.PUB for the view and its publication, and A.10 for a claim of reliance. |
| Emergency-department triage arrangement whose local desk is fast but hospital-wide escalation is brittle | How should admitted Systems, local system-role kinds or classifications, future assignment conditions, procedure and Method structure, control, direct responsibility, evidence, and any actual Work and separately needed F.6 attribution be configured so speed does not erase escalation adequacy? | Prepare candidates that retarget responsibility only through an admitted direct predicate, state a possible mediator assignment as plan or candidate content rather than an occurrence, split triage scope by patient class, or adjust evidence capture; use the missing governor when needed. | Stop before ethical mediation, evidence, staffing decision, assignment occurrence, or performed Work unless those claims are current. |
| AI-agent review setup where local autonomy conflicts with policy scope | How should control, module-interface, evidence-refresh, and work-method structures be configured so autonomy and policy conformance stay jointly acceptable? | Prepare candidates that add supervisor relation, narrow model interface behavior, change evidence refresh cadence, or alter work-method responsibility. | Stop before safety, release, gate, or causal claims unless their subject patterns are current. |
| Method family whose shared template shortens drafting and lengthens review | Which arrangement gets an acceptable document to its reader earlier? | Compare drafting and review of each document with use of the template. Another candidate separates reusable checks on the common material from checks that need the completed document. Establish which checks can travel with the template. | Use the qualifying conditions and the reviewer’s availability to decide what can already be recommended. See §5.1. |

#### C.32:5.1 - Choose an arrangement for an accepted document

A team must deliver a document after an independent review. Under one design the author drafts for 50 minutes and the reviewer needs 20 minutes. A shared template changes those times to 35 and 30 minutes. Both designs preserve the same review of the finished document. For this comparison assume those durations, a common start, an immediately available author, review after drafting and no rework. The reviewer has time to finish once available, is authorized to accept the document and accepts it when the review ends. In this agreement, delivery occurs when the accepted document becomes available to the reader. Acceptance gives the reader immediate access.

If the reviewer is ready for either handover, the template delivers at minute 65 and the existing arrangement at minute 70. Even this joint improvement would fall short if we required delivery within an hour and at most an hour of combined effort. Where could we save another five minutes of work on the path to delivery (§4, step 3)? Set both limits aside. Which design delivers earlier with a later appointment? If the reviewer first becomes available at minute 60, both drafts wait. The existing arrangement delivers at minute 80 and the template at minute 90. The template now saves five minutes of effort at the cost of ten minutes to delivery. The earlier delivery now comes from the original design. Even an inexact appointment can settle the choice. Availability by minute 39 puts the template ahead throughout that range.

How late can the reviewer arrive before the recommendation changes? If the reviewer becomes available at minute *r* and starts as soon as the draft is ready, the existing arrangement finishes at max(50, *r*) + 20 and the template at max(35, *r*) + 30. For *r* below 35 the reviewer waits for the draft in either design. From 35 to 50 only the template review loses time as the appointment slips. At 40 the two finish together. After 50 the template always costs ten more minutes of elapsed time. The template finishes earlier exactly for *r* < 40. A latest arrival of 39 suffices for a strict gain even if the exact appointment remains open ([§4, steps 3–5](https://fpf.tools/C.32:4)).

A third design could qualify common material once and review its use in each finished document. Who can authorise reuse of that finding? For each document apply [step 5](https://fpf.tools/C.32:4) to the finding about that material. Could a local edit invalidate it? A new heading in the template leaves this work in place unless a check or its input actually changes.

These times are consequences of the stated designs. Suppose instead that accepted documents are delivered together at minute 100. Both designs then meet the same delivery time under either appointment. If the recipient chooses the lower effort at equal delivery, the template can be selected without first resolving the appointment. To establish how long a particular release took, use its actual start and the event promised to the recipient. Use the delivery terms to identify the event and its evidence. A portal access record can establish when the document became available under this agreement. If delivery is complete when a named recipient receives the document, establish when it reached them. If the agreement also requires their acknowledgement to complete delivery, use the time of that act. A receipt at minute 100 followed by a required acknowledgement at minute 120 completes delivery at minute 120. To establish what passed review, use the applicable criterion and the review result for that document. A comparison across releases also depends on what they had to deliver, reviewer availability and any rework. A shorter observed release can raise a question about the design without identifying what caused the difference.

**Can the authors change their method without consulting the delivery team?** Suppose the larger job now promises delivery by minute 80. The reviewer first becomes available at minute 50. Either drafting method produces an accepted document in time, at minute 70 without the template and minute 80 with it. The delivery team can offer immediate access or take ten minutes after acceptance to prepare a separate channel for the recipient. Each of those services works with the original method. Which choices can we keep?

As long as setup follows acceptance, keeping both services available requires acceptance by minute 70. To retain both drafting methods as well, the review of a template draft must therefore start by minute 40. An earlier appointment could do it. Unlike the strict gain above, the delivery promise includes equality at the limit. Telling the delivery team which method the author chose would let them avoid a late delivery by withholding one service. That would cost the recipient a choice.

**Could we keep the appointment and all the choices?** At minute 80 there is no time left for preparation. Which of the ten minutes actually need the accepted document? Suppose a separate operator needs only the recipient’s address for setup. The operator can start by minute 70 and work for ten minutes without delaying review. Access takes no further time once the document is accepted and the chosen route is ready.

**Can the recipient choose at acceptance?** Suppose we promise that choice and delivery by minute 80. The operator learns the choice instantly. If we can prepare the separate channel without committing the recipient to use it, we can start at 70 and meet both promises with either drafting method. The channel might go unused. But if only a request authorizes setup, a request at minute 80 leaves ten minutes of work and no time to do it. Requiring the recipient to order the channel by 70 would take away the promised late choice. If only the request authorizes setup and the operator can start on receipt independently of review, minute 70 itself works. This is the [last feasible choice](https://fpf.tools/C.32:4) for that offer.

When the agreement permits early setup, does the delivery method also allow it? If so, we can keep the method and arrange the operator’s time. Suppose instead the agreement defines this delivery method by requiring approval before any setup. Then starting earlier would mean adopting a different method. Is a replacement allowed? If the requirement also binds any replacement, this proposal fails. Can we instead qualify enough common material in advance to save ten minutes of final review, with the same assurance and without taking time the reviewer needs elsewhere?

**Which team could switch first?** Suppose the change is permitted. The authors want to start using the template and the delivery team wants to prepare the channel in advance. Both the original and the proposed arrangement meet the promise of a choice at acceptance and delivery by minute 80. Keep the appointment at minute 50. Which jobs would lose the promise during the change?

A single template draft reaching the old delivery service can leave no time to open the channel. The new service can also handle the original drafts. For one job at a time, with no other changeover costs, the delivery team can go first. If the authors must be free to go first too, what could cover just that interval? Reserve a review starting by minute 40 for every template draft that might still need the old service. A start at 40 gives acceptance at 70 and leaves ten minutes for either choice. Before releasing the extra slots, check which drafts still rely on them. Check [what each team can tell before committing the next job](https://fpf.tools/C.31.IA:4.5). If the early appointment cannot be secured, [reopen the order or grouping of the changes](https://fpf.tools/C.32:4).

#### C.32:5.2 - Find the condition a proposed bearer cannot meet

In each row follow the [required function](https://fpf.tools/C.32:4) into the proposed arrangement. Which condition could another arrangement supply? Which fact would settle whether to change it?

| Situation | First C.32 step | Candidate repair |
|---|---|---|
| A sterilization function is placed in a shared field module, but the field placement has no power and no certified evidence relation for that heat cycle. | Keep the functional demand separate from the module and placement structures. | Add a local certified bearer, split the function into pre-field and field steps, change placement, or reject the shared-module candidate. |
| An ML functional graph includes retrieval, planning, and action, but no module-interface relation or direct domain predicate carries evidence-refresh responsibility or admissible-use control. | Treat the graph as functional structure and recover module-interface, evidence, control, admitted-System, and responsibility relations separately. | Add a retrieval service and an admitted evidence-refresh responsibility relation with actual participants, add a supervisor relation, narrow model-interface behavior, return the missing governor, or reject the candidate. |
| A Method family says the review function is automated, but A.6.F identifies no bearer and no direct responsibility predicate identifies who is responsible for exceptions. | Recover the Method structure and A.6.F function bearer first. Keep any admitted Systems, local kinds, separate System-classification judgments, assignments, actual Work and separately needed F.6 attribution, responsibility relation, and evidence structure separate. | Propose an assignment condition only in truthful plan or candidate content; cite a direct exception-responsibility relation or missing governor; split the Method step, change evidence scope, or keep the automation as source cue. Use a full Work chain only after performance. |

#### C.32:5.3 - Can the field team choose either module first?

A field team can replace two modules one at a time. It must be free to put either new module into service with the other still unchanged. The plant must test each chosen pair together after the call requesting that replacement. Both mixed pairs and the final pair will pass and be cleared for service as soon as the test ends.

The plant learns the order on the first call. The two mixed pairs need different settings of the plant’s only test fixture. It can hold just one setting at a time. The plant can prepare either setting in advance. The first test finishes in time if and only if the correct setting is in place when the call comes. Once the first replacement is accepted, there is time to reset and qualify the final pair.

With one fixed setting the plant must anticipate the order. Two schedules, each feasible on its own, cannot give the field team the choice. Keeping both settings ready on separate fixtures restores that choice if the line can use either on notice and finish the remaining work in time. Agreeing on the order beforehand could favour the cheaper single fixture. What if advance tests counted? One fixture could cover both orders if the plant could qualify one mixed pair early, prepare for the other and rely on the earlier result until it was needed. If requests may overlap, [check whether the line can serve both](https://fpf.tools/C.32:4) by their respective deadlines. [What makes the joint test necessary](https://fpf.tools/C.32.CONWAY:5.3)? Could the teams [redesign the interface](https://fpf.tools/C.32.CONWAY:4.1.1) so the approval rule would let them qualify each module separately?

