---
chunk_kind: "child"
pattern_id: "C.32.MWA.PP"
pattern_title: "Construct and Compare Method Performance and Provision Arrangements"
section_id: "C.32.MWA.PP:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.MWA.PP/C.32.MWA.PP__007_archetypal-grounding.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "C.32.MWA.PP — Construct and Compare Method Performance and Provision Arrangements"
  - "C.32.MWA.PP:5 — Archetypal Grounding"
line_start: 85479
line_end: 85686
dependencies:
  - "A.3.1.MI"
  - "A.3.1.QM"
  - "C.11"
  - "C.32.MWA"
  - "C.39.RQ"
keywords:
---

### C.32.MWA.PP:5 - Archetypal Grounding

The first case shows a cheaper relation-only stop; the next preserves several work grains and a purpose-sensitive trial; the release comparison separates peak demand, total burden, evidence history and recovery. Later cases develop distributed provision, voluntary participation and qualified AI. They illustrate different uses of the same Method, not stages or its domain boundary.

#### C.32.MWA.PP:5.1 - Cheaper Clarification: Several Methods, No Composite

In a safety-relevant release, `M-HW-Verify`, `M-SW-Integrate`, `M-Supplier-Approve`, and `M-Release-Authorize` are identified Methods. Hardware verification and software integration can contribute during overlapping intervals from differently versioned evidence. Supplier approval produces a signed result later. Release authorization uses the safety result and signed-evidence condition.

The selected structures are:

| Structure | Direct relation and truth |
| --- | --- |
| Method structure | Four Methods are co-used; no `methodPartOf` or composite-Method relation is shown to obtain. |
| Work structure | Some verification and integration Work may overlap; bounded Work set `W-TraceAcceptReject-17` contains one human accept/reject occurrence for every AI suggestion used by the branch; signed evidence and accepted safety result are first–then guards for release authorization. |
| description structure | the release WorkPlan carries intended dates and allocations; Method accounts carry reusable checks and guards; the case account asks whether the signed pinout meets the release evidence condition. Keep their subjects and needed correspondences separate. Different descriptions alone establish no architecture alternatives. |
| allocation structure | admitted Systems `TraceReviewer-17`, `SafetyReviewer-17`, and `ReleaseDecider-17`; their decision Work; covering assignments `ASG-TraceReview-17`, `ASG-SafetyReview-17`, and `ASG-ReleaseDecision-17`; permission `PERM-TraceAcceptReject-17`; and direct authorities `AUTH-SafetyEvidence-17` and `AUTH-ReleaseDecision-17` remain separate; shared capacity can constrain later alternatives. |

`ARS-EC417-RelationOnly-1` records the smaller clarification: retain the four Methods and their direct result-use, permission, and authority relations without naming a composite. The question here is only whether co-use supports a Method-whole claim. `B.1.5` supplies the composition test; where an architecture claim is made, `C.30` distinguishes the claimed structure from obtaining relations. No composite is established by the evidence shown, and no rival arrangement is at issue. Stop with that clarification, not a completed C.32.MWA.PP comparison. A later choice about provisional supplier evidence opens the genuine alternatives in :5.3; their comparison can also end without creating a Method whole.

#### C.32.MWA.PP:5.2 - Simultaneous Multigrain Contributions with Local First–Then Relations

In a separate five-day Method Engineering case, `ME-W0` is the bounded project adaptation Work. `ME-W1` repertoire-recovery Work, `ME-W2` candidate-account formation Work, `ME-W3` description/tool-proposal Work, and `ME-W4` evaluation Work are parts at the next finer grain; trial Work `ME-W7` is part of `ME-W4`. During the same five-day interval, continuing product-engineering Work `ME-W5` and repository-maintenance Work `ME-W6` overlap `ME-W0` but are not its parts.

