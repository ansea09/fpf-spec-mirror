---
chunk_kind: "child"
pattern_id: "C.26.1"
pattern_title: "Probe-Coupled Boundary Interaction"
section_id: "C.26.1:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.26.1/C.26.1__005_solution.md"
commit_sha: "760d0c01aff92ffc95d8926d197f55f120b5b4d2"
heading_path:
  - "C.26.1 — Probe-Coupled Boundary Interaction"
  - "C.26.1:4 — Solution"
line_start: 70421
line_end: 70603
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15"
  - "A.6"
  - "A.6.B"
  - "A.6.P"
  - "B.3"
  - "C.16"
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

*What did I need to know, about which subject and at what time? → How did this interaction produce the answer? → What could it have changed by the time of each reading? → Which other histories could leave this same record? → What can I still conclude, what should I change and what would I have to recover first?*

Start from the ordinary boundary, bridge, work, measurement or viability account. Identify the boundary or interface and any direct relation crossed or queried under its own pattern. Use §4.6 for the observable, procedure, instrument, channel, output and evidence carrier.

When it matters to the decision, distinguish a change to the system or its work from a change in interpretation, carrier, emitted result, formal model or update law. Recover the pre-probe hypothesis, state at sampling and subsequent effects (§4.4). Look for changes in traces, labels, timing, priorities, decisions or exported meanings that would distinguish the live accounts. Include memory, hysteresis or frame dependence where they affect the reading. State what remains inferred, approximate or disputed.

This can be a short explanation. For a further use add the support it needs (§4.9). Consider a less disruptive probe or a more faithful transfer if that could change the decision (§4.2). A QL claim also needs the particular obstruction under C.26 §4.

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
| Redesign probe/order/frame | Change the workshop, dashboard, API read, survey, metric or question order when that would supply the needed reading with less distortion. |
| Redesign bridge/export | Preserve the state, timing and use conditions lost by the attempted export; state confidence or a return-to-source condition when the receiving use needs it. |
| Reconsider the boundary arrangement | When a corrected reading changes the requirement or what is known about how the arrangements meet it, compare the affected arrangements under those conditions. Establish any change actually made from the work that put it into effect. |
| Apply `F.9` | Only bridge and loss remain live. |
| Apply `C.16` | The probe is a standard measurement with declared scale, method, evidence, and result. |
| Apply `A.15` | The question concerns work enactment rather than probe-coupled reading. |
| Apply `C.26.3` | Viability-envelope regulation is primary. |

#### C.26.1:4.3 - Probe-coupled context-cut worked use slice

In this workshop suppose that comparing recovery paths leads the teams to adopt a new escalation rule. What can a participant infer about their earlier practice?

Ask whether the bounded-context cut was only discovered or whether the interaction changed alignment, ownership, vocabulary, export validity, or viability. Examine the workshop, dashboard use, API extraction, bridge use, split, merge, or orchestration involved.

| Slice field | Example content |
| --- | --- |
| Case | A product organization considers splitting payment handling out of a checkout bounded context after repeated payment-failure incidents. |
| Ordinary DDD finding | Checkout and Payment use different local meanings for `Order.status`, `PaymentFailure`, and `Retryable`; an ordinary `F.9` bridge is needed. |
| Probe / intervention | The event-storming workshop starts from payment-failure dashboards and asks teams to place incidents by owner, customer impact, and recovery path. |
| Post-probe reading | Product, Support, and Payment start treating payment failure as a customer-risk gate, not only a technical retry condition. |
| Subsequent observations | After agreement, incident labels are reclassified, escalation changes, backlog priority changes, and the dashboard query is rewritten. |
| Export loss | Copying `PaymentFailure = customer risk` into both contexts loses the difference between retryable technical failure, promise breach, and support escalation trigger. |
| Decision output | The agreement supports the new rule. Earlier agreement and the cause of later changes need separate grounds. Recover the separate local senses and their `F.9` correspondence/loss before export. Assess the proposed split and escalation promise under their ordinary design and authority grounds; the probe effect alone does not select or authorize them. |

#### C.26.1:4.4 - Boundary interaction under concern and operational sequence

The boundary interaction under concern is used as evidence, export, comparison input or architecture decision input. Identify the concrete operation, any instrument or channel it uses, and the output being interpreted.

The useful result is a supported reading of that output, a corrected use, or the unresolved premise. A redesign is a further result only when it is needed and justified.

Operational sequence:

