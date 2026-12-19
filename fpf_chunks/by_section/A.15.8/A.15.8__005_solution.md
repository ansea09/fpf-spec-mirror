---
chunk_kind: "child"
pattern_id: "A.15.8"
pattern_title: "Work-Performance Configuration and Recovery Testing"
section_id: "A.15.8:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.8/A.15.8__005_solution.md"
commit_sha: "4d7650afcd350a22dce87d42393b9429ebf96001"
heading_path:
  - "A.15.8 — Work-Performance Configuration and Recovery Testing"
  - "A.15.8:4 — Solution"
line_start: 34586
line_end: 34721
dependencies:
  - "A.1"
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.15.2"
  - "A.15.4"
  - "A.15.5"
  - "A.15.7"
  - "A.15.8"
  - "A.2.1"
  - "A.2.2"
  - "A.2.4"
  - "A.22"
  - "A.6.RCD"
  - "A.6.REL"
  - "C.11"
  - "C.2.1"
  - "C.2.P.DR"
  - "C.27.TA"
  - "C.30"
  - "E.23.CAE"
  - "E.23.CDI"
  - "F.6"
keywords:
---

### A.15.8:4 - Solution

For a question about remembering, use §4.2.1 directly. For the broader assessment, identify what service the recipient needs and which disruptions the arrangement has to withstand. To construct an arrangement, choose performers, supports and a way to recover or maintain the state. To assess a particular arrangement, take those facts from the actual Work or proposed WorkPlan. Follow the relevant dependencies through the disruption to the service the recipient obtains.

#### A.15.8:4.1 - Keep the focus and participating objects explicit

For a recurring service, the design describes proposed arrangements and the conditions under which they would work. The practitioner can compare them before choosing or scheduling a particular performance. For an assessment of actual Work the focus is one admitted `U.Work` occurrence. For an assessment of a particular plan it is the present `U.WorkPlan`, whose declaration-local content identifies the proposed performance.

Supporting Systems and values may be inside or outside a selected containing-System boundary. Their contribution, dependency, access, update, control, or other relations must be declared and supported when the result relies on them.

An arrangement remains ordinary prose unless another use needs a `U.Structure` admitted under `A.22`. An architecture claim enters only through `C.30`. A configuration account can designate several independently governed Systems and values without making them one whole or using a plural EntityOfConcern.

#### A.15.8:4.2 - Follow the seven-step configuration-and-recovery sequence

1. **Identify the required service, the decision and its scope.** For a design, establish what must continue, for whom, in what circumstances and by when. For an actual occurrence use `A.15.1`. For a particular plan identify the present `U.WorkPlan` under `A.15.2` and the intended performance it describes. Use `A.15.5` when entry readiness is at issue.
2. **Choose or recover the performing arrangement.** In a design, work back from the promised service to the contributions it needs and how each will be supplied under the allowed disruptions. For each contribution still to be allocated, ask what its performer must be able to do, with which access, discretion and authority, at what time. Look among the people, deployed services, machines, organizational units and outside providers available for this work. An existing appointment or an express requirement for personal performance can settle a choice. For an open choice compare the eligible arrangements on the service due, including coordination effort, time and continuity when these matter. One performer may continue using local support. Where another will take over, establish how it will obtain the necessary state, permission and access in time. For example, a museum can commission a contractor to return a checked inventory by Friday. A scanning robot may read identifiers, a deployed service may reconcile the records, and the museum may reserve the decision to accept disputed identifications. To promise the return, establish that the contractor can obtain the readings and that disputed records can reach an authorized decision in time, or that the order permits returning them as open. The commission identifies the contractor's undertaking. The scan and reconciliation histories can identify their actual performers. Several Systems can contribute without forming one whole. For an actual occurrence, distinguish performers from supporting Systems and establish the assignments or attributions the claim requires. For a particular plan, identify the intended performers in the WorkPlan's declaration-local content.
3. **Recover contributions and dependencies.** Translate words such as *attention*, *memory*, *computation*, and *checking* into sensing, selection, monitoring, operation, record, state, evaluation, communication, access, update, control, or other relations. For actual Work, retain only relations whose obtaining, loss, or change can alter continuation, result, or recovery of that occurrence. For a WorkPlan, retain only relations whose obtaining, loss, or change can alter the current plan, proposed configuration, or intended-performance content.

   For every attempted relation claim, name the participants and receiving use. When a current predicate definition, applicability condition, occurrence rule, or other governor can state or test it, apply that governor and preserve its result: use `factually unsupported` only when the available case basis is sufficient and the positive test fails, `missing-information` when a needed fact is unavailable, and an inapplicable or negative result only under the governor's own rule.

   Return `missing-governor` only when no current rule can state or test the attempted claim for those participants and that use. Name capability and authority only when their claims are current.