The repertoire-recovery Method contributes through `ME-W1`, candidate-account formation through `ME-W2`, description/tool proposal through `ME-W3`, and trial/evaluation Methods through `ME-W7` and `ME-W4`. Product-engineering and repository-maintenance Methods contribute through the external performances `ME-W5` and `ME-W6`. Each overlaps some of `ME-W0`. The composition scales follow from the chain through `ME-W0`, `ME-W4` and `ME-W7`. To claim that the external performances also compete for a resource at a given moment, identify their relevant activities and intervals.

Two local precedence relations hold within the five days: `ME-W1` precedes `ME-W2`, and `ME-W3` precedes the relevant evaluation decision in `ME-W4`. The external activities can occur at different times within the five days. A teaching sequence can present recovery before evaluation. To assign a constituent to a Method, establish its part in the same reproducible way of working.

Consider a minute inside trial Work `ME-W7`. The participant follows the proposed unit-review description, converts a supplied measurement and compares it with the stated tolerance. Performing that comparison is part of carrying out the trial; the trial is part of evaluating the proposed description in `ME-W4`; that evaluation is part of the project adaptation `ME-W0` currently under way. The encompassing evaluation and adaptation are ongoing through this performed action, although their conclusions have not yet been reached. This is a constituent connection, not an inference from the five-day overlap.

The evaluation purpose changes how the trial is performed. If the purpose is to test whether a reader can recover a conversion rule from the description, supplying the rule as a spoken prompt would defeat that use. If the purpose is instead to measure supported execution after instruction, the same prompt may be appropriate. The arithmetic can be correct in both cases while one trial fails its encompassing purpose. Keep the participant's result, the help actually supplied and the evaluation conclusion distinct. B.1.5.EW recovers this connection; B.1.5.RS applies when replacing a shared trial or checking Method across differently intended evaluations.

#### C.32.MWA.PP:5.3 - Possible-Future Alternatives: A, B, and B2
**Example of finding work to transfer.** In EC-417 the project team plans to integrate software 21 days before release (`D-21`). The team expects the signed supplier pinout for the wiring harness 13 days later (`D-8`). Can the team use a provisional pinout for integration and still check the proposed release against the signed one in time?

**How much time is missing?** On `D-8` the safety engineer has `3.20 h` for the release, 40% of an eight-hour day. The engineer checks the links from the affected safety clauses to the implementation and verification results. With preparation or recording of the safety decision, that takes an estimated `2.07 h`. The review board takes 20 minutes. That leaves about `0.80 h` to compare the signed pinout with the provisional edition used for integration. Preparing the comparison alone would take the engineer `2.00 h`. The shortfall is about `1.20 h` before any additional verification or rework on that day.

**What part can move?** Work back from the safety decision. The safety engineer acting as reviewer needs to know what changed between the two editions and which checks the changes affect. Look for someone who can recover the edition actually used at integration, compare it with the signed edition and locate the affected fields in the integration records. That person could prepare the comparison. The safety reviewer would still have to check that comparison. How long would the remaining work take? Could the preparer get the result to the reviewer in time? These questions give the team a way to develop a third alternative alongside waiting for the signature (A) and having the safety engineer do all the preparation (B).

In the proposed split (B2), allow `1.60 h` for the supplier-configuration practitioner to prepare the comparison and `0.40 h` for the safety engineer's part of the preparation. Estimate the two contributions separately. The shortfall gives a lower bound on the saving needed from the engineer. The other participant’s effort depends on their own tools and access. FPF.Reference:16.9.7.1 describes what the reviewer receives.

| Alternative | Work and allocation structure | Capacity and consequence |
| --- | --- | --- |
| A | wait for signed evidence before software integration; one final board | prospective pre-entry alternative; under baseline signed evidence at `D-8`, misses the `D-21` integration slot |
| B | integrate from an explicitly versioned provisional edition at `D-21`, preserve that basis and uncertainty, and reconcile it to signed evidence at `D-8`; safety engineer performs all `2.00 h` signed-delta preparation | on the `D-8` peak day: `2.00 + 0.33 + 2.07 = 4.40 h`, or `0.55` of an eight-hour day; exceeds the `0.40` limit |
| B2 | same Work order and evidence-history rule as B; supplier-configuration role performs `1.60 h` of preparation and safety performs `0.40 h` | on `D-8`: `0.40 + 0.33 + 2.07 = 2.80 h`, or `0.35`; including the separate `D-21` board, the listed safety work totals `3.13 h` per release versus `4.73 h` for B, before any further verification or rework |

