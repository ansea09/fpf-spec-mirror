---
chunk_kind: "child"
pattern_id: "A.15.8"
pattern_title: "Work-Performance Configuration and Recovery Testing"
section_id: "A.15.8:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.8/A.15.8__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.15.8 — Work-Performance Configuration and Recovery Testing"
  - "A.15.8:4 — Solution"
line_start: 37640
line_end: 37787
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

*What must still be possible? → What could be lost? → Who can recover what matters in time? → What would show that the service actually continued?*

For a question about remembering, use §4.2.1 directly. For the broader assessment, identify what service the recipient needs and which disruptions the arrangement has to withstand. To construct an arrangement, choose performers, supports and a way to recover or maintain the state. To assess a particular arrangement, take those facts from the actual Work or proposed WorkPlan. Follow the relevant dependencies through the disruption to the service the recipient obtains.

#### A.15.8:4.1 - Keep the focus and participating objects explicit

For a recurring service, the design describes proposed arrangements and the conditions under which they would work. The practitioner can compare them before choosing or scheduling a particular performance. For an assessment of actual Work the focus is one admitted `U.Work` occurrence. For an assessment of a particular plan it is the present `U.WorkPlan`, whose declaration-local content identifies the proposed performance.

Supporting Systems and values may be inside or outside a selected containing-System boundary. Their contribution, dependency, access, update, control, or other relations must be declared and supported when the result relies on them.

An arrangement remains ordinary prose unless another use needs a `U.Structure` admitted under `A.22`. An architecture claim enters only through `C.30`. A configuration account can designate several independently governed Systems and values without making them one whole or using a plural EntityOfConcern.

#### A.15.8:4.2 - Follow the seven-step configuration-and-recovery sequence

1. **Identify the required service, the decision and its scope.** For a design, follow the work that relies on the service. Consider delays or interruptions separately and together. Find how far the recipient could proceed, allowing for alternatives they could use in time. From this derive what should continue or resume, for whom, in what circumstances and by when. Include any commitments the provider must honour. For an actual occurrence use `A.15.1`. For a particular plan identify the present `U.WorkPlan` under `A.15.2` and the intended performance it describes. Use `A.15.5` when entry readiness is at issue.
2. **Choose or recover the performing arrangement.** Work back from the service you have identified in step 1. Who could supply each contribution, when, with what access, discretion and authority? Check existing appointments and any terms specifying who must do the work in person. Compare eligible arrangements on the service, coordination effort and continuity required. Can the performer keep using local support? Can a replacement obtain the state, access and permission in time?

   Trace each required result back to whoever can obtain it. Check whether anyone has undertaken to supply the whole. Who can do each part, resolve disagreements and return the answer by the deadline? Establish performance and responsibility separately (§6.5).

   For actual Work, establish performers, supports and any required assignment or attribution. For a plan, look for intended performers in its declaration. People, machines, deployed services, organizational units and outside providers can contribute without forming one whole.