4. **Expose the minimum continuation state.** For each value needed after interruption, handoff, support loss, or delay, state what it concerns. Recover where it resides, who or what may update and use it, how currentness or consistency is determined, and what makes it usable on return, insofar as those details affect the continuation. Keep world state, claims, carriers, and cues distinct.
5. **Derive the conditions from the service required.** Which interruptions, delays, handoffs or losses can occur separately, together or in succession before recovery? Check what share a common support. Include a combination when the promise covers it, even if testing each loss alone gives the same successful outcome. For a question confined to one incident, retain its actual conditions. For a service guarantee, use the agreed range and recovery deadline.

   If the receiving claim identifies a distinct test or later-performance Work occurrence, admit it through A.13 and A.15.1; an ordinary observation can remain within the current Work grain. A proposed condition stays in the plan or probe claim.
6. **Establish recovery for the decision at hand.** Apply the relevant domain rule to the configuration. A dependency common to the allowed cases, a justified bound or adequate records can settle an assessment. One admissible loss that prevents the required service defeats a guarantee. Use a trial when its outcome would resolve a material uncertainty, or perform it when the order calls for that trial. Its setup, protected conditions, thresholds and observations come from the applicable domain Method.

   When the account claims a distinct dated probe Work, establish each actual performer under A.13, including the assignment that held under A.2.1, admit that Work independently under `A.15.1`, and ground its enactment of the Method. Use F.6 when the question requires attributing the contribution to that same assignment. A missing or failed attribution alone leaves independently admitted probe Work intact. If the finding also questions a premise of that admission, recheck that premise and its dependent claims.

   When the probe remains prospective, keep it as a condition in the WorkPlan or probe claim.

   In a trial, observe whether the service resumes correctly within the required time, how the fallback works and where the protected conditions require a stop. Use the observed result beyond that trial only where the relevant mechanism and conditions carry over. This pattern supplies no universal cue, timeout, checkpoint algorithm, intervention, or safety threshold.
7. **Return the conclusion to the receiving decision.** A design identifies a proposed arrangement, the covered service and disruptions, what makes recovery possible and its limits. Plans for particular performances can apply that design. An assessment identifies the Work occurrence or WorkPlan examined, the relations the grounds establish, the window for that conclusion and what remains unresolved. State the continuation, repair or stop that follows for this use.

   Return System recognition to `A.1` and comparison with an established prior whole to `B.2`; Structure to `A.22`; architecture to `C.30`; capability to `A.2.2`; actual Work and resumption identity to `A.15.1`; plan content and plan change to `A.15.2`; representations to their governing patterns; first evidence-use classification to `A.2.4` and a needed replayable source-to-use account to `A.10`; a receiving choice to `C.11`; and next-action selection during current Work to `A.15.7`.

##### A.15.8:4.2.1 - Recover the past and remember what to do in time

**What do I remember? Will I remember to act?** Ask either question on its own. To answer both, trace the dependence in each direction. *What did I learn or decide then? Where could I encounter a reason to use it? From there, could I recover what applies to this case in time to act?*

**Who remembers what, and on which occasion?** For either memory task, identify the system (`U.System`) whose capability you want to assess, what it had access to earlier and what help it can use now (A.2.2). For a team, ask how another participant can recover and use what one participant learned. To assess an individual, check which of those contributions the individual supplies. A text can preserve a statement. A service can retrieve it or issue a reminder. The agent may still have to recognize its bearing on the work.

