---
chunk_kind: "child"
pattern_id: "C.32"
pattern_title: "Architecture Candidate Synthesis"
section_id: "C.32:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32/C.32__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.32 — Architecture Candidate Synthesis"
  - "C.32:5 — Archetypal Grounding"
line_start: 88969
line_end: 89024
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
| Regulated product family with growing field exceptions | How should functions, module interfaces, placement, and evidence scope be configured so substitutability and certification burden stay acceptable? | The architect opens the exception requests and the qualification report they cite. Suppose several variants require a differently placed connector, while the qualified unit may be installed only in the tested orientation. A common adapter that leaves the qualified unit in that orientation is one design to examine. Check whether the qualification covers operation with the adapter. Qualifying the other orientation separately is another option. If the report already covers both orientations, the existing family may need only a correction to its installation instruction. Follow replacement through removal, fitting and acceptance. Compare keeping a common unit with maintaining separate variants. Include the procedures, spare stock and qualification each would need. Could an authorised local exception suffice at the affected site? Check who can accept it. | Stop at palette unless G.5 selected-set result declaration, publication availability, assurance, or architecture decision is current. |
| Built-asset digital-twin handover where a view omits part of its source | What structure can the maintainer recover from the current view? If a new handover is commissioned, what information must reach the maintainer in time? | For the first question, use C.30.ASV and C.33 to recover the source structures, omissions and warranted use. For the second, develop proposals for the view, access to its source or the responsibility for maintaining it and trace each proposal to the receiving work. | Use C.30.AD.BA for the built-asset description, E.17 and E.24.PUB for the view and its publication, and A.10 for a claim of reliance. |
| Emergency department where the local desk is fast but requests for extra support can stall | Who can call for help, who must respond and what will each of them know in time? | Which patients could need help even if no request reached the desk? Follow the need to whoever could notice it and any request from the desk as far as it can be traced. Compare what each participant needs with what reaches them in time. Check how a missed request could be detected. Try changing the procedure, passing on the missing information, recording receipt, involving a coordinator or dividing the work by patient group. Check the time at the desk and the response together. Check the rule that would confer responsibility or identify the missing rule. A plan to assign a coordinator leaves the actual assignment open. | Stop with the proposed arrangements unless the job also calls for ethical mediation, an assessment of evidence, a staffing decision or a finding about actual assignments or work. Establish who may decide each matter before acting. For actual performers, local kinds, assignments and any required F.6 attribution see §4, step 4. |
| AI-agent review where local autonomy conflicts with policy | Which choices can stay with the agent under the applicable policy? | Trace a choice back to the evidence and authority it needs. Try changing how the agent receives updates or when another participant must decide. Check which choices would remain open (§5.2). | Establish any safety, release, gate or causal claim separately under the applicable pattern. |
| Method family whose shared template shortens drafting and lengthens review | Which arrangement gets an acceptable document to its reader earlier? | Compare drafting and review of each document with use of the template. Another candidate separates reusable checks on the common material from checks that need the completed document. Establish which checks can travel with the template. | Use the qualifying conditions and the reviewer’s availability to decide what can already be recommended. See §5.1. |

#### C.32:5.1 - Choose an arrangement for an accepted document

A team must deliver a document after an independent review. Under one design the author drafts for 50 minutes and the reviewer needs 20 minutes. A shared template changes those times to 35 and 30 minutes. Both designs preserve the same review of the finished document. For this comparison assume those durations, a common start, an immediately available author, review after drafting and no rework. The reviewer has time to finish once available, is authorized to accept the document and accepts it when the review ends. In this agreement, delivery occurs when the accepted document becomes available to the reader. Acceptance gives the reader immediate access.

If the reviewer is ready for either handover, the template delivers at minute 65 and the existing arrangement at minute 70. Even this joint improvement would fall short if we required delivery within an hour and at most an hour of combined effort. Where could we save another five minutes of work on the path to delivery (§4, step 3)? Set both limits aside. Which design delivers earlier with a later appointment? If the reviewer first becomes available at minute 60, both drafts wait. The existing arrangement delivers at minute 80 and the template at minute 90. The template now saves five minutes of effort at the cost of ten minutes to delivery. The earlier delivery now comes from the original design. Even an inexact appointment can settle the choice. Availability by minute 39 puts the template ahead throughout that range.