3. **Recover contributions and dependencies.** For *attention*, start with a change that would call for a different response. Who must [work out what to watch for](https://fpf.tools/C.44:4.2.1), who can notice it in time and who can redirect the work? If a service supplies the warning, trace that choice back to whoever selected the signs. Could the performer still notice a change outside that selection? Check which part of [managing attention](https://fpf.tools/C.44.AR:4.1) the job leaves to them. For *memory*, *computation* and *checking* too, identify the operation. Trace what each participant senses, selects, monitors, records, calculates, compares or passes on. Who can use or update the result, and when? For actual Work, retain the relations that can affect the course, result or recovery of that occurrence. For an attribution, keep what can change who performed which part and under which assignment even if the outcome stays the same. For a WorkPlan, keep relations that can change the plan, the proposed arrangement or the intended performance it describes. Even with the proposal fixed, trace what its intended performers would depend on to continue or recover. Keep dependencies that can change whether the plan would work under the disruptions in scope.

   For every attempted relation claim, name the participants and receiving use. When a current predicate definition, applicability condition, occurrence rule, or other governor can state or test it, apply that governor and preserve its result: use `factually unsupported` only when the available case basis is sufficient and the positive test fails, `missing-information` when a needed fact is unavailable, and an inapplicable or negative result only under the governor's own rule.

   Return `missing-governor` only when no current rule can state or test the attempted claim for those participants and that use. Name capability and authority only when their claims are current.
4. **What will the next performer need after an interruption, delay or handoff?** Start with what the successor needs to do or report under the proposed arrangement and any commitments. Include any choice this calls for. Take one fact that could affect the response or its justification. Trace it to what happened earlier. Try changing that history, including any related events that must change with it, while keeping the surviving record fixed. Compare the histories on the same subsequent inputs wherever those inputs are possible in both. Where could the successor first need a different response or different grounds for it? Keep enough to tell those histories apart by then, allowing for what the successor will know independently. Try a second change even if every first response agrees (A.3.3.PI:5.3 and §6.6). Ask where each needed value resides, who can update and use it, and how they establish that it is current and consistent. Distinguish the state of the world, a claim about it, its carrier and a cue to act.

   **If you need the minimum**, suppose a finite model prescribes one timely response, possibly silence, and one update for each state and input. Every input sequence is possible from every state. The successor knows the rule and how many inputs the promise covers, can execute it in time and has no other access to the past. Start with all states together for zero steps. For each extra step, group states that for every input give the same response and reach the same previous group. Stop at the required horizon or when the groups stop changing. Count the groups possible at handoff. One value per group suffices if whoever prepares the record can identify and convey the group in time. Respond and update to the group for one fewer step. Count storage for later steps separately. Two different groups need different values because some common sequence forces a different response.

   **What if some inputs are impossible after some histories?** For a finite horizon and finite inputs, keep the same assumptions about a prescribed response and sufficient time and storage for subsequent steps. Suppose there is at least one possible start and the sender knows the starting state and can reliably signal its group. Make the allowed input sequences for each possible start and the response rule available to the successor, or derive the instructions below in advance and supply them in time. Mark two possible starts as needing different values whenever a sequence of inputs possible from both requires a different response at some step. Try grouping the starts so that no group contains a marked pair. On each input discard the possibilities that exclude it. All remaining possibilities prescribe the same answer on the prefix heard so far, since a disagreement would have marked a pair. Give that answer and update each remaining state. Thus every such grouping works. With free choice of codes, try all assignments with one value, then two, and so on until one works. Merely agreeing wherever comparison is possible need not be transitive. A third start may rule out the very input that distinguishes the first two. With several acceptable actions, seek a common feasible choice and continuations for the whole group (C.32.LCA:4.4.2). Preserving one rule can require more distinctions than meeting the service promise.

   **When does the set of outstanding conditions matter?** Suppose the service must respond once, at the arrival of the last required confirmation, and otherwise stay silent. Each notice confirms one named condition irrevocably. At handoff the previous notices have been processed and any response already due has been made. The successor has only the handoff value, the rule, the remaining horizon and the notices that arrive. What can be merged depends on the possible future sequences (§6.6).

   With n required confirmations, every starting subset possible and up to r further notices allowed in any order, including repeats even after completion, the minimum is `1 + Σ C(n,j)`, summing the number of j-element subsets for j from 1 to min(n,r). Count one group for cases already completed or needing more than r confirmations. Give each other pending set its own value. Cross off each newly confirmed item and respond on crossing off the last. Any two different nonempty pending sets of size at most r can be separated by completing one while leaving the other unfinished. Choose a condition that just one set still needs. Deliver exactly the confirmations in the other set. The same sequence separates that set from the silent group.

   Even when `r ≥ n`, there is no need to construct a table of `2ⁿ` values. With space for one flag per confirmation, clear the corresponding pending flag on each arrival. A count updated only when a flag changes lets you recognize the last one. If the service can be extended, keep the pending set or ensure timely access to the register before merging cases that are silent only over the original horizon. When delivery of the response itself is uncertain, check its fate before repeating it (§6.2).

   If a confirmation can arrive only once over the entire case, count down instead. Still allow every starting subset and cover up to r further notices in any order from the remaining confirmations. For n and r positive, `min(n,r+1)` values suffice. Give counts above r one value and stay silent from that value for the rest of this horizon. For an exact positive count, subtract one per notice and respond on reaching zero. A completed case can share any value because no more notices can come and no status report is due. To see why fewer fail, take nested pending sets of sizes 1 through min(n,r+1). Completing the smaller of any two still leaves the larger pending. Check who prevents duplicates and at what cost. If the deadline runs from the event itself, allow for delivery time and possible loss. Timely access to a current register of confirmations and requests can replace the handoff record (§6.6).
5. **Work out which disruptions to cover.** Which interruptions, delays, handoffs or losses can occur separately, together or in succession before recovery? Find what relies on the same support and what its loss could interrupt at once. Include every combination the proposed or agreed service is to withstand, even if tests of each loss alone all succeed. For one incident, establish what actually failed and what was still available. For a guarantee, use the range and recovery deadline it specifies.

   An observation can belong to the current Work. For a distinct test or later performance use step 6. When a disruption is only envisaged, say what the plan assumes or which disruption the test would simulate.
6. **Establish recovery for the decision at hand.** Apply the relevant domain rule to the configuration. A dependency common to the allowed cases, a justified bound or adequate records can settle an assessment. One admissible loss that prevents the required service defeats a guarantee. Use a trial when its outcome would resolve a material uncertainty, or perform it when the order calls for that trial. Its setup, protected conditions, thresholds and observations come from the applicable domain Method.

   For a distinct dated test or later performance, establish each actual performer and the assignment that held (A.13, A.2.1). Admit the Work independently (A.15.1) and establish how it enacted the Method. To attribute the contribution to that same assignment, use F.6. If attribution fails, revisit admission and its consequences only if a premise of admission is also in question.

   For a recovery trial or a report on actual recovery, use observations to establish whether service resumes correctly in time, how the fallback works and where to stop. Extend the result only where its mechanism and conditions carry over. Choose cues, timeouts, checkpoints, interventions and safety thresholds for the domain.
7. **Return the conclusion to the receiving decision.** A design identifies a proposed arrangement, the covered service and disruptions, what makes recovery possible and its limits. Plans for particular performances can apply that design. An assessment identifies the Work occurrence or WorkPlan examined, the relations the grounds establish, the window for that conclusion and what remains unresolved. State the continuation, repair or stop that follows for this use.

   Return System recognition to `A.1` and comparison with an established prior whole to `B.2`; Structure to `A.22`; architecture to `C.30`; capability to `A.2.2`; actual Work and resumption identity to `A.15.1`; plan content and plan change to `A.15.2`; representations to their governing patterns; first evidence-use classification to `A.2.4` and a needed replayable source-to-use account to `A.10`; a receiving choice to `C.11`; and next-action selection during current Work to `A.15.7`.

##### A.15.8:4.2.1 - Recover the past and remember what to do in time

**What do I remember? Will I remember to act?** Ask either question on its own. To answer both, trace the dependence in each direction. *What did I learn or decide then? Where could I encounter a reason to use it? From there, could I recover what applies to this case in time to act?* See §§6.1 and 6.4.

**Who remembers what, and on which occasion?** For either memory task, identify the system (`U.System`) whose capability you want to assess, what it had access to earlier and what help it can use now (A.2.2). For a team, ask how another participant can recover and use what one participant learned. To assess an individual, check which of those contributions the individual supplies. A text can preserve a statement. A service can retrieve it or issue a reminder. The agent may still have to recognize its bearing on the work.

| What are you trying to identify? | How to tell what belongs together |
| --- | --- |
| An earlier episode and what the agent took from it | Identify the occurrence by what happened, to whom and on which occasion. For performed Work use A.15.1. Establish what the agent observed, learned from others or concluded at the time. Two accounts may refer to one episode. Identical statements can concern different episodes. |
| What the agent can recover now | Compare what the agent reports now with what the agent had learned earlier. Distinguish a statement, the copy available here and the occasion on which someone consulted it (C.2.1, C.2.6). A faithful memory of a mistaken belief can answer “What did we think then?” A fresh calculation can give the right answer today while leaving that question open. |
| An intention still in force | Trace who took on which future action, for which cases, through any revisions, completion or cancellation. Establish what counted as taking it on. A proposal, a decision to act and a record of that decision can have different histories ([A.15.2](https://fpf.tools/A.15.2:4)). |
| One occasion to act | Identify it by what was to happen, when or for which case. Distinguish the occurrence, a sign available to the agent, the agent’s noticing it, recalling the intention and acting. Several notices can report one occurrence. One occurrence can matter to several intentions. |

**Which time matters?** Separate the time of the event under discussion from when someone learned about it, formed an intention, recalled it or could act. The time a report describes can be in the future even when the question is what you remember of an earlier prediction. Conversely, an intention to check a past event can fall due today. [C.39:4.3.5](https://fpf.tools/C.39:4.3.5) shows how to signal a change in what you are following. To work out when the occasion becomes recognizable and how late a response can still help, [work back from the effect and forward from the evidence](https://fpf.tools/C.27.RTA:4.4).

**What makes this a memory question?** Identify what the agent encountered or took on earlier and how that past makes a difference now. Compare cases with the same present information but different histories. Should the agent recall a different fact or act on a different intention? Then hold the history fixed and change what the agent can notice in time. The first comparison tells you whether the work requires distinguishing those histories. The second lets you test the effect of access to a cue. What the agent actually remembered is a further question (§§6.1, 6.4). With no reason to distinguish those histories for the job at hand, it may suffice to establish the present fact or perform the work directly.

**Retrospective memory.** You may need to recall something learned or experienced without ever having intended to use it again. Decide what matters now. Do you need the content, its source, what happened on a particular occasion, or what someone knew at the time? Recovering the right words can leave their speaker or occasion in doubt.

*If you need a reliable answer*, consider what else might have happened. What trace would distinguish the accounts? Look where the difference would have been recorded or noticed. Check who had access to the event, how the trace came about, what it covers and what might have changed since. A later reconstruction can supply an answer for today's work. To attribute that answer to an earlier decision, look for grounds from that decision (C.2.6). Keep the conclusion the surviving material supports. When a missing fact could change what you do, seek it or choose a way that works across the remaining possibilities.

*If you need to know what a person remembered on an earlier occasion*, look for what they recalled then and what else could have supplied it. If you also need to know what they can recall now without help, let them give their own account before they see or hear anything that could prompt the answer. For a fresh comparison, invite them to recall the material in their own words before supplying an answer. If you are checking your own recollection, write it down before consulting the source or any earlier account, including your own. If needed, offer a cue to the occasion without giving the answer. Distinguish this from recognizing an answer among alternatives. Compare content and source separately with independent grounds. A cue can help someone recall the words yet leave them unsure who said them. When an attempt or the offered alternatives could teach the answer, compare kinds of help on fresh, comparable material.

*To make future recall easier*, start with what the agent will have when the question arises. Trace a route to the content and its source. At each step identify a clue they already have and a lookup or inference they know how to make. Can those clues distinguish the episode from a similar one? For connections to a question you have yet to formulate, see B.5.WN:4.3–4.5. If the later decision has yet to be chosen, which questions must you still be able to answer with what will survive ([A.15.11 §4.1](https://fpf.tools/A.15.11:4.1))?

**Prospective memory.** You formed an intention to do something later. What will give you occasion to act? While doing something else, will you notice in time? Once you notice, can you recover the right intention? You can miss the occasion for an intention you recall perfectly when asked. You can also remember that something is due and act on the wrong instruction.

1. Identify whose intention it was, what they meant to do, for which case and on which occasion. What would fulfil it? You might intend to act once, to secure an outcome even if it takes several attempts, or to act on each new occasion. Work back from when the action must take effect. [Would meeting the deadline exactly suffice](https://fpf.tools/C.45:4.2)? Find a sign the performer can encounter with time to recognise the occasion, recall the intention and act. An event, the end of another activity or a time can serve. Will the ongoing work expose that sign? If the performer has to look elsewhere, choose who will check which source and how often, allowing time to respond. If the source can change and change back between checks, arrange to capture the event or signal it as it occurs.
2. Make the intended action and its scope recoverable from that occasion. If a single occurrence can matter to several decisions, trace each use (C.39.QR:4.6). Check which intention is still current and whether this is a new occasion, a repeated message or a case already dealt with. If the occasion is a change in your own reasoning, identify the first inference that depends on the new position. A visible sign can mark that change. When there is none, look for it in the reasoning itself (§6.1). Ask which premise you are about to use and where it first holds. If the performer might forget an earlier signal, [compare the cases that could still need a response](https://fpf.tools/C.27.RTA:4.4). Can the performer recognise which cases are closed? A reminder of an old decision can be accurate and still prompt a second action.
3. Check what has already been done for this case against what would fulfil the intention. If a second attempt could do harm, check whether another attempt is complete or could still take effect. [Recover the outstanding action](https://fpf.tools/A.15.10:4.3) and [work back from when a fallback must take effect](https://fpf.tools/A.15.10:4.2). Act or revise the plan as needed. Check the result against the intention. Close the reminder for a completed or cancelled case. For recurring work, keep the means to recognize the next case.

**Was the intention adequate when formed?** Ask what would have happened if it had been fulfilled on time and exactly as intended. Compare that outcome with the original purpose, including the cases it had to cover. If the intended action already left part of the work out, [reconsider the choice of work](https://fpf.tools/C.39.QR:4.6) before improving the reminder. Where there is no evidence of a prior intention, a missed action alone cannot tell you whether anyone forgot.

**Which contribution needs help?** First use evidence from ordinary work before anyone asked about the intention. If an unresolved difference could change the help you offer, observe the relevant step before asking. What shows when the performer recognised the occasion, what they then recalled and whether they could act in time? Seeing a sign need not mean recognising its significance. A later answer alone leaves both the time of recognition and the time of recall open. Asking people to mark each occasion can itself change what they notice. Even if the cause stays open, choose a comparison that could change the remedy. Give any help due now. To test recognition, use comparable work where omitting the extra prompt is safe and permitted. Keep the usual tools. Include a plausible occasion for leaving things alone. Try drawing attention to the occasion without naming the action, asking directly for the earlier decision or giving access to its source. Check [what the cue itself reveals](https://fpf.tools/A.15.11:4.3). One change can help with several difficulties.

| What the evidence establishes | What to try |
| --- | --- |
| The performer recalls the intention on request but misses the occasion | Could the performer detect the event in time? If access was missing, arrange it. If the sign was available, try drawing attention to it where the choice is made. Check both missed occasions and responses to lookalikes. |
| The occasion is noticed but the wrong decision comes to mind | Keep the occasion fixed and vary the prior decision. Give access to the source that distinguishes the cases. Check which version the performer actually uses. |
| The performer recalls the right intention too early to act, then misses the opportunity | What can be prepared now? What will bring the remaining action back to mind? When does the cue disappear? How long from then until action is possible? Compare an early reminder alone with a reminder at the opening of the opportunity, keeping the intended action and deadline fixed. If preparation needs the early reminder, keep it and vary the later one. |
| The performer recalls the right decision and still misses the result | Check time, authority, available means and performance of the action. If notice came too late, find an earlier sign. |
| The action repeats after completion | Compare a duplicate notice with a genuinely new occasion. Check how the performer learns which case has closed. |

**Would different help improve the work?** When someone repeatedly sees the answer and misses what to do with it, try bringing back the original question and the evidence for the unfinished decision alongside the answer. Compare that help with access to the same amount of recent material selected by date. Keep the time available and the work in progress comparable. Observe action before prompting. Check what would establish completion. A record of action can settle that the performer acted. To establish the intended effect, follow the action through to its consequence (§6.4).

**What did the reminder change?** Keep any assistance owed. When comparing arrangements, use work on which each is safe and authorised. What help did the performer expect when preparing? If an expected alert fails to arrive, observe how they cope. To find out how they would work without alerts, let them prepare on that basis. Distinguish a signal to check for news, a repeat of the plan and help in finding evidence for an open decision. Repeating a shortened plan supplies none of the omitted instructions. A participant may still notice the omission. To assess the effect of repetition, compare seeing that same plan once with seeing it again, keeping access to the original request the same. To assess the effect of content, change what the reminder says at the same opportunity. Use comparable independent cases when earlier exposure could teach the answer.

To assess the help, start from the decisions in force and the events that occurred. Identify all the occasions that called for action. Look for an account of the events independent of the notifications, such as the decisions recorded by the sender before alerts were generated. Match the notices to those events. Include events without notifications. If some could still escape detection, limit the conclusion about missed occasions. For each occasion establish when a response could still work, allowing time to carry it out. What shows whether the performer noticed in time (§4.2.1)? Keep the time of recognition open if you know only when they acted. What happened unnecessarily, including after cancellation? Which decisions improved, and at what cost to the ongoing work? A more frequent check can find more events and also provoke more needless actions.

Compare work mentioned in the reminder with work left unmentioned. For each, look for comparable occasions without that help. Did more get done overall while a particular part was missed more often? How often did all the parts that had to work together succeed on the same occasion? For a repeated signal, distinguish noticing it from remembering whether you have already acted. To find out what the performer can now do without the aid, try comparable work where going without the aid is safe and permitted. To find out how using the aid affected learning, [compare earlier practice with and without it](https://fpf.tools/E.23.CDI:4.2.2) using the same later test, with the same support for both groups.

If helping with one intention leaves other work unattended, [work out what should guide the next observation](https://fpf.tools/C.44:4.2). Who can recognize the occasion before the performer turns away from the other work?

**Who supplied the action that counted?** Start also from credited actions. Trace each back through any retry, correction or substitution. Who noticed the occasion, proposed the response and actually used it? A scheduled service can complete the job even when the assigned performer gave no usable answer. If it changed what happened next, follow those consequences too.

For an AI agent, distinguish what survived in the session, what a service supplied, what the agent retrieved and what it used. You can assess compliance with an instruction without evidence that the agent adopted an intention. Keep normal aids to assess combined performance. To distinguish unaided recall, assisted retrieval and a fresh solution, vary support on comparable work or use independent evidence. If the routes remain indistinguishable, report performance with the available help.

**Was there a prior intention?** For a known method, ask [what makes it relevant](https://fpf.tools/A.15.11:4.2), [what might bring it to mind](https://fpf.tools/A.15.11:4.3) and [whether the performer notices and uses it](https://fpf.tools/A.15.11:4.5). Use B.5.PI for finding a question in ordinary work. Either can happen without a previous intention. A cue that helps someone carry out an intention can also suggest a new one.

**Could the same result conceal a difference in what someone remembered?** Compare the evidence available before the occasion with what the performer obtained then. Recover when they first had the answer or formed the intention. Could a fresh inference, a new instruction or another participant’s action explain the result? If so, look for an earlier trace that would distinguish those routes. Keep a finding about the result even if its origin stays open (§§6.1, 6.4).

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