**Check the period you are counting.** B and B2 each have a 20-minute board on `D-21` and another on `D-8`. Each is within the 45-minute meeting limit. The table uses `0.33 h` per board throughout. B2 leaves about `0.40 h` for any further verification, handover or integration rework by the safety engineer on `D-8`. Near the limit, use the full meeting time and check the uncertainty of the estimates. For B2, can the preparer start when the signed pinout arrives and finish in time for the review? For example, a free afternoon would be too late for a morning board. Saving time across the release cannot make up for being short on the day it is needed.

**What must survive the transfer?** Under B or B2, the signed edition supersedes the provisional one as evidence for safety closure. Keep the provisional edition, its uncertainty, its use on `D-21` and the comparison with the signed edition. Which evidence did the team actually use at integration? The final pinout alone cannot answer that question.

**What can the decision maker authorize?** The timing mismatch (`DC-EC417-CadenceMismatch-1`) and capacity comparison give a reason to consider a trial of B2. Its effect on reopening releases remains `unsupported` (`CUR-EC417-CadenceEffect-1`). `AD-EC417-B2-Trial-1` allows up to three trials under FPF.Reference §§16.9.5–8. Establish coverage for each release.

For EC-417, check the safety and release assignments and mandates before the `D-21` decisions. `SafetyReviewer-17` judges the entry evidence before `ReleaseDecider-17` chooses the branch. AI use is optional. For each AI suggestion used by the branch, verify `TraceReviewer-17`’s dated acceptance or rejection in `W-TraceAcceptReject-17`, the result, the covering assignment and the exercise of the current `PERM-TraceAcceptReject-17` (FPF.Reference §16.9.5).

To meet the integration slot with A, check that the signed evidence will be available in time and that the team can do the work with its capacity and authority. If the team lacks versioned provisional evidence or supplier preparation, or cannot meet the confidentiality, permission, assignment or authority conditions, B2 is unavailable. The decision maker may have authority to wait. With signed evidence due at `D-8`, waiting still misses `D-21`. Try to secure what is missing, find another permitted arrangement, seek an authorized change to the commitment or defer the work. Once early B2 integration has occurred, A is no longer a possible history for that release.

**When is it time to change course?** Before entering B2, work back from the scheduled review on `D-8`. When does the preparer need the signed edition? Who can still change the arrangements if it is late? Allow for the time to notice the delay, reach that person and act. Agree when to check even if the supplier sends no message.

For example, say the comparison has to be ready by noon. All 96 minutes of preparation by the supplier depend on the signed edition and the safety engineer then needs 24 minutes. Even with immediate handover, preparation has to start by 10:00. The team can book a later review that same day within the trial limits. Booking takes 15 minutes and closes at 10:00. To keep that option, start booking by 09:45. To time the reminder, work back from 09:45. Allow time to notice it, check for the signature, decide and reach the person who can reserve the slot. If those steps together take two minutes, set the reminder for 09:43 or earlier. At 09:45 the team may still be unsure whether the signature will arrive by 10:00. Is keeping both options open worth the cost? If the signed edition first arrives at 11:50, it is available at the meeting but the team cannot finish the comparison by noon.

A new booking moves the agreed signature checkpoint only if the agreement says so. If the signed edition is present but comparison or verification is unfinished, withhold release. Can the team finish within the agreed limits and secure the required decisions? This alone does not trigger R.

**After early B2 integration**, missing signed evidence at the agreed `D-8` checkpoint means withhold release and enter R. Count the failed trial even if recovery succeeds. Keep the provisional edition, uncertainty and integration history.

