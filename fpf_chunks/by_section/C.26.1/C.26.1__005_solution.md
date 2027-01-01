---
chunk_kind: "child"
pattern_id: "C.26.1"
pattern_title: "Probe-Coupled Boundary Interaction"
section_id: "C.26.1:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.26.1/C.26.1__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.26.1 — Probe-Coupled Boundary Interaction"
  - "C.26.1:4 — Solution"
line_start: 75281
line_end: 75452
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15"
  - "A.6"
  - "A.6.B"
  - "A.6.P"
  - "B.3"
  - "C.16"
  - "C.16.MR"
  - "C.25"
  - "C.26"
  - "C.26.2"
  - "C.26.3"
  - "F.9"
keywords:
  - "API read"
  - "bridge result"
  - "dashboard as instrument"
  - "evidence window"
  - "export loss"
  - "passive read"
  - "probe-coupled boundary"
  - "survey"
  - "workshop as state-changing interaction"
---

### C.26.1:4 - Solution

Examine how the interaction produced the output and whether its effects matter to the state claim being used. A supported passive reading can finish the inquiry. A supported probe effect calls for a qualified reading; insufficient information leaves that interpretation unresolved.

A probe-coupled interaction may be useful and intentionally state-shaping. Its output may still report a pre-probe quantity accurately. The relevant question is which quantity was read, at what point in the interaction, and how the result is used.

*Identify the subject and the time the claim concerns. Reconstruct the interaction from its first possible effect through sampling to delivery. Keep the histories that could produce the observed record. Use what holds across them and seek a distinguishing trace for any further conclusion (§4.4).*

Start from the ordinary boundary, bridge, work, measurement or viability account. Identify the boundary or interface and any direct relation crossed or queried under its own pattern. Use §4.6 for the observable, procedure, instrument, channel, output and evidence carrier.

Where the interpretation depends on it, distinguish a change to the system or its work from a change in interpretation, carrier, emitted result, formal model or update law. Recover the pre-probe hypothesis, state at sampling and subsequent effects (§4.4). Look for changes in traces, labels, timing, priorities, decisions or exported meanings that would distinguish the live accounts. Include memory, hysteresis or frame dependence where they affect the reading. State what remains inferred, approximate or disputed.

This can be a short explanation. For a further use add the support it needs (§4.9). Consider a less disruptive probe or a more faithful transfer where that could improve the finding or decision (§4.2). A QL claim also needs the particular obstruction under C.26 §4.

#### C.26.1:4.1 - Activation boundary

Use this pattern while a possible state-changing interaction leaves an unresolved question about the interpretation of its output. A positive probe-coupled claim needs grounds for the relevant effect; suspicion alone does not establish it.

A meeting that changes attention may still accurately report a fact observed before discussion. A mutating API operation can return the old or the new value according to its interface semantics. Identify that timing and meaning before treating either output as a false passive read.

Performative-prediction analysis can explain behavior changed by a deployed prediction, score or metric. Use that account directly, with `C.16` for measurement, `A.10` for source recovery and bounded reliance, and `B.3` for a named assurance claim. C.26.1 can connect the supported probe effect to the corrected use of its output without QL; use it only while that question remains unresolved.

#### C.26.1:4.2 - Finish conditions

Give the supported interpretation or the gap. A change of procedure or further inquiry may also be warranted.

| Result | Meaning |
| --- | --- |
| Supported passive or time-qualified read | The procedure and evidence support the stated quantity at the stated time, including when a later probe effect leaves that reading intact. |
| Unresolved interpretation | Name the missing operation, timing or effect premise and restrict only the conclusion that depends on it. |
| Keep boundary, mark probe-coupled | The boundary remains, but the output is interpreted with its supported probe effect. |
| Redesign probe/order/frame | If a change could supply the reading with less distortion, compare it with using existing evidence under §4.4, step 5. |
| Redesign bridge/export | Preserve the state, timing and use conditions lost by the attempted export; state confidence or a return-to-source condition when the receiving use needs it. |
| Reconsider the boundary arrangement | If a corrected reading changes what you think the work needs or what each arrangement could supply, compare what the affected arrangements would let the participants do in that use. Check separately whether any agreement has changed. Establish any change actually made from the work that put it into effect. |
| Apply `F.9` | Only bridge and loss remain live. |
| Apply `C.16` | The probe is a standard measurement with declared scale, method, evidence, and result. |
| Apply `A.15` | The question concerns work enactment rather than probe-coupled reading. |
| Apply `C.26.3` | Viability-envelope regulation is primary. |