How late can the reviewer arrive before the recommendation changes? If the reviewer becomes available at minute *r* and starts as soon as the draft is ready, the existing arrangement finishes at max(50, *r*) + 20 and the template at max(35, *r*) + 30. For *r* below 35 the reviewer waits for the draft in either design. From 35 to 50 only the template review loses time as the appointment slips. At 40 the two finish together. After 50 the template always costs ten more minutes of elapsed time. The template finishes earlier exactly for *r* < 40. A latest arrival of 39 suffices for a strict gain even if the exact appointment remains open ([§4, steps 3–5](https://fpf.tools/C.32:4)).

A third design could qualify common material once and review its use in each finished document. Who can authorise reuse of that finding? For each document apply [step 5](https://fpf.tools/C.32:4) to the finding about that material. Could a local edit invalidate it? A new heading in the template leaves this work in place unless a check or its input actually changes.

These times are consequences of the stated designs. Suppose instead that accepted documents are delivered together at minute 100. Both designs then meet the same delivery time under either appointment. If the recipient chooses the lower effort at equal delivery, the template can be selected without first resolving the appointment. To establish how long a particular release took, use its actual start and the event promised to the recipient. Use the delivery terms to identify the event and its evidence. Check what triggers the portal entry. A timestamp for the moment this reader gained access to this version can establish availability under this agreement. The first recorded download may be much later. If delivery is complete when a named recipient receives the document, establish when it reached them. If the agreement also requires their acknowledgement to complete delivery, use the time of that act. A receipt at minute 100 followed by a required acknowledgement at minute 120 completes delivery at minute 120. To establish what passed review, use the applicable criterion and the review result for that document. A comparison across releases also depends on what they had to deliver, reviewer availability and any rework. A shorter observed release can raise a question about the design without identifying what caused the difference.

**Can the authors change their method without consulting the delivery team?** Suppose the larger job now promises delivery by minute 80. The reviewer first becomes available at minute 50. Either drafting method produces an accepted document in time, at minute 70 without the template and minute 80 with it. The delivery team can offer immediate access or take ten minutes after acceptance to prepare a separate channel for the recipient. Each of those services works with the original method. Which choices can we keep?

As long as setup follows acceptance, keeping both services available requires acceptance by minute 70. To retain both drafting methods as well, the review of a template draft must therefore start by minute 40. An earlier appointment could do it. Unlike the strict gain above, the delivery promise includes equality at the limit. Telling the delivery team which method the author chose would let them avoid a late delivery by withholding one service. That would cost the recipient a choice.

**Could we keep the appointment and all the choices?** At minute 80 there is no time left for preparation. Which of the ten minutes actually need the accepted document? Suppose a separate operator needs only the recipient’s address for setup. The operator can start by minute 70 and work for ten minutes without delaying review. Access takes no further time once the document is accepted and the chosen route is ready.

**Can the recipient choose at acceptance?** Suppose we promise that choice and delivery by minute 80. The operator learns the choice instantly. If we can prepare the separate channel without committing the recipient to use it, we can start at 70 and meet both promises with either drafting method. The channel might go unused. But if only a request authorizes setup, a request at minute 80 leaves ten minutes of work and no time to do it. Requiring the recipient to order the channel by 70 would take away the promised late choice. If only the request authorizes setup and the operator can start on receipt independently of review, minute 70 itself works. This is the [last feasible choice](https://fpf.tools/C.32:4) for that offer.

When the agreement permits early setup, does the delivery method also allow it? If so, we can keep the method and arrange the operator’s time. Suppose instead the agreement defines this delivery method by requiring approval before any setup. Then starting earlier would mean adopting a different method. Is a replacement allowed? If the requirement also binds any replacement, this proposal fails. Can we instead qualify enough common material in advance to save ten minutes of final review, with the same assurance and without taking time the reviewer needs elsewhere?

**Which team could switch first?** Suppose the change is permitted. The authors want to start using the template and the delivery team wants to prepare the channel in advance. Both the original and the proposed arrangement meet the promise of a choice at acceptance and delivery by minute 80. Keep the appointment at minute 50. Which jobs would lose the promise during the change?

A single template draft reaching the old delivery service can leave no time to open the channel. The new service can also handle the original drafts. For one job at a time, with no other changeover costs, the delivery team can go first. If the authors must be free to go first too, what could cover just that interval? Reserve a review starting by minute 40 for every template draft that might still need the old service. A start at 40 gives acceptance at 70 and leaves ten minutes for either choice. Before releasing the extra slots, check which drafts still rely on them. Check [what each team can tell before committing the next job](https://fpf.tools/C.31.IA:4.5). If the early appointment cannot be secured, [reopen the order or grouping of the changes](https://fpf.tools/C.32:4).

#### C.32:5.2 - Find the condition a proposed bearer cannot meet

In each row follow the [required function](https://fpf.tools/C.32:4) into the proposed arrangement. If the design falls short, trace the first unmet demand to what the proposed part would need from its surroundings. Try changing that supply or using a different part. Where evidence is missing, specify what would show whether the arrangement meets the demand.

| Situation | First C.32 step | Candidate repair |
|---|---|---|
| A sterilization function is placed in a shared field module, but the field placement has no power and no certified evidence relation for that heat cycle. | Keep the functional demand separate from the module and placement structures. | Identify what must be true at the point of use. Consider an earlier operation only if its effect can be maintained and accepted there. Otherwise seek an eligible local bearer and supply, change the location or reject the design. Assess missing evidence separately. |
| A graph of an ML system shows retrieval, planning and action. In the proposed arrangement no interface enforces limits on use and no one has responsibility for refreshing evidence. | Follow an outdated item from retrieval to the point where it could affect an action. Check the components, interfaces, control rules and responsibilities separately. The graph alone cannot establish these omissions. | Try a retrieval service with a named party responsible for updates, supervision before action or a narrower range of permitted uses. Check the direct rule and actual parties before asserting responsibility. Report a missing rule where necessary. Reject an arrangement that cannot meet the demand. |
| A description calls review automatic. It identifies neither a system to perform it nor anyone responsible for exceptions. | Take one required check. Trace what must be inspected and how the result would be warranted. Consider what to do if the available evidence or an automated check leaves a case open. Use A.6.F to clarify which operation the system should perform and §4, step 4 to find a possible system. Look for a rule that makes someone responsible for the exception. | Propose an assignment, split the check or revise what evidence it covers within the brief. Cite the direct responsibility rule or report its absence. Until supported, keep automation as a suggestion. Use §4, step 4 for actual assignments, work and any precise attribution after performance. |

#### C.32:5.3 - Can the field team choose either module first?

A field team can replace two modules one at a time. It must be free to put either new module into service with the other still unchanged. The plant must test each chosen pair together after the call requesting that replacement. Both mixed pairs and the final pair will pass and be cleared for service as soon as the test ends.

The plant learns the order on the first call. The two mixed pairs need different settings of the plant’s only test fixture. It can hold just one setting at a time. The plant can prepare either setting in advance. The first test finishes in time if and only if the correct setting is in place when the call comes. Once the first replacement is accepted, there is time to reset and qualify the final pair.

With one fixed setting the plant must anticipate the order. Two schedules, each feasible on its own, cannot give the field team the choice. Keeping both settings ready on separate fixtures restores that choice if the line can use either on notice and finish the remaining work in time. Agreeing on the order beforehand could favour the cheaper single fixture. What if advance tests counted? One fixture could cover both orders if the plant could qualify one mixed pair early, prepare for the other and rely on the earlier result until it was needed. If requests may overlap, [check whether the line can serve both](https://fpf.tools/C.32:4) by their respective deadlines. [What makes the joint test necessary](https://fpf.tools/C.32.CONWAY:5.3)? Could the teams [redesign the interface](https://fpf.tools/C.32.CONWAY:4.1.1) so the approval rule would let them qualify each module separately?