| What are you trying to identify? | How to tell what belongs together |
| --- | --- |
| An earlier episode and what the agent took from it | Identify the occurrence by what happened, to whom and on which occasion. For performed Work use A.15.1. Establish what the agent observed, learned from others or concluded at the time. Two accounts may refer to one episode. Identical statements can concern different episodes. |
| What the agent can recover now | Compare what the agent reports now with what the agent had learned earlier. Distinguish a statement, the copy available here and the occasion on which someone consulted it (C.2.1, C.2.6). A faithful memory of a mistaken belief can answer “What did we think then?” A fresh calculation can give the right answer today while leaving that question open. |
| An intention still in force | Trace who took on which future action, for which cases, through any revisions, completion or cancellation. Establish what counted as taking it on. A proposal, a decision to act and a record of that decision can have different histories ([A.15.2](https://fpf.tools/A.15.2:4)). |
| One occasion to act | Identify it by what was to happen, when or for which case. Distinguish the occurrence, a sign available to the agent, the agent’s noticing it, recalling the intention and acting. Several notices can report one occurrence. One occurrence can matter to several intentions. |

**Which time matters?** Separate the time of the event under discussion from when someone learned about it, formed an intention, recalled it or could act. The time a report describes can be in the future even when the question is what you remember of an earlier prediction. Conversely, an intention to check a past event can fall due today. [C.39:4.3.5](https://fpf.tools/C.39:4.3.5) shows how to signal a change in what you are following. To work out when the occasion becomes recognizable and how late a response can still help, [work back from the effect and forward from the evidence](https://fpf.tools/C.27.RTA:4.4).

**What makes this a memory question?** Identify what the agent encountered or took on earlier and how that past makes a difference now. Compare cases with the same present information but different histories. Should the agent recall a different fact or act on a different intention? Then hold the history fixed and change what the agent can notice in time. The first comparison tests dependence on the past, the second tests access to a cue. With no reason to distinguish those histories for the job at hand, it may suffice to establish the present fact or perform the work directly.

**Retrospective memory.** You may need to recall something learned or experienced without ever having intended to use it again. Decide what matters now. Do you need the content, its source, what happened on a particular occasion, or what someone knew at the time? Recovering the right words can leave their speaker or occasion in doubt.

*If you need a reliable answer*, consider what else might have happened. What trace would distinguish the accounts? Look where the difference would have been recorded or noticed. Check who had access to the event, how the trace came about, what it covers and what might have changed since. A later reconstruction can supply an answer for today's work. To attribute that answer to an earlier decision, look for grounds from that decision (C.2.6). Keep the conclusion the surviving material supports. When a missing fact could change what you do, seek it or choose a way that works across the remaining possibilities.

*If you need to know what a person remembers*, invite them to recall the relevant material in their own words before supplying an answer. If you are checking your own recollection, write it down before consulting the source. If needed, offer a cue to the occasion without giving the answer. Distinguish this from recognizing an answer among alternatives. Compare content and source separately with independent grounds. A cue can help someone recall the words yet leave them unsure who said them. When an attempt or the offered alternatives could teach the answer, compare kinds of help on fresh, comparable material.

*To make future recall easier*, ask where someone facing the later question would start. Give them a way from there to the content and its source. Include what would distinguish it from a similar episode. Try finding and interpreting it from that starting point. For connections to a question you have yet to formulate, see B.5.WN:4.3–4.5.

**Prospective memory.** You formed an intention to do something later. What will give you occasion to act? While doing something else, will you notice in time? Once you notice, can you recover the right intention? You can miss the occasion for an intention you recall perfectly when asked. You can also remember that something is due and act on the wrong instruction.

1. Identify whose intention it was, what they meant to do, for which case and on which occasion. What would fulfil it? You might intend to act once, to secure an outcome even if it takes several attempts, or to act on each new occasion. Work back from the last useful opportunity to a sign the performer can encounter in time. An event, the end of another activity or a time can serve. Will the ongoing work expose that sign? If the performer has to look elsewhere, choose who will check which source and how often, allowing time to respond. If the source can change and change back between checks, arrange to capture the event or signal it as it occurs.
2. Make the intended action and its scope recoverable from that occasion. If a single occurrence can matter to several decisions, trace each use (C.39.QR:4.6). Check which intention is still current and whether this is a new occasion, a repeated message or a case already dealt with. If the occasion is a change in your own reasoning, identify the first inference that depends on the new position. A heading can identify the position for a reader. When drafting without a heading, detect the change in the reasoning itself. Ask which premise you are about to use and where it first holds.
3. Check what has already been done for this case against what would fulfil the intention. If a second attempt could do harm, find out whether someone has already acted. Act or revise the plan as needed. Check the result against the intention. Close the reminder for a completed or cancelled case. For recurring work, keep the means to recognize the next case.

**Was the intention adequate when formed?** Ask what would have happened if it had been fulfilled on time and exactly as intended. Compare that outcome with the original purpose, including the cases it had to cover. If the intended action already left part of the work out, [reconsider the choice of work](https://fpf.tools/C.39.QR:4.6) before improving the reminder. Where there is no evidence of a prior intention, a missed action alone cannot tell you whether anyone forgot.

**Which contribution needs help?** Observe ordinary work before asking about the intention. Include a plausible occasion for leaving things alone. Then, on comparable material, draw attention to the occasion without supplying the action, ask directly for the earlier decision, or make the original source accessible. Choose the comparison that would change the remedy.

| What goes wrong | What to try |
| --- | --- |
| The performer recalls the intention on request but misses the occasion | Could the performer detect the event in time? If access was missing, arrange it. If the sign was available, try drawing attention to it where the choice is made. Check both missed occasions and responses to lookalikes. |
| The occasion is noticed but the wrong decision comes to mind | Keep the occasion fixed and vary the prior decision. Give access to the source that distinguishes the cases. Check which version the performer actually uses. |
| The performer recalls the right intention too early to act, then misses the opportunity | What can be prepared now? What will bring the remaining action back when it becomes possible? Keep the intended action and deadline fixed. Compare an early reminder alone with a reminder at the opening of the opportunity. If preparation needs the early reminder, keep it and vary the later one. |
| The performer recalls the right decision and still misses the result | Check time, authority, available means and performance of the action. If notice came too late, find an earlier sign. |
| The action repeats after completion | Compare a duplicate notice with a genuinely new occasion. Check how the performer learns which case has closed. |

**Would different help improve the work?** When someone repeatedly sees the answer and misses what to do with it, try bringing back the original question and the evidence for the unfinished decision alongside the answer. Compare that help with access to the same amount of recent material selected by date. Keep the time available and the work in progress comparable. Observe action before prompting. For example, if you undertook to send a notice, a record of dispatch can settle whether you have finished. If you undertook to secure delivery, find out whether the notice arrived.

**What did the reminder change?** Distinguish a signal to check for news, a repeat of the plan and help in finding evidence for an open decision. Repeating a shortened plan supplies none of the omitted instructions. A participant may still notice the omission. To assess the effect of repetition, compare seeing that same plan once with seeing it again, keeping access to the original request the same. To assess the effect of content, change what the reminder says at the same opportunity. Use comparable independent cases when earlier exposure could teach the answer.

To assess the help, start from the decisions in force and the events that occurred. Identify all the occasions that called for action. Include events without notifications. Which occasions were missed or noticed too late? What happened unnecessarily, including after cancellation? Which decisions improved, and at what cost to the ongoing work? A more frequent check can find more events and also provoke more needless actions.

Compare work mentioned in the reminder with work left unmentioned. Check each against its own results without that help. Did more get done overall while a particular part was missed more often? How often did all the parts that had to work together succeed on the same occasion? For a repeated signal, distinguish noticing it from remembering whether you have already acted. If independent performance matters later, check again on comparable work after withdrawing the aid.

If helping with one intention leaves other work unattended, [work out what should guide the next observation](https://fpf.tools/C.44:4.2). Who can recognize the occasion before the performer turns away from the other work?

**What did the support do?** For an AI agent, check what survived in the session, what an external service supplied, what the agent retrieved and what it used. If an instruction was assigned, you can test compliance even when you lack grounds to say the agent adopted an intention. A scheduled service may do the job itself. To assess the combined arrangement, keep its normal aids. To distinguish unaided recall, assisted retrieval and working out the answer afresh, vary the help on comparable work or obtain independent evidence of how the agent answered. If these routes remain indistinguishable, report what the agent achieved with the available help.

**Was there a prior intention?** Use A.15.11 for noticing a chance to use a known method. Use B.5.PI for finding a question in ordinary work. Either can happen without a previous intention.

**Example of choosing help for two memory questions.** An editor wants to know which journals printed a disputed version of a figure. No one anticipated this question. Only journals A, B and C published the figure. To check the editor's own recollection, ask which printed that version before showing the issues. To settle the publication history, compare the printed figures with the disputed version. A and C printed it. B printed a different version.

The editor now intends to send a correction **once** to each affected journal when the data owner confirms the error. A request for clarification leaves the matter open. The confirmation arrives in time and appears among the replies the editor is reading. Work on a new issue continues. The editor takes no action but, when asked, recalls the intention and names A and C. Try placing the pending question beside replies from the data owner, with access to the verified list. On a comparable case, check whether the editor now notices the confirmation and acts in time.

After confirmation, suppose the complete dispatch log for this correction shows a message sent to A alone. Send to C. Once both messages have gone out, close the reminder. A duplicate confirmation calls for no further dispatch. If the intention had been to secure receipt, the editor would still need to check delivery.

The historical source settles whom to contact. The cue can bring the intention to mind when action is possible. What would fulfil that intention determines when to stop.

#### A.15.8:4.3 - Return the first result in plain language

The following prompts can help state the account; omit those the receiving decision does not need:

> **Focus:** service and range to design for … / actual `U.Work` occurrence … / present `U.WorkPlan` … and its declaration-local intended-performance designator …
>
> **Required result and receiving decision:** …
>
> **Performers and supports:** contributions and proposed sources for the design … / actual performers and supports of the Work … / intended performers and supports in the plan …
>
> **State needed to continue and where it is recovered:** …
>
> **Required conditions and grounds for recovery, including trial observations where applicable:** …
>
> **Relation result or blocker, and warranted next action or stop:** …

For a small reversible use, this ordinary prose is enough. Its conclusion is limited to the named configuration, condition, window and available evidence.

#### A.15.8:4.4 - Persist only the account another use needs

When a current or later use needs an identified account, reuse a sufficient episteme or identify one under C.2.1. Arrange durable access when later reliance requires it.

- An actual-branch account selects the `U.Work` occurrence as its one truthful EntityOfConcern.
- For an account assessing a particular plan, select the present `U.WorkPlan`. Its ClaimGraph can designate the intended performance. For a separately identified reusable design account use C.2.1 to identify what its claims concern under the chosen reference scheme. A proposal can be grounded before it has been enacted.
- The ClaimGraph may also designate independently governed actual or intended performers, supports, state bearers, relation claims, and the governor's result. It may record the ordinary A.6.RCD blocker `factually unsupported`, `missing-information`, or `missing-governor` only under that pattern's three-way split; these phrases are not new kinds or relation values. Probe observations, uncertainty, and the warranted next action or stop remain separate claim content.
- The effective reference scheme always supplies the designation and interpretation rules needed by those claims and adds only the measurement, comparison, or evaluation rules used. Any actual measurement, comparison, or evaluation occurrence remains under the pattern governing it.
- If one focus cannot truthfully carry the combined claims, keep claims local or use several epistemes. Do not invent a plural focus.

The account describes the configuration or WorkPlan; it is distinct from its focus and carrier. Its claims may support a named target claim under A.2.4. Use A.10 when the source-to-use account must remain replayable; establish each described relation or actual performance under its own rule and facts.

#### A.15.8:4.5 - Separate recognition from assurance

- **Recognition:** one actual or credible failure under interruption, transfer, support loss, or stale intermediate state is enough to open `A.15.8`. One ordinary sentence can name the affected relation and its consequence.
- **Assurance:** safety-, release-, compliance-, irreversible-, or high-impact use adds the applicable direct test, evidence, assurance, authority, and stop rules. A successful probe does not establish universal readiness or waive those rules.