#### C.26.1:4.3 - What did the inquiry change about the division of work?

Use the [workshop in §5](https://fpf.tools/C.26.1:5) to see why an accurate final map can leave a question about earlier practice open.

**What did the inquiry itself settle?** Start with an action that depends on the boundary. For each participant recover who could decide, which local distinctions the action used and what crossed the boundary. Work back to the first proposal or question that could have changed the answer. Recover what each participant could do and what each actually did before that point. Include decisions a service could already make under its own rule.

Compare the earlier work with the proposed division, the agreement in force and its later use. A map can record an agreement made while drawing it. Check who could bind whom and for which decisions. To establish earlier agreement look for earlier grounds. To establish a change in the work follow the first affected decision through to its consequences.

Before carrying a term across the boundary, compare the actions that its local meanings permit. Which cases treated alike in the export must the recipient still distinguish? Recover their correspondence in F.9. If the distinction has disappeared, restrict the use, restore it or change the proposed arrangement. The evidence about an inquiry can change a design choice without conferring authority to make it (§5).

**Did the trial make the split work?** A bounded context sets the scope of a domain model. Where is the first decision one service makes using a reply from another? Could they still work together if the teams deployed their changes independently? What did the test harness tell the receiver before it acted? It might identify the sender’s version. In operation a log may identify it only later, when someone investigates [which reply the service used](https://fpf.tools/C.26.2:4.3.1).

Follow a request through the [versions that could be in use together](https://fpf.tools/C.31.IA:4.1). Include replies still in transit during a change. At the decision, take all the cases the receiver cannot distinguish, allowing for what it knows locally and for a reply that may never arrive. Which responses would meet the commitment in every one of those cases? If none would, could the sender convey the missing distinction in time, make the decision instead or change what it supplies? If there is a common response, can we [combine the choices](https://fpf.tools/C.26.3.OR:4.5) across the services? Cover [every change the teams are free to make](https://fpf.tools/C.31.IA:4.5), including changes in combination. Compare the freedom gained with what it costs to maintain compatibility. If the teams must coordinate the switch, which changes have to go together?

#### C.26.1:4.4 - Boundary interaction under concern and operational sequence

The boundary interaction under concern is used as evidence, export, comparison input or architecture decision input. Identify the concrete operation, any instrument or channel it uses, and the output being interpreted.

The useful result is a supported reading of that output, a corrected use, or the unresolved premise. A redesign is a further result only when it is needed and justified.

Operational sequence:

1. State the quantity or condition needed for the finding or decision, its bearer and relevant time. Locate the output in the procedure, interface description, question sequence or available trace.
2. Reconstruct the order of operations that can affect that quantity: notice of the proposed check, preparation, sampling or questioning, state changes, output construction and later use. Read interface contracts, query definitions, timestamps, question wording or observed actions for those steps. Keep an unavailable step explicit rather than filling it with an assumed passive read.
3. Trace how the operation could affect the reported quantity, including changes to the subject, the participants’ actions and the production or selection of records. Establish the effect with evidence about the mechanism or a supported causal comparison (C.28.CM). Sequence alone leaves the cause open.
4. Determine whether the output concerns the state before, during or after that effect. Compare the intended interpretation with the procedure and observations. An operation that changes later state does not automatically invalidate an earlier reading. Distinguish an actual change in the subject from a changed label, carrier or interpretation. If the performer could anticipate the check, work back to the first difference in what they expected. A record made before questioning can already reflect an announced review. For the effect of asking, compare procedures from that earlier point ([C.28.CM §4.6.2](https://fpf.tools/C.28.CM:4.6.2)).
5. Retain the effects, export losses, order, memory or frame conditions that matter for this use. Seek an existing trace or procedural fact that distinguishes material alternatives. For an optional comparison or probe, weigh the attainable gain against the cost (C.11.DUA §4.2). Meet any separate measurement or reporting obligation. If the distinction remains open, state its consequence.
6. Return the supported reading and choose any needed continuation: qualify the output, redesign the probe or export, change the boundary arrangement, or use the subject method for the remaining question. A sufficient reading finishes here.

Locate the sampling interval relative to any change the operation could cause. For an earlier value, check whether it was sampled then and the reading survived delivery. A later reading can also help. Start with each possible earlier condition, apply the changes and the sampling rule, and retain the histories consistent with all the evidence. If no history fits, revisit the evidence and assumptions (C.16.IR §4.4). Otherwise check the requested claim across the surviving histories. The evidence determines an earlier value exactly when all surviving histories agree on it. Where the recipient needs to use it, show how they can recover it in time. With a short finite list they can take the value from any surviving history. For an inverse calculation or sufficient bound see [C.16.IR §4.3](https://fpf.tools/C.16.IR:4.3). A coarser claim may be settled even when that value varies. If the change and sampling can overlap, compare the readings possible under each allowable order. Can the receiver still draw the same conclusion? Obtain the missing timing or restrict the claim if the conclusion depends on it (§5.1).

##### C.26.1:4.4.1 - Why did reversing the checks change the results?

**Follow one case from entry to use of its result.** Who fixed the order and stopping rule, who implemented them and which rule actually ran? Start with the cases offered, including those screened out. Distinguish a check never made, a missing record and a recorded failure. Compare the readings with the report under the same case identifiers, units, cutoffs and times. A change of grouping, a retry counted twice or a lost link may explain the difference.

**Try selection alone.** Suppose each case has a fixed pass or fail on A and on B. In either order only passes continue and every such case gets a second result. In a common intake of `n > 0` cases let `a` pass A, `b` pass B and `k` pass both. For the whole intake the success proportion stays `k/n`. With A first, B now tests `a` cases and its pass proportion when `a > 0` is `k/a` instead of `b/n`. Reverse the roles to obtain the load and rate for A. Compare each operation with itself, including what work it receives.

The two second stations test different properties on different groups. A difference between their pass rates can arise even with fixed answers. To decide whether reversal is feasible, use the **numbers reaching** the stations and the work required there. To assess an effect on results, follow what happens to the same cases on the same test (§5.2).

**Can fixed answers explain the record?** Compare AB and BA on the same n distinct cases, once per order, with equivalent starting conditions. Establish how the initial state was restored or reproduced, including any memory of the first run. Use the same test meanings, with accurate recording and no other losses. Let a and b count first passes in AB and BA respectively. Let u and v count passes on both in those same runs.

With case identities, intersect the two sets of first passes. Each set of double passes must equal that intersection. This also suffices for compatibility. Assign each case its two observed first answers and check the second answers they predict.

With only totals and no other restrictions on pairing, fixed answers fit exactly when

    u = v = k,     max(0, a + b − n) ≤ k ≤ min(a, b).

Indeed the four groups passing both, A alone, B alone and neither must have sizes k, a−k, b−k and n−a−b+k. Nonnegative whole sizes construct a fit. Agreement of the double-pass counts alone leaves the lower bound untested.

**How many cases must conflict even after the links are lost?** Count a case once if its two records disagree on any check observed in both. With the same coverage and unrestricted pairing, the least possible count is

    max(abs(u − v), a + b − n − min(u, v)).

Pair as many double passes as possible. They agree only with double passes, giving min(u,v) agreements. Among records without a double pass, each compatible pair needs at least one first failure. Two records of pass then fail in opposite orders conflict on both answers. Match each pass followed by failure with an opposite first failure as far as possible, then pair spare first failures with each other. This covers the smaller remaining side or exhausts all first failures. It gives min(n−u, n−v, 2n−a−b) further agreements. Subtract both agreement counts from n. The calculation uses four tallies and the intake size.

If some links survive, this remains a lower bound. Where only permitted pairs and one-to-one matching constrain the links, give a conflicting pair cost one and any other allowed pair cost zero. Minimize the total over complete matches ([SIE.5 §4.1.1](https://fpf.tools/SIE.5:4.1.1)). Include any constraints on combinations before claiming the minimum is attainable. If no complete match is possible, revisit coverage, identities and recording assumptions.

**What would distinguish two accounts?** With totals alone, the pairing that explains them may differ from the one that occurred. Before discarding links, compute the overlap of the two first-pass sets. Equality of its size with both double-pass counts can still leave open whether the same cases passed. A second-pass set could exchange a member of the overlap for another first passer in that order. If the finding, its required grounds or the next decision needs that identity, compare membership while the links remain available. To test the account against actual work, use the observed links and establish which procedure produced the results. A possible matching alone cannot supply those facts.

If the two counts agree, test whether the observations you can still retain would differ between a selection account and a change in what the second test finds. Preserve enough detail to resolve the intended question. A count may distinguish two specified accounts while leaving open which individual to retest (§5.2).

**Change the stopping rule.** At the first previously untested branch, determine the result **after** the first failure. The reverse order can tell us the second test’s answer when given first. To transfer that answer establish that the failed operation leaves it unchanged. If both preservation and a change still fit, obtain the result in the required state or restrict the conclusion. Check whether announcing continuation would itself change the first result.

If a fixed reading fails, locate the first conflict where links permit. Check preparation, elapsed time, state updates between readings and the actual reporting rule. To separate elapsed time from exposure, compare the second reading with a reading at the same elapsed time after the same preparation with the first operation omitted. A change during the wait can mimic a probe effect. Establish what else is held fixed and how assignment was made before drawing a causal conclusion (C.28.CM §§4.4–4.6). Without reproducible starts, fresh comparable groups can support a rate comparison under its own assumptions. They supply no pairing of individual histories. For a testable restriction on ordered response probabilities and on repeating an answer see [C.26 §4.6](https://fpf.tools/C.26:4.6).

**Before changing the order**, distinguish the decision from its explanation. A breach under the actual rule can settle today's decision (C.25 §19.3). For a guarantee, check what the authorized performer could do after each attainable observation, including silence, in the state the observation leaves (C.24 §4.1, C.26.3 §4.5). If access will end, decide what needs preserving for another developer. Retaining linked first answers may be the last chance to distinguish the accounts. Use C.39.MC §4.4.1 for checks known to leave each other unchanged. When checking can consume what the response needs, [choose the observation and response together](https://fpf.tools/C.26.3.OR:4.3).

**Can we change tomorrow's order using only AB?** Suppose the same n cases will return and there is independent reason to rely on fixed answers. Reversing to BA still gives u double passes. But how many cases will reach A? Of the a cases that passed A, exactly u passed B. Among the n−a that failed A, the answer to B is missing. If these are the only constraints, the load on A can be any whole number from u to u+n−a. For a proposed load t in that range, assign t−u of the untested cases a pass on B and the rest a failure.

Compare this range with the number of such checks A can perform in the available window. If cases require different resources, also establish which mix can be handled. If the whole range fits, no further test is needed for that limit. If even u exceeds capacity, the switch cannot fit. Otherwise, if permitted and still feasible, recover B results only for the cases that failed A. After p additional passes and f failures the range is [u+p, u+n−a−f]. Stop the optional checks as soon as the comparison is settled. If the missing tests would change later work, check the continuation before running them.

To **revise a search**, distinguish recounting what was tested from applying another rule to the old queue. At the first different choice, can the successor obtain the skipped input and establish the outcome in the required state? If the new choice alters subsequent proposals, even complete records of old trials may omit the next candidate. Recover the means and authority to generate and test it, or establish what the mechanism implies. A new run can show what happens now. Keep the historical count separate.

#### C.26.1:4.5 - Well-formed probe-coupled boundary state

A positive probe-coupled claim identifies the interaction, the relevant state or output meaning it changes, the grounds for that effect, and the consequence for the intended reading. Include the boundary, instrument, carrier, state history and confidence qualification when they carry that claim. A before/after reconstruction may be partial; do not turn missing information into an asserted change.

A useful result remains incomplete when the receiving use still depends on an unexplained output-producing step, an unsupported effect or a lost condition. State that specific gap. Evidence, command, measurement and semantic correspondence retain their distinct relations when more than one is used.

State which observation still bears on which conclusion or decision and under what operating conditions. Give the time of the state it describes and the change that restricts later use. Mark any further application that needs its own evidence. For a question about prior practice, return to §4.3. For a reversal or a different stopping rule, return to §4.4.1.

#### C.26.1:4.6 - Probe, observable, output, and carrier split

Distinguish what is being read from the method used to read it, the resulting output, and the output carrier.

| Role | Boundary-facing question |
| --- | --- |
| Observable or output dimension | What readiness, status, alignment, failure, response, risk, split, promise, or boundary condition is being read? |
| Probe method | How is the dashboard, API read, workshop order, survey, canary, incident review, event stream, or meeting format used to probe the situation? |
| Measurement / interaction scheme | What timing, threshold, sampling rule, question order, aggregation, publication path, or access path shapes the output? |
| Output or result record | What score, label, context map, API response, survey answer, incident class, readiness status, or bridge field was emitted? |
| State update | What behavior, alignment, meaning, trust, priority, escalation, or timing changed because of the probe? |
| Evidence carrier | Which log, dashboard export, meeting note, trace, decision record, ticket history, context map, or API result carries the output? |

Locate the rule for producing the reading, the instance delivered, any effect of its use on the next observation and the separate rule for deciding. A change to any one of these can require a new comparison (§5.1).

#### C.26.1:4.7 - Reroute and disambiguation guide

Use this guide when a draft says that a boundary, system, team, or service is "coupled", "aligned", "interacting", "measured", "exported", "synchronized", or "read".

| Intended use | Question that changes use | Supported effect | No relevant effect established |
| --- | --- | --- | --- |
| Assess readiness | Did publishing or using the score change the behavior that this output is taken to report? | Qualify the readiness claim using the supported effect and timing. | Use an adequate reporting or measurement account; if the effect remains material and unknown, retain that uncertainty. |
| Recover an earlier boundary | Did discussion change the local meaning, ownership or agreement described by the final map? | Distinguish the resulting arrangement from the pre-workshop arrangement; add `F.9` only for an actual cross-context sense correspondence. | Use the supported domain account, or state which step or effect remains unknown. |
| Read a state through an interface | What value is sampled relative to cache updates, mutations and response construction? | Interpret the output at that point in the sequence; if the needed state cannot be recovered, limit the claim and consider a different way to observe it next time. | Use adequate interface semantics, measurement or freshness grounds; do not infer a pre-state or post-state value from the verb "read" alone. |
| Act on a transmitted decision | Did transmission or reception change the authority, trust, timing or meaning needed by this use? | Qualify the carried claim and use the applicable work or authority method. | Keep the supported transfer; identify any unresolved relation needed by the receiving use. |
| Evaluate a proposed split | Does the evaluation depend on a change caused by the split or by the observation procedure? | If there was a trial, check what it supplied to the services. For an agreement reached during the inquiry, establish when it took effect (§4.3). Use `C.26.3` for the conditions the work must meet and §4.4 for the affected observation. | Use an adequate boundary or quality account, retaining a material unknown where necessary. |

Use the direct relation pattern when the relation and participants are known, `A.6.P` when their meaning remains unclear, and `F.18` when the settled relation needs a reusable name.

#### C.26.1:4.8 - How using an output can change later observations and the choice of predictor

**Did using the output change what we next observe?** To decide whether a probe changed the reported state, look for changes in the work, starting when the probe could first be anticipated (§4.4). Locate any change relative to the probe and receipt of its output. Trace possible responses to what the participants could know then, and check whether the operation itself changed the subject. Compare this account with changes in reporting alone and with independent causes of a change in the work. Recover the evidence that would tell them apart. Compare the interventions and near misses in §5.1.

**What would happen under the rule we are about to use?** If a prediction guides action, trace who sees it, how they can respond and whose outcomes then enter the record. Separate a change in reporting from a change in outcomes. Compare each proposed rule on the cases, responses and conditions that would arise under it. Include changes in who takes part and whose outcomes can be observed. To reuse the old observations, justify the transfer to those conditions. Where comparable outcomes are unavailable, identify which comparison remains open (§5.1).

Which predictors minimise the loss on the distribution produced by the current predictor? The current predictor is performatively stable if it is among them. To predict whether retraining will reproduce the current predictor, establish which data and fitting rule it uses and how it resolves ties. To choose what to deploy, ask instead how each predictor would fare on the distribution **it** would produce. A predictor can be best on its own data even though a different deployment would lead to lower loss. Revisit both questions when access, incentives or the action taken on a prediction changes.

If the ordinary measurement, domain or causal account already answers the question, use it directly. Retain a quantum-like model only when a specified obstruction survives that account and changes what can be inferred or done (C.26 §4).

#### C.26.1:4.9 - Evidence posture for probe-coupled claims

Use the least-committing evidence posture that still supports the intended use.

| Evidence posture | Admissible use | Typical support |
| --- | --- | --- |
| `QLP-0` recognition | Flag a likely probe-coupled situation for local discussion. | Meeting note, dashboard screenshot, issue comment, context-map draft. |
| `QLP-1` local working use | Change a local probe/order/frame, bridge note, or boundary decision in a team setting. | Before/after labels, changed tickets, changed dashboard query, changed escalation path, changed architecture note. |
| `QLP-2` decision-bearing use | Use a probe-coupled reading for a named boundary, probe, export, or other decision whose answer needs more than the current local account. | The rival explanations that could change the finding, its grounds or the action, declared loss and receiving-use limits, and observations or comparisons that this decision consumes; reuse adequate existing contributions. |
| `QLP-3` assurance use | Answer a named assurance question about the probe-coupled claim, its empirical adequacy, or comparative advantage. | The applicable A.10 and B.3 support for that conclusion, with C.16 measurement or a Bridge/loss account only where the conclusion relies on it; retain adequate existing support and its limits. |

Recognition or local working use may remain at `QLP-0` or `QLP-1` when its account is sufficient. Select additional support from the receiving conclusion under C.26:12b; publication, reuse, or formal wording alone does not require escalation or recollection of adequate evidence.

