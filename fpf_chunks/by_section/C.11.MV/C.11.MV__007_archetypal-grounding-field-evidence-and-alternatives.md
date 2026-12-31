---
chunk_kind: "child"
pattern_id: "C.11.MV"
pattern_title: "Compare the Worth of a Method Option"
section_id: "C.11.MV:5"
section_title: "Archetypal Grounding - Field Evidence and Alternatives"
source_path: "FPF-Spec.md"
output_path: "by_section/C.11.MV/C.11.MV__007_archetypal-grounding-field-evidence-and-alternatives.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.11.MV — Compare the Worth of a Method Option"
  - "C.11.MV:5 — Archetypal Grounding - Field Evidence and Alternatives"
line_start: 65959
line_end: 66043
dependencies:
  - "A.3.1.FT"
  - "A.3.1.QM"
  - "C.11"
  - "C.11.DUA"
  - "C.32.MWA.PP"
  - "C.39.RQ"
keywords:
---

### C.11.MV:5 - Archetypal Grounding - Field Evidence and Alternatives

The study of System State Flow Diagrams (SSFDs) identified 95 instances of benefits in 41 project reports. Its investigators examined how use of the functional models connected with those benefits, directly or through subsequent work. This gives a decision maker reported outcomes, conditions of use and candidate explanations. To choose between two current arrangements, establish what each can deliver and at what burden. To estimate the effect of changing one element, establish what else would change with it and what supports that estimate.