Work back from `D0` through fresh release and safety decisions, verification and comparison. Can the team still do the work? A full repeat takes `1.60 h` supplier preparation and about `2.80 h` safety work including a board. After two boards another requires an authorized change of schedule. On each day combine actual and remaining work, including further verification and integration rework. Check the new peak. Establish any rollback needed after `D-1` separately.

On arrival of signed evidence record the differences, re-baseline and repeat the comparison and affected checks while feasible and authorized. Record whether the team retained, reversed or repeated integration. A reused AI suggestion needs a fresh review. At a stop count actual work. End R and AI support by `D0`. For unresolved closure withhold release and apply the next-slot rule in FPF.Reference §16.9.8.

**Return to the choice before integration.** The team is comparing possible arrangements. Implementation and any trial releases are later Work. What if signed evidence is already available on `D-21`? This makes A eligible for comparison. The choice still depends on capacity, authority and value. A later change in availability cannot alter which edition was actually used earlier.

In that pre-entry variant, suppose the existing signed-first arrangement has adequate current capability, capacity and release evidence, and the same comparison reveals no useful gain from provisional-first preparation. The team can finish by retaining A on that basis. Planning an extra B2 trial would consume the safety attention needed for the current release without changing this decision. Changed evidence timing or capacity can reopen the comparison. The baseline case has a thirteen-day mismatch and supports up to three B2 trials under their stated conditions.

**Back to other arrangements.** Use the shortfall to work out how much time a change would have to release. Find the contribution that could move and estimate the work on both sides of the transfer. The figures and capability assumptions here belong to the constructed case. The next example uses the three teams’ account of their practice. A claim about an E.18.NET network would also need evidence for the connections a diagram depicts.

#### C.32.MWA.PP:5.4 - Three teams: development in ordinary work without creating a new office

**The supplied practice.** Three engineering teams have adequate Methods for their current technical work. They want both reliable subject review and a culture of continuing development. A recurring pattern has become visible: a team's deliverable passes its own checks, but the receiver repeatedly performs extra interpretation before using it.

The supplied development practice connects several contributions:

1. A participant examines a completed result and its receiving use, notices a consequential difference, and formulates a question. B.5.PI supports the move from the apparently finished deliverable to the receiver's remaining difficulty.
2. The participant and a coach construct a bounded next attempt. The coach helps problem formation and choice; the relevant technical expert qualifies the subject condition that makes the attempt interpretable.
3. The participant performs the agreed attempt in a permitted setting, examines what became possible and what failed, and updates the usable means.
4. After a successful result, the participant formulates a further worthwhile question or gives a reason to consolidate. C.40.CD supports the new problem arising from the achieved result. The coach examines the participant's contribution without silently supplying the promised independent choice.
5. Another participant can obtain the relevant Method and its limits through the ordinary shared means. Whether it is taken up and continued remains a separate cultural question.

These connections require different competence and authority. The coach cannot approve an unknown technical inference. The technical expert need not own the person's development choice. A team manager can reserve work time but cannot turn an unsupported experiment into valid subject evidence.

**The receiving demand.** The initial ambition is two bounded attempts per team each week: six total. Each normal attempt requires two hours of the participant's own work, one hour of qualified coaching split between initial formulation and examination of the result, and half an hour of the relevant technical expert's review before the attempt. Common access, scheduling and material maintenance require one hour per week. These are the qualified demands assumed for this comparison.

Each team has four approved participant-hours and one hour of its own technical expert's time. Each local leader has one approved hour and the competence to coach one such attempt. A practitioner who already helps several teams has four approved hours for this use. None of these hours may also be spent on protected current delivery.

**Construct alternatives around the difficulty.**

