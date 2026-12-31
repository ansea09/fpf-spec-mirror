---
chunk_kind: "child"
pattern_id: "A.3.1.FT"
pattern_title: "Qualify Method Fit and Transfer"
section_id: "A.3.1.FT:5"
section_title: "Archetypal Grounding - SSFD Situation Boundaries"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.1.FT/A.3.1.FT__007_archetypal-grounding-ssfd-situation-boundaries.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.3.1.FT — Qualify Method Fit and Transfer"
  - "A.3.1.FT:5 — Archetypal Grounding - SSFD Situation Boundaries"
line_start: 12817
line_end: 12881
dependencies:
  - "A.3.1"
  - "A.3.1.QM"
  - "C.11"
  - "C.39.RQ"
keywords:
---

### A.3.1.FT:5 - Archetypal Grounding - SSFD Situation Boundaries

How far does a result of function modelling with the System State Flow Diagram (SSFD) travel? In Project 11, on a new by-wire steering system, the authors report 48 failure modes for four functions, 44 new requirements and design rules, 44 individual-system test cases and 33 requirements and test cases for the whole system. These are the categories in the report. Which observations, if any, establish that a team can use the model to test a feedback relation?

Project 32 offers evidence about two uses of a model. Its practitioners report that states and functions helped with failure mode and effects analysis. They also had difficulty representing how sensor feedback led to controller adjustments. We can investigate both claims within the same project. The project numbers tell us neither the order of the work nor whether the same people, tools or conditions were involved. Recover that evidence and the status of the Method before carrying a finding from one project to another.

**Try the distinction in §4.4.** Suppose a model identifies two sensor states and the action corresponding to each. It leaves open whether the controller uses the current reading or the preceding one. This constructed case illustrates the question raised by Project 32. The report does not identify such a delay.