1. State the quantity or condition the receiving decision needs, its bearer and relevant time. Locate the output in the procedure, interface description, question sequence or available trace.
2. Reconstruct the order of operations that can affect that quantity: preparation, sampling or questioning, state changes, output construction and later use. Read interface contracts, query definitions, timestamps, question wording or observed actions for those steps. Keep an unavailable step explicit rather than filling it with an assumed passive read.
3. Trace a plausible effect from the operation to the reported quantity. For example, a query may populate a cache, publishing a score may change what people report, or discussion may change the agreement later summarized. Use existing mechanism or causal grounds; `C.28.CM` can develop an unresolved causal account. Temporal succession alone does not establish the effect.
4. Determine whether the output concerns the state before, during or after that effect. Compare the intended interpretation with the procedure and observations. An operation that changes later state does not automatically invalidate an earlier reading. Distinguish an actual change in the subject from a changed label, carrier or interpretation.
5. Retain the effects, export losses, order, memory or frame conditions that matter for this use. Seek an existing trace or procedural fact that distinguishes material alternatives. For an optional comparison or probe, weigh the attainable gain against the cost (C.11.DUA §4.2). Meet any separate measurement or reporting obligation. If the distinction remains open, state its consequence.
6. Return the supported reading and choose any needed continuation: qualify the output, redesign the probe or export, change the boundary arrangement, or use the subject method for the remaining question. A sufficient reading finishes here.

For example, suppose an API request measures a cold-cache response and then fills the cache. The first response time can still support a cold-cache claim; a later response time cannot be used as that same cold-cache observation without further grounds.

Recover the cache initialization, write point and measured interval from the procedure or trace. When those are unavailable, the unresolved point is which cache regime the timing represents.

##### C.26.1:4.4.1 - Why did reversing the checks change the results?

**Follow one case from entry to use of its result.** Who fixed the order and stopping rule, who implemented them and which rule actually ran? Start with the cases offered, including those screened out. Distinguish a check never made, a missing record and a recorded failure. Compare the readings with the report under the same case identifiers, units, cutoffs and times. A change of grouping, a retry counted twice or a lost link may explain the difference.

**Try selection alone.** Suppose each case has a fixed pass or fail on A and on B. In either order only passes continue, and every such case gets a second result. Reversing the order can change who reaches the second test. Its pass rate can change even if the very same cases pass both.

For example, of four cases, one passes both tests, one only A and two only B. With A first, one of two passes B. With B first, one of three passes A. These second stations do different tests on different groups. **Compare B with itself.** When first, B passes three out of four. When second, B passes one out of the two that passed A. For the whole intake, either order yields one double pass in four. For the load on the second station, the difference of one check matters.

**Can fixed answers explain the record?** Compare AB and BA on the same n distinct cases, once per order, with equivalent starting conditions. Establish how the initial state was restored or reproduced, including any memory of the first run. Use the same test meanings, with accurate recording and no other losses. Let a and b count first passes in AB and BA respectively. Let u and v count passes on both in those same runs.

With case identities, intersect the two sets of first passes. Each set of double passes must equal that intersection. This also suffices for compatibility. Assign each case its two observed first answers and check the second answers they predict.

With only totals and no other restrictions on pairing, fixed answers fit exactly when

    u = v = k,     max(0, a + b − n) ≤ k ≤ min(a, b).

Indeed the four groups passing both, A alone, B alone and neither must have sizes k, a−k, b−k and n−a−b+k. Nonnegative whole sizes construct a fit. For instance, with four cases and three first passes each way, one double pass each way is too few. At least two must belong to both sets. Equal totals alone miss this contradiction.

**How many cases must conflict even after the links are lost?** Count a case once if its two records disagree on any check observed in both. With the same coverage and unrestricted pairing, the least possible count is

    max(abs(u − v), a + b − n − min(u, v)).

Pair as many double passes as possible. They agree only with double passes, giving min(u,v) agreements. Among records without a double pass, each compatible pair needs at least one first failure. Two records of pass then fail in opposite orders conflict on both answers. Match each pass followed by failure with an opposite first failure as far as possible, then pair spare first failures with each other. This covers the smaller remaining side or exhausts all first failures. It gives min(n−u, n−v, 2n−a−b) further agreements. Subtract both agreement counts from n. The calculation uses four tallies and the intake size.