| Candidate | How the contribution would be obtained | Consequence under the stated weekly conditions |
| --- | --- | --- |
| Put all coaching and common work with the shared practitioner. | Six coaching-hours plus one common hour use the same qualified person. Local experts retain technical review. | Seven hours are required; four are available. A new office title does not repair the overload. |
| Put coaching only with the local leaders. | Each leader handles the team's two attempts. | Each needs two hours and has one. The common access and maintenance work also needs a performer. |
| Distribute coaching and retain one shared support contribution. | Each leader coaches one local attempt. The shared practitioner coaches the other three and supplies the one common hour. | Local coaching uses three hours; shared coaching and common work use four. Technical review uses one hour in each team. Participant work uses four hours in each team. The totals fit. Check timing below. |
| Obtain coaching externally while retaining subject review locally. | A qualified available provider offers six coaching-hours plus its own preparation. The shared practitioner spends two hours on context/receiving work and one on common means. | The provider's stated first-week price is 800 units against an authorized ceiling of 900. The price fits. Check that the provider and teams can work in the required order. It releases local coaching capacity but adds dependence and recipient–provider coordination. |

Explicit reservations and shared means can support this distribution in the existing workplaces. A new office changes the calculation only through what it supplies or costs, such as a decision on competing priorities or responsibility for continuing access. Use a federation account only if independent services and their coordination require it.

**Check time as well as totals.** Suppose the teams can reserve the following compatible times. Common access and scheduling take half an hour before the first use, maintenance half an hour after the last. In each team both participants prepare questions on Monday. The first meets the leader for half an hour on Tuesday. The shared practitioner then coaches the second participants in three successive half-hours. Each team’s technical expert reviews the two proposals in separate half-hours on Wednesday before Thursday’s attempts. Repeat the coaching schedule on Friday to examine results. Each participant’s two hours cover preparation, attempt and examination including both coaching meetings. The four-start arrangement below simply drops two shared coaching pairs and their associated work. Without the appointments, hour totals alone leave feasibility open.

The allocation preserves who performs the difficult operations. A coach who writes the participant's next question may obtain a better proposal but would change the mastery observation. A technical review arriving after the attempt cannot qualify its prior conditions retrospectively.

In this distributed arrangement six normal attempts leave the shared practitioner and technical experts no margin for overruns.

**Select a first commitment.** For the first week managers authorize four starts. Each team uses its leader for one, and one team uses the shared practitioner for a second. Local coaching totals three hours. One shared coaching hour and the common hour leave two shared hours in reserve. Technical review needs one hour in the team with two cases and half an hour in each other team. Participant demand is four, two and two hours respectively.

Four attempts include all teams and suffice this week. The managers value two shared hours to investigate overruns more than two extra local starts. They prefer the reserve and retaining the 800 units to potentially adding two starts and releasing three leader-hours while paying for outside coaching and coordination. A deadline requiring six, more valuable competing work, a better offer or inadequate local coaching would reopen that comparison.

If the team with two cases lacks a timely technical review, stop the dependent attempt. Obtain another qualified reviewer or revise the timing and commitment. The shared reserve supplies neither technical review nor participant time.

Reconsider the four-start limit if the work fits reliably and the reserve has less value than the extra attempts.

In the first constructed use, a participant finds that the receiving team has to reconstruct why a parameter was chosen. The relevant technical Method can supply that reason, but the original handover omitted it. The participant changes the handover and tests it with the receiver. After successful use, the next question concerns whether the same explanation works when the receiving team uses a different model. That question is not answered by celebrating the first improvement. Its subject relation may require further construction before another attempt is authorized.

The observation can support the performed local result and the participant's demonstrated contribution. It does not by itself establish stable culture across all teams. The shared means make the qualified Method and limitation available to another participant; a later use can examine whether the practice continues without the original coach supplying its decisive choices.

**Change a condition.** Suppose the shared practitioner becomes unavailable for two weeks. The distributed six-case candidate loses a contribution. Local leaders can coach three attempts, but common maintenance and the remaining coaching are unprovided. The available external offer can preserve more work if its required receiving/context contribution is assigned and available. Alternatively, the managers can accept a smaller temporary result and supply the common work through another qualified holder. The earlier choice does not survive merely because its organization chart is unchanged.