Do the outputs reported for Project 11 outweigh the modelling difficulty in Project 32? The counts cannot tell us which method to choose. Even [within Project 32](https://fpf.tools/A.3.1.FT:5) practitioners reported that the model helped with one use while feedback was difficult to represent. Take the constructed pulse test there. If the team can recover the timing from a companion description, compare using both with changing the diagram. Include the cost of keeping the two sources consistent. If no source specifies when the pulse is due, changing the diagram alone cannot settle the question. Establish who can decide the timing and what it will take to obtain that decision (§4.1).

The sustainable-design study supplies three families of separate workshop observations: The Natural Step, Whole System Mapping, and Biomimicry across 23 workshops, more than 172 qualified respondents, 27 companies, and three industries. Companies chose which workshops they took; most received two or more, order varied, and participants could differ.

The source reports immediate participant-perceived value of activities and mindsets and warns against theoretical-only recommendations. It does not itself supply one named receiver's feasible current-alternative set, a common decision, matched alternative Work, or a counterfactual basis.

Use those observations for the participant experiences they document. For a present choice, identify the feasible options, recipient and decision rule. A binding constraint or an already established difference can settle that choice. If it depends on a comparative effect on later work, account for voluntary participation, unmatched timing and participants, immediate self-report and any missing basis for transfer, causation or combining workshops. Return what can be decided with those limits.

The Halogen case can supply evidence about project demands, practitioner skill sets, organization, and cyclic adaptation. It can justify a `branch` or variant question when conditions differ, but one firm's history does not make its repertoire universally preferable.

#### C.11.MV:5.1 - EC-417 Early Stop

The [full EC-417 application](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#fpfreference169---choose-the-method-development-result-needed-for-release-ec-417) supplies the receiving problem, alternatives, calculations and the distinct limits used below.

**Example of comparing changes to a Method when one participant would take over another’s work.** In EC-417 the project targets `D0` for releasing controller firmware and a harness change together. Software integration is scheduled for `D-21`. The team expects signed supplier pinout evidence at `D-8` and needs it before safety closure. Which way of coordinating this work is worth trying?

[C.32.MWA.PP §5.3](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwapp53---possible-future-alternatives-a-b-and-b2) supplies the timing and capacity comparison:

| Alternative | Proposed way of working | Consequence for this decision |
| --- | --- | --- |
| A | Wait for signed supplier evidence before integrating the software; hold one final board. | With evidence arriving at `D-8`, the team misses the `D-21` integration slot. A can retain that slot if the evidence arrives early enough to check it and start integration as scheduled at `D-21`. |
| B | Integrate at `D-21` from a versioned provisional edition and reconcile it with signed evidence at `D-8`. Keep the provisional edition, its uncertainty and its earlier use traceable. The safety engineer performs all `2.00 h` of preparation of the changes between editions. | Estimated peak safety demand is `4.40 h`, above the `3.20 h` limit in an eight-hour day. |
| B2 | Use B's integration and reconciliation order and retain the same evidence history, but allocate `1.60 h` of that preparation to the supplier-configuration role and `0.40 h` to the safety engineer. | The work counted so far takes an estimated `2.80 h` of the safety engineer’s time that day. About `0.40 h` remains for other work within the `3.20 h` limit. |
| Stop or next slot | Stop the proposed change or defer the release to an authorized later slot when the required conditions cannot be met. | State the delay or foregone result and the condition needed to reconsider. |

Compared with B, B2 cuts the safety engineer’s planned load on `D-8` by `1.60 h`. About `1.20 h` of that reduction covers the shortfall. Check the supplier’s ability, agreement, time and access to both editions. Include displaced work, handovers, repository, PLM and CI effort. Charge rework and further verification to the people and days affected. One extra safety hour on that day would defeat B2 too.

The WorkPlan covers up to three trials. `C-EC-Release-v2` remains a candidate account. Use the observed results of the three support tasks within their scope ([FPF.Reference §16.9.9.3](https://fpf.tools/FPF.Reference:16.9.9.3)). The support arrangement remains a proposal. If a decision calls for a selected structure, check its basis under A.22 for that use. The observed tasks leave AI-provider use and feedback untested. The proposed effect of the timing change, `CUR-EC417-CadenceEffect-1`, remains `unsupported`.

A misses the slot on the expected evidence date. B exceeds capacity. Can B2 justify its cost against deferral? After early integration A is gone. A missing signature at the agreed `D-8` checkpoint forces recovery R. Compare the gain from keeping the slot against the risk of delay and cost of the work R would still require (FPF.Reference §16.9.8). Recommend a trial only if that comparison warrants it, the supplier can contribute, the full peak fits and the other entry criteria hold. Reconsider A if the evidence can be checked in time for the scheduled start. If neither route works, stop or seek an authorized later slot.

For EC-417, `SafetyReviewer-17` judges the entry evidence. `ReleaseDecider-17` decides whether to enter B2 under `AUTH-ReleaseDecision-17` and later whether to release, withhold or move to the next slot. Check the scope, window and recorded decision for each exercise of authority ([FPF.Reference §16.9.5](https://fpf.tools/FPF.Reference:16.9.5)). `AD-EC417-B2-Trial-1` allows selection of up to three trials. Establish coverage for each subsequent release.

Apply the capability, assignment, permission and authority checks at entry and release. The comparison above can guide a trial decision. Judging what the project actually gained from release still calls for evidence about the release and the alternatives. Even for the narrower support question, the tailoring task still lacks its full definition and a test of the stop for missing permission or authority.

#### C.11.MV:5.2 - Use situated evidence in another Method-repertoire decision

**Will a second project gain the same time as EC-417 (§5.1)?** Suppose it has the same reconciliation work and another qualified supplier, but no agreement for the supplier to undertake preparation. The 1.60 hours identify work the first project proposed to transfer. The second project cannot yet count on those hours becoming available to its safety engineer. Establish the supplier’s commitment and the time the new handover would consume. Check separately whether the mandate in the first project covers the second decision (§4.1, step 11).

Supply evidence to another Method-repertoire decision only when that receiving use is compatible and the following content is recoverable:

| Evidence contribution | Required boundary |
| --- | --- |
| source decision | C.11.MV subject and status, receiving practice, domain result, situation family, alternative set, qualification window, and action considered. |
| evidence | Observations and credible estimates distinguished per alternative, with their sources, domain consequences, burdens, capability and System demands, side effects, opportunity costs, reversibility, reach and gaps. Actual Work, performers and direct relations retain their independently supported basis wherever claimed. |
| supported statement | The smallest situated worth statement that bears on the receiving Method-repertoire decision. |
| reach of the decision | Identify the practices, options and period the actual decision governs. Give the grounds for a common mandate or the decision still entrusted to the receiving practice. A favorable comparison by itself confers no authority. |
| reopen | Changed Method or candidate status, situation in the receiving practice, alternatives, evidence, capability or platform conditions, direct relations, or receiving repertoire use. |

Each practice can use the evidence within its demonstrated reach. To establish what the receiving practice must do, identify the decision and the authority that makes it applicable there. Where the choice is still local, the receiver can use the comparison in making it.

#### C.11.MV:5.3 - Should every report receive the full unit review?

Apply §4.4 to a choice by `Calibration-Team-A` about how to review reports through day D30. Until now, reviewers have used a lightweight tolerance checklist (`ALT-L`) for both uniform-unit and mixed-source reports. Their current procedure permits a tolerance decision on the displayed numbers without first establishing common units. An admitted alternative, `M-Unit-Review-1` (`ALT-M`), requires the reviewer to establish common units, compare the normalized values against the declared tolerance and stop release if a mismatch remains unresolved. A manual conversion table is available. Use description edition 4 with the representation repair from [A.3.1.CC §5.2](https://fpf.tools/A.3.1.CC:5.2). `ALT-S` keeps release on hold when neither review can support it. A difference in checklist wording alone would not establish a difference in the permitted review actions.

The evidence for `ALT-M` includes the two [earlier Work occurrences](https://fpf.tools/A.3.1.WT:5.4) enacting `M-Unit-Review-1` performed by the same qualified `Reviewer-17`. The same-unit review took seven minutes and the mixed-unit review twelve minutes and one table lookup. Both decisions were correct. The reviewer stopped the mixed-unit release. A separate constructed matched replay of `ALT-L`, admitted as `W-L-Rep-1` and `W-L-Disc-1` under the same holder, team, report pair, and window, took five and six minutes. It accepted the ordinary report but failed to expose the mixed-unit mismatch.

The missed mismatch shows why the team cares about the shortcut. Even if the reviewer had established common units on both reports, `ALT-L` would still permit the shortcut on the next one. Read the instruction in force to establish what the reviewer may do. To estimate how often reviewers take the shortcut, we would also need observations of their choices across the relevant reports (A.3.1.WT:4.1.1).

The replay supplies no causal comparison and no evidence about another holder or automated support route. The two earlier A.3.1.WT observations are not trials of the later representation repair in A.3.1.CC.

| What is compared | `ALT-M` | `ALT-L` | `ALT-S` |
| --- | --- | --- | --- |
| domain result | Correct decisions in both observed reports; mixed-unit release stopped. | Correct ordinary decision; mixed-unit mismatch not exposed. | No additional report released; mixed-unit risk remains contained but current release Work stops. |
| burden | Seven and twelve minutes; one lookup; current capability and table required. | Five and six minutes; lower observed burden. | Delay and missing release result; no new review burden. |
| side effect and opportunity | More explicit trace and stop; consumes review time. | Faster but leaves the named unit hazard exposed. | Preserves safety while displacing release and comparison Work. |
| reversibility | The team can revert the rule for choosing a review procedure while retaining earlier review records. | Already in use. Continuing with it for mixed-source reports retains the exposed hazard. | Reopen when the comparison or support needed for release is available. |
| evidence strength | Two constructed teaching occurrences, not field evidence. | Two constructed teaching occurrences, not field evidence. | Consequence follows from the stated stop; downstream cost is unmeasured. |

Recommend a `branch` through D30. In this case an existing source check guarantees common units for the readings and tolerance on some reports. Before choosing the procedure, the reviewer can check the scope of the guarantee against the report. The team confirms that the guarantee holds until the comparison. Either procedure then gives the required protection on those reports. There is no separate duty to repeat the source check. For equal protection and timely delivery, the team prefers the course that uses less reviewer time. It expects the time saved on reports the reviewer can identify as covered before choosing the procedure to exceed the reviewer time spent screening all reports, switching procedures and maintaining both options. Suppose a separate check of the [conditions in A.3.1.FT §5.3](https://fpf.tools/A.3.1.FT:5.3) establishes that the reviewer can handle the eligible reports in time with the available support. Use `ALT-L` on the reports known to be covered. Use `ALT-M` on all the rest, including any reports the reviewer cannot distinguish in time from an uncovered one. If the full review cannot establish common units, hold release (`ALT-S`). The two replays show differences in decisions and effort on those reports. They leave the forecast and the effect of using the repaired representation to be checked.

In this constructed case the team holds the review decision, has the reviewer and table available, and adopts that recommendation for the D30 window. Record the new applicability entry `APP-UnitReview-TeamA-D30` through [A.3.1.MV §5.3](https://fpf.tools/A.3.1.MV:5.3), including the three alternatives and the source-unit condition. The team changed when reviewers use each procedure. The earlier observations still concern the procedures used on those reports.

This result covers the stated conditions through D30. To rely on it later, [check the period of support](https://fpf.tools/B.3.4:4.2) and [what the next use requires](https://fpf.tools/A.10:4.5). If a source changed and several uses or uses still to be found may depend on it, [trace them](https://fpf.tools/A.10.1:4.3). An expired permission or qualification still limits use. Commission a new field investigation when its attainable answer warrants the work or the applicable terms require it.

If the release stop itself is disputed, appraise it under §4.5.

**Should we repeat the comparison today (§4.4.1)?** The reviewer can verify that today’s reports carry the source guarantee. Over the whole period the team still expects to save reviewer time after allowing for screening, switching and keeping both procedures available. The reviewer and support remain qualified and the comparison covers the present question. Keep ALT-L on reports known to be covered and ALT-M on all others. A forty-minute replay would displace review of a changed report without changing this choice. Suppose it serves no further purpose and no separate check is due. Omit it.

**Should we automate it (§4.4.2)?** A proposed automated conversion route might reduce later review effort, but the attainable saving is unknown and no permitted test access is available before the current decision. The team requires evidence of an advantage before switching to automation. This proposal concerns reports without the source guarantee. The existing ALT-M route still supplies the required review under its stated conditions. Retain the automation proposal for a later comparison, stop the unsupported present change, and continue the qualified ALT-M course. That decision leaves the automation comparison unresolved. Further investigation can be chosen when its obtainable answer is worth the full burden. Retaining the proposal creates no trial commitment.