On a constant input, either timing gives the same action after both readings agree. The team can use the two states to describe a possible failure, continuing to act on stale information after a change. To decide whether a run shows that failure, the team must settle when the action is due. Suppose the [acceptance test](https://fpf.tools/SYSE.2:4.0) calls for a response to the current reading. Starting low, try a high reading followed by a low one. Each high reading calls for one pulse and a low one for none. Both timings give one pulse over those two steps. Only the current reading rule gives it on the first step. Record which action followed the first change before the test port closes (§4.1.1).

For the real project, check what the participants had to distinguish, where they could get it and what they used. A difficulty can open [a check on the representation](https://fpf.tools/A.3.1.CC:5). The 41 reports support neither a claim of transfer to every situation nor attribution to SSFD alone. To compare options for the next project, [ask what else the team could use](https://fpf.tools/C.11.MV:5).

#### A.3.1.FT:5.1 - Unlike-Domain and Current-Alternative Probes

The Digital Vaccine action-research case supplies performed validation actions in an operating health-services ecosystem and three plan-perform-evaluate cycles. Use it to examine the A.3.1.FT comparison in another domain, not to claim that SSFD transfers to health services. Its evaluation is ex ante and case-specific.

The sustainable-design workshops supply bounded applications of The Natural Step, Whole System Mapping, and Biomimicry across consumer electronics, furniture, and clothing. They can expose industry and activity differences, but immediate participant self-reports do not establish long-term transfer. The Halogen case shows that practitioner skill, project demands, and organization can accompany cyclic Method adaptation; if reusable semantics changed, route the result to A.3.1.MV instead of expanding one fit claim.

#### A.3.1.FT:5.2 - EC-417 Early Stop

The [full EC-417 application](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#fpfreference169---choose-the-method-development-result-needed-for-release-ec-417) supplies the receiving problem, alternatives, calculations and the distinct limits used below.

**Example of deciding which observations carry over into a release.** The team is considering `C-EC-Release-v2`, a candidate account. In the three support tasks in §16.9.9.3, the trace reviewer retrieved the relevant edition, the safety reviewer rejected a stale edition in a test fixture and the release decision maker distinguished the branches and applied the B2 stops in a test. The retrieval and selection tasks passed. To rely on the same access for release, check which agent will need which edition, through which System and by when. Establish whether the tested access covers that work. The tailoring task still lacks a full description of its inputs, action and result. Its stop for missing permission or authority has yet to be tested in tailoring. A stop during branch selection settles a different question.

Those findings can contribute to a decision before the first release. Establish the other grounds for the proposed work, including input availability, capability, authority, timing and whether the participants can meet these limits together. A `fit-within[...]` claim about an admitted Method also needs its identity under A.3.1. To report what happened in a release, establish the actual release Work, performers, enacted Methods, support used, result and any burdens or deviations on which the report depends.

Return `missing-performed-work` when the requested conclusion depends on a performance that has yet to be established, such as this local release or what it achieved. Return `missing-held-out-situation` when the selected boundary or transfer claim depends on that missing situation. Preserve the support results and the candidate branch. The plan covers up to three trials. The claim about the effect of changing the timing, `CUR-EC417-CadenceEffect-1`, remains `unsupported`.

#### A.3.1.FT:5.3 - Can the reviewer handle all eligible reports through the deadline?

Use §4.4 with the [trial in A.3.1.WT §5.4](https://fpf.tools/A.3.1.WT:5.4) for admitted `M-Unit-Review-1`. A release manager asks whether `Reviewer-17` can use it on the eligible temperature-sensor reports through D30, including reports with mixed Celsius/kelvin inputs. First establish which part of that decision the trial already answers.

`W-Rep-1` and `W-Disc-1` are Work occurrences in `Calibration-Team-A` with the same reviewer, `CAP-R17-1` (`QR-R17-1`), edition 4 and manual table. Check the acceptance against the same-unit readings and tolerance. In `S-Disc-1` a change of unit label leaves the displayed numbers equal. The reviewer converts, finds a difference beyond tolerance and stops release. Both decisions meet the rule. Use the corrected `C37-UR-Flow-4` and `REP-UR-Flow-4` from [A.3.1.CC §5.2](https://fpf.tools/A.3.1.CC:5.2) when relying on the representation of normalization.

Return `fit-within[Reviewer-17, S-Rep-1 and S-Disc-1 as observed, edition 4, manual conversion table]` for the two reviews under the recorded conditions. The qualification record reports detection of all four seeded unit cases with edition 4. The qualification remains current through D30 under its own criterion. To extend the result to every eligible report through D30, establish what those reports may contain, how the reviewer can recognise and handle each relevant case by the release decision, and whether the necessary support will be available then. For a promise to handle the whole workload, compare possible arrival times with how many reports the reviewer and any shared helpers can deal with before each deadline (A.2.2 §3).

For example, a missing unit label may require information that arrives too late. If the method permits timely referral and the commission allows a report to be held, a justified hold can be the right outcome. A promise to clear every report by a deadline needs grounds for clearance as well. Where the trial and other grounds leave one of these conditions open, report that limit on the through-D30 claim. Transfer to another reviewer, product family or support route also depends on the conditions of that use. A claim of causal superiority or practical worth would require its own comparison.

For the completed same-unit review, the checked decision in `W-Rep-1` can suffice. `W-Disc-1` matters when the question extends to mixed units. If an expert selected that test and the local team ran it successfully, the trial still leaves open who could choose a discriminating test locally. Check the team’s ability to make that choice before assigning it to them alone (§4.1, step 8).

**Example of transferring a comparison rule before the first local review.** Suppose two reporting systems express the same readings in Celsius and kelvin, use a verified exact unit conversion, and apply equivalent tolerances at the same resolution. The conversion preserves the comparison with the applicable limit. Those facts carry the comparison rule to the new system before anyone runs a report there. A question about whether the next reviewer will recognize the units in time still depends on their preparation, available indications and support. A claim that the review actually occurred requires its own evidence.

If the reviewer had changed the reusable operation from unit normalization to an approximation rule absent from `M-Unit-Review-1`, preserve the observed Work but return `variant-question[approximation-rule]` to A.3.1.MV. Do not call the changed branch successful transfer of the unchanged Method.

#### A.3.1.FT:5.4 - Which reports should we submit before the test port closes?

A report must include a reading and its unit. The review method requires the checker to hold the report if one or both fields are missing and pass it on for comparison if both are present. Can the current checker still do this when the input service changes (§4.4.1)?

The old service supplied both fields together or left both blank. The checker passed complete reports and held empty ones. The replacement can also send either field alone. Suppose the checker's decision to hold or pass depends only on which fields are present. We have established that this rule stays fixed and both services report presence accurately. Before losing access to a test port we can supply any combination directly. Only two responses remain unknown. Either can be Hold or Pass independently of the other. Each test submits one report.

| Possible rule for holding a report | Only the reading is missing | Only the unit is missing | Meets the requirement after replacement? |
| --- | --- | --- | --- |
| One or both fields missing | Hold | Hold | Yes |
| Reading missing | Hold | Pass | No |
| Unit missing | Pass | Hold | No |
| Both fields missing | Pass | Pass | No |

Try a report with just the reading missing. A pass rules out transfer. A hold leaves the first and second rules possible. They disagree only when just the unit is missing. Starting with that test would leave the first and third rules possible after a hold. Hence two tests are necessary in the worst case and sufficient here.

For these two tests, even the total number of holds settles whether the checker meets the requirement. Only the first rule gives two holds. One hold leaves open which defect the checker misses. A developer who needs to identify that defect can keep the individual test results before the service changes.

**Change the requirement.** Keep the same reports and the same checker with its fixed rule. Under a new agreement, if the checker passes on a reading without a unit, the receiving service supplies the correct unit before comparison. The checker must pass a report with just the unit missing and must still hold one with the reading missing. Of the four rules above only the second now fits. The third gives the same total of one hold. It holds what it should pass and passes what it should hold. The errors cancel in the total (§4.4.1). With a total of one, knowing the response when the reading was missing distinguishes the two rules.

Return to the original requirement. Suppose the replacement always supplies a unit. The old observations and one test with just the reading missing suffice. The first and second rules both work on this narrower set of reports. If we miss the opportunity to test through the port and can only send cases through the old service, no amount of repetition will distinguish these rules from the other two (§4.1.1).