If the local leaders instead acquire two available coaching-hours each and the common work is already supplied by an existing operations arrangement, six normal attempts may be obtained without the shared practitioner's coaching. That changed competence-and-capacity basis, not a universal preference for decentralization, justifies reducing shared execution.

#### C.32.MWA.PP:5.5 - A voluntary provider community: common access without ownership of every mastery

**The supplied network and the boundary.** A professional association helps independent engineers–managers develop their practice. Its account connects personal development, peer examination, creation of reusable methods, delivery of help and cultural continuation among members. Its provider work is distinct from the members' client work. Members are not employees of the association, and their clients have not delegated authority to it.

One member wants to improve decisions in a familiar project setting. Another encounters an unresolved technical relation in a new professional field. A third has successfully changed a practice and wants to explore the next attainable challenge. These are legitimate entry situations for the selected development practice; they are not three instances of the same course.

The association's coordinator can establish contact and obtain a qualified provider, but cannot certify every technical proposal. Examine these three proposals, retaining the missing contributions that can change the decision.

A universal internal expert team would need subject competence and maintained evidence across all requested fields. Those contributions are presently absent and have a substantial carrying cost. A common portal alone would be cheaper, but would leave questions unresolved after intake. A bounded common access function can instead obtain development facilitation from one provider, technical contributions from selected specialists, and research from another where a qualified Method is missing.

The third arrangement is not complete until a request can reach an available contributor and return in a usable form. For the familiar case, the subject Method is supplied, the member retains responsibility for their own project choices, and a coach helps them formulate and examine the next change. The client's permission for an intervention must be obtained where required. An association membership does not supply that permission.

For the unresolved technical relation, the available specialist explains what is not known and proposes an inquiry that could discriminate between two constructions. The association can offer that bounded research contribution if it is strategically included and resourced. It cannot advertise acquisition of a settled mastery before the subject Method exists. If it elects not to enter that field, it can provide a referral or decline the unsupported offer. The member's legitimate need and the association's strategic remit remain different questions.

**Follow the moved burden.** The proposed shared service initially assumes that members will donate unlimited specialist review. Looking from the common provider's scale, the arrangement is inexpensive. Looking from each member's client commitments, the same work displaces paid delivery. No enforceable or voluntary contribution has been obtained.

Repair the arrangement with bounded commitments: for example, a willing specialist accepts one named contribution within an agreed window, with the permitted source material and an explicit refusal or failure return. The coordinator can use that contribution under its limits, not promise the specialist's continuing unlimited availability. If the provider cannot sustain the receiving work and compensation or reciprocity, narrow the offer rather than treating participation as a moral debt.

For the successful third member, the next development question is constructed from what the successful change made possible. The member may use peers or AI, but the provider must not covertly decide every next challenge if independent self-development is promised. If the member chooses ongoing expert-led development instead, state that different assistance condition openly.

**Change a condition.** A member asks the association to require the same practice in all member firms. The current voluntary network provides no such authority. The provider can explain the proposal, seek agreements and arrange supported trials. A participating firm can then establish its own local assignments and resources. The association cannot skip those local architecture decisions by declaring a common culture.

This changed condition distinguishes cultural availability from corporate enforcement. It also shows why one shared Method and common access do not make all receiving organizations parts of one provider.

#### C.32.MWA.PP:5.6 - Capable AI changes the whole arrangement, not just the coach's speed

Return to the three-team case in :5.4, but change the available means. Stipulate that appropriately configured agents are qualified to help with problem formation, elicit and examine the participant's own judgement, retrieve the approved subject Methods and perform the relevant bounded technical review. They have authorized access to the needed data and can act within specified experiment limits. These are scenario premises to be established before reliance; cheap tokens alone do not supply them.