If some links survive, this remains a lower bound. Where only permitted pairs and one-to-one matching constrain the links, give a conflicting pair cost one and any other allowed pair cost zero. Minimize the total over complete matches ([SIE.5 §4.1.1](https://fpf.tools/SIE.5:4.1.1)). Include any constraints on combinations before claiming the minimum is attainable. If no complete match is possible, revisit coverage, identities and recording assumptions.

**What would distinguish two accounts?** Return to the four cases yielding one in four. The totals also fit two cases initially able to pass both, one passing only B and one passing neither, if for one of the first two cases either first test spoils the second. Two cases now pass both *first* tests, against one in the passive example. If you can link first results only before removing identifiers, count that intersection while you can. One number distinguishes these accounts. Identifying a particular case for retesting needs more.

**Change the stopping rule.** Suppose A fails when first. In reverse order B passes and A then fails. Every observed result fits fixed answers. If you now continue after A fails, what will B do? It could still pass, or the failed A could have damaged what B tests. The missing result is B *after that failure*. Obtain it under those conditions or establish it from the mechanism before relying on it.

If a fixed reading fails, locate the first conflict where links permit. Check preparation, elapsed time, state updates between readings and the actual reporting rule. For instance, compare the second reading with a reading at the same elapsed time after the same preparation with the first operation omitted. A change during the wait can mimic a probe effect. Establish what else is held fixed and how assignment was made before drawing a causal conclusion (C.28.CM §§4.4–4.6). Without reproducible starts, fresh comparable groups can support a rate comparison under its own assumptions. They supply no pairing of individual histories. For a testable restriction on ordered response probabilities see C.26 §4.6.

**Before changing the order**, distinguish the decision from its explanation. A breach under the actual rule can settle today's decision (C.25 §19.3). For a guarantee, check what the authorized performer could do after each attainable observation, including silence, in the state the observation leaves (C.24 §4.1, C.26.3 §4.5). If access will end, decide what needs preserving for another developer. Retaining linked first answers may be the last chance to distinguish the accounts. Use C.39.MC §4.4.1 for checks known to leave each other unchanged.

**Can we change tomorrow's order using only AB?** Suppose the same n cases will return and there is independent reason to rely on fixed answers. Reversing to BA still gives u double passes. But how many cases will reach A? Of the a cases that passed A, exactly u passed B. Among the n−a that failed A, the answer to B is missing. If these are the only constraints, the load on A can be any whole number from u to u+n−a. For a proposed load t in that range, assign t−u of the untested cases a pass on B and the rest a failure.

Compare this range with the number of such checks A can perform in the available window. If cases require different resources, also establish which mix can be handled. If the whole range fits, no further test is needed for that limit. If even u exceeds capacity, the switch cannot fit. Otherwise, if permitted and still feasible, recover B results only for the cases that failed A. After p additional passes and f failures the range is [u+p, u+n−a−f]. Stop the optional checks as soon as the comparison is settled. If the missing tests would change later work, check the continuation before running them.

To **revise a search**, distinguish recounting what was tested from applying another rule to the old queue. At the first different choice, can the successor obtain the skipped input and establish the outcome in the required state? If the new choice alters subsequent proposals, even complete records of old trials may omit the next candidate. Recover the means and authority to generate and test it, or establish what the mechanism implies. A new run can show what happens now. Keep the historical count separate.

#### C.26.1:4.5 - Well-formed probe-coupled boundary state

A positive probe-coupled claim identifies the interaction, the relevant state or output meaning it changes, the grounds for that effect, and the consequence for the intended reading. Include the boundary, instrument, carrier, state history and confidence qualification when they carry that claim. A before/after reconstruction may be partial; do not turn missing information into an asserted change.

A useful result remains incomplete when the receiving use still depends on an unexplained output-producing step, an unsupported effect or a lost condition. State that specific gap. Evidence, command, measurement and semantic correspondence retain their distinct relations when more than one is used.

A minimal supported result may be:

- "this dashboard value evidences readiness behavior while the displayed score is used to allocate staffing";
- "the signed workshop agreement records the new escalation rule. Check later incidents for its use",
- "this API response contains the value sampled before the write."

Add a limit or further route only for a live unsupported use.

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

This split prevents a common mistake: "the dashboard says ready" hides at least four objects. The dashboard definition, the displayed result, the behavior it changes, and the readiness decision are distinct.

#### C.26.1:4.7 - Reroute and disambiguation guide

Use this guide when a draft says that a boundary, system, team, or service is "coupled", "aligned", "interacting", "measured", "exported", "synchronized", or "read".

| Trigger surface | Question that changes use | Supported effect | No relevant effect established |
| --- | --- | --- | --- |
| "The dashboard shows readiness." | Did publishing or using the score change the behavior that this output is taken to report? | Qualify the readiness claim using the supported effect and timing. | Use an adequate reporting or measurement account; if the effect remains material and unknown, retain that uncertainty. |
| "The workshop discovered the boundary." | Did discussion change the local meaning, ownership or agreement described by the final map? | Distinguish the resulting arrangement from the pre-workshop arrangement; add `F.9` only for an actual cross-context sense correspondence. | Use the supported domain account, or state which step or effect remains unknown. |
| "The API read returns state." | What value is sampled relative to cache updates, mutations and response construction? | Interpret the output at that point in the sequence; redesign if the needed state is not recoverable. | Use adequate interface semantics, measurement or freshness grounds; do not infer a pre-state or post-state value from the verb "read" alone. |
| "The message transferred the decision." | Did transmission or reception change the authority, trust, timing or meaning needed by this use? | Qualify the carried claim and use the applicable work or authority method. | Keep the supported transfer; identify any unresolved relation needed by the receiving use. |
| "The split improved viability." | Does the evaluation depend on a change caused by the split or by the observation procedure? | Use `C.26.3` for the envelope and the probe account for the affected observation. | Use an adequate boundary or quality account, retaining a material unknown where necessary. |

Use the direct relation pattern when the relation and participants are known, `A.6.P` when their meaning remains unclear, and `F.18` when the settled relation needs a reusable name.

#### C.26.1:4.8 - Positive examples and near misses

| Case | Supported C.26.1 use | Near miss and neighboring-pattern handoff |
| --- | --- | --- |
| Readiness dashboard | The readiness score changes team behavior: teams stop surfacing borderline failures because the dashboard is watched by release management. The score is probe-coupled evidence, not a passive readiness copy. | If the dashboard only reports a well-defined measure with no behavior-changing or frame-changing effect, use `C.16` and the direct pattern for any evidence claim that is current. |
| API consistency check | A request warms the cache and changes later latency. Recover whether each timing was measured before or after warming; a later warm-cache result cannot by itself establish cold-cache performance. | If the interface and measured interval already settle that question, use the adequate API and measurement account directly. |
| Survey order | Asking "who owns incidents?" before "which context owns payment failure?" changes the resulting context map and escalation plan. | If different answers merely reveal unresolved meanings, use `F.9` / `A.6.P` first. |
| Event-storming workshop | The workshop produces a map and also changes team alignment, local vocabulary, and backlog priority. | If it only documents known differences, use ordinary DDD and bridge fields. |
| Service split | To learn how Checkout normally handles failures, the team separates Checkout and Payment during a trial. Its routing log then records recovery under the split. To apply that reading to the original service, establish which recovery paths the trial preserved or use evidence from the original arrangement. | A prediction of how a proposed split would affect support load can be assessed under the boundary and quality patterns. |
| Incident metric | Publishing "cache failover is the primary risk" shifts attention, staffing, and reproduction work. | If the metric is only a report of already-carried evidence, use `A.10` for any source-recovery or bounded-reliance question, and `B.3` only for a named assurance claim. |

These cases stipulate the effects. Establish any effect in your own work from the interaction (§4.4). Use an adequate ordinary explanation directly. Retain QL only for a contextual-model obstruction that survives the ordinary explanation and changes what can be inferred or done (C.26 §4).

#### C.26.1:4.9 - Evidence posture for probe-coupled claims

Use the least-committing evidence posture that still supports the intended use.

| Evidence posture | Admissible use | Typical support |
| --- | --- | --- |
| `QLP-0` recognition | Flag a likely probe-coupled situation for local discussion. | Meeting note, dashboard screenshot, issue comment, context-map draft. |
| `QLP-1` local working use | Change a local probe/order/frame, bridge note, or boundary decision in a team setting. | Before/after labels, changed tickets, changed dashboard query, changed escalation path, changed architecture note. |
| `QLP-2` decision-bearing use | Use a probe-coupled reading for a named boundary, probe, export, or other decision whose answer needs more than the current local account. | The action-changing rival explanations, declared loss and receiving-use limits, and observations or comparisons that this decision consumes; reuse adequate existing contributions. |
| `QLP-3` assurance use | Answer a named assurance question about the probe-coupled claim, its empirical adequacy, or comparative advantage. | The applicable A.10 and B.3 support for that conclusion, with C.16 measurement or a Bridge/loss account only where the conclusion relies on it; retain adequate existing support and its limits. |

Recognition or local working use may remain at `QLP-0` or `QLP-1` when its account is sufficient. Select additional support from the receiving conclusion under C.26:12b; publication, reuse, or formal wording alone does not require escalation or recollection of adequate evidence.