The new candidate does not need to route every case through a central human coach. Participants can work with their own authorized agents at the relevant workplace. A maintained common service supplies Method versions, access, evaluation and recovery. A provider may operate that service; it need not be a new internal office. Local managers retain or delegate the allocation decisions according to the current authority.

If the human mastery promise is unchanged, the human has to perform the contribution to be learned. The agent elicits that judgement before supplying answer-bearing help and examines later use under the promised support conditions. It can provide coaching and technical review without requiring a human to repeat each operation solely because the former arrangement used one. The participants' two hours per case remain in the capacity account; cheap AI has not made their practice free.

A materially different candidate gives the agents responsibility for recognizing opportunities, constructing and selecting bounded changes, conducting authorized work and returning results and exceptions. If the recipient needs an organizational development result rather than every employee's independent mastery, this can be a serious arrangement. It changes the human-learning promise and must be compared at that revised strategic result, not credited with human mastery the people did not acquire.

The central-office option can be better when subject evaluation, confidential information or expensive shared infrastructure must be maintained once for many receivers. Conversely, trustworthy local agents with available common means can eliminate the original coaching bottleneck and its associated coordination. Compare those complete arrangements; neither “keep people in control” nor “replace the office with agents” supplies the configuration.

**Change a condition.** The agents can generate plausible questions but cannot use the decisive field measurements, and those measurements require a scarce physical facility. The bottleneck moves into access and experiment performance. More autonomous reasoning does not increase facility capacity. Recalculate which attempts can be performed, obtain the required access or choose a different question. The AI-rich arrangement remains useful for some work without supporting the original throughput claim.

If an agent proposes to change the very Method or evaluation means on which its qualification depends, separate that development work from ordinary enactment. Obtain the relevant subject and assurance result before extending the permitted use. The common service's role may change from case-by-case help to maintaining qualified means, while the actual authority and receiving conditions remain explicit.

#### C.32.MWA.PP:5.7 - Obtain a weekly comparison and distinguish the learner's own contribution

These examples illustrate how the purpose of the work affects the choice of arrangement. The weekly comparison uses assumed effort estimates. Actual savings and AI reliability depend on the work and the available support. To estimate savings or assess AI reliability in another project, use §4 and the Methods it draws on with evidence from that project.

##### C.32.MWA.PP:5.7.1 - Obtain a weekly comparison with limited specialist time

A team needs a comparison of changes in twenty supplier notices before its weekly planning decision. The result must preserve the applicable source version, changed conditions and any unresolved implication. The recipient needs the comparison, not personal mastery of every extraction operation. In this case, representative prior use supports two ways that meet the same acceptance conditions.

| Specialist work for one weekly comparison | Current manual way | Qualified AI-assisted way |
| --- | --- | --- |
| Prepare the source comparison | 3 hours | 0.5 hours |
| Check decision-bearing source claims | 1 hour | 1 hour |
| Correct, integrate and use the comparison | 1 hour | 1 hour |
| Total recurring specialist time | 5 hours | 2.5 hours |

The assisted way takes another 1.5 specialist hours to set up. Only three are free each week after standing commitments. Setup and the first comparison together need four, so the owner reserves the setup time the week before. If that week already needs 2.5 hours for another comparison, the same conflict recurs. Check both weeks before promising the change. The supplier releases the twenty notices by 09:00 Thursday. The specialist can prepare the comparison from 09:00 to 09:30, check the draft from 10:00 to 11:00 once the agent has returned it, and correct and use it from 11:00 to noon. Those bookings and timely access to the draft make the noon decision feasible under the estimates. Three free hours on Friday would give the same weekly total and miss that decision. Two comparisons with no shared work would exceed even the weekly capacity.

The agent receives the twenty applicable notices and the comparison question. It may read the supplied material and prepare an internal draft; it has no authority in this case to amend supplier terms or publish externally. A source-checking return preserves a notice's condition: a changed lead time applies to new orders after a specified date. The receiver uses that condition to separate new orders from the existing backlog. A draft that applied the new time to every order would fail the receiving use even if generation completed without an error.

The worked arrangement ends with the used comparison and its unresolved items. If the supplier portal goes offline, a retained notice or prior check can still establish the edition and the order dates it covers. Check whether it meets the receiving terms. Reopen the affected conclusion if a consequential condition or the notice’s currentness remains unknown, or if the agreement requires a fresh check with the supplier. If correcting the drafts begins to exceed the estimate, reopen that candidate's effort and qualification. Faster generation alone does not establish the original capacity claim.

##### C.32.MWA.PP:5.7.2 - Change the purpose to the person's own capability

Keep the reporting task, but add a separately chosen purpose: an analyst must learn to identify when a changed source condition alters the comparison. The AI-assisted production arrangement can continue supplying this week's usable result while the learning work is arranged. Include the learning time in the same capacity account.

Use appropriate learning Methods to design representative practice and perform it with feedback and correction. Give the learner a relevant notice and its receiving question, with the assistance permitted for this learning purpose. Ask the learner to identify the condition, show which conclusion it changes and explain why. Feedback addresses the observed omission; a subsequent attempt tests the repaired operation. Giving the answer before an attempt may support production while defeating the particular evidence sought about the learner's own performance.

If the analyst will also have to recognize when this comparison is called for, give them later planning requests at intervals through the same channel as ordinary work. Retain the usual access to notices. Leave the choice of method and records to the analyst. One request might need only the current quoted date. Another turns on whether orders already accepted fall under a changed term. In the latter, observe whether the analyst identifies the applicable premise, looks up the order and effective dates, and uses that relation to answer. Naming the two dates beforehand would let the analyst demonstrate the comparison with its inputs already selected.

When the claim concerns unfamiliar work or retained ability, use an assessment Method for that transfer or retention claim under the required support and timing conditions. One successful attempt supports only what was exercised. If the later work permits a source or AI aid, test the person's required contribution with that support instead of silently changing the goal to unaided recall.

Suppose the learner now notices that two apparently comparable notices use different order-date conventions. Recover the conventions from their sources, or ask a domain practitioner for the missing interpretation. Use C.39.MC if the comparison Method needs to change, and preserve comparisons whose premises hold. Use each result at its supported scope: the report supports this week's decision, the observed learning response informs further practice, and a qualified Method change can be reused under its conditions.

##### C.32.MWA.PP:5.7.3 - Which source of revision numbers can we give up?

Keep the twenty notices and the Thursday deadline. Now the planning team must be able to catch an omission by the drafting service itself. A supplier sometimes replaces a notice before 09:00. The replacement can change which orders qualify. A draft based on the old text can look exactly like the draft for a week with no replacement. Which parts of the checking can the team give up?

The supplier assigns every revision a fresh number and makes the final text available by that number. The draft cites the twenty numbers it used. The team has two ways to learn the final numbers independently of the service. It can receive the complete issue list directly or read the numbers from the supplier’s signed notices in its own inbox. Either comparison fits the first ten minutes of the checking hour. The remaining fifty minutes suffice to obtain any changed texts and check the claims. The planner can require a correction and use the corrected dates in the reserved final hour.

The team can have the drafting service manage one or both channels. For each channel it hands over it loses independent access to that source. Assume no other source can tell the team in time and the service returns only the draft. Either transfer works. Give up both and the team can receive the same twenty numbers whether or not a notice has changed. The planner still has an hour to check and the authority to correct the dates. Neither supplies the missing comparison.

**Who will notice that this safeguard has gone?** Consider keeping only the direct list. The supplier could start issuing that list through the drafting service next month. Even a complete list today gives the planner no warning of that change. Before handing over the inbox, arrange for the supplier to notify the planner directly while the team can still reclaim the inbox before the next check. Obtain the right to take it back and allow time to restore access and qualify the comparison. If those terms are unavailable, keeping the inbox now may be worth its cost. A different design is to let the service administer both channels while the supplier sends the team just the final numbers directly. The team needs the comparison, not the two administrative jobs.

